---
title: "Upload Files from ABAP to AWS S3 with Signature Version 4"
date: 2026-12-11 18:20:00 +0900
categories: [Integration, Interface]
tags: [aws, s3, sigv4, http-client, abap, migration]
mermaid: true
lang: en
---

## Summary

You can upload a file from SAP to an S3 bucket with a plain HTTP `PUT`, without any AWS SDK. The only hard part is the **Signature Version 4 (SigV4)** `Authorization` header. In ABAP it comes down to:

1. SHA-256 hash of the payload (`CL_ABAP_MESSAGE_DIGEST`).
2. A *canonical request* string, then a *string to sign*.
3. A signing key derived from the secret key with four HMAC-SHA256 steps (`CL_ABAP_HMAC`).
4. The signature, put into the `Authorization` header together with the other `x-amz-*` headers.
5. `PUT` with `CL_HTTP_CLIENT`.

Before you start, import the AWS server certificate chain into the SSL client PSE in `STRUST`, otherwise the HTTPS call fails.

## Background

S3 accepts requests signed with SigV4: the client proves it knows the secret access key by signing a normalized description of the request. The server repeats the calculation and compares. The AWS documentation describes the steps in detail ([AWS: Create a signed request](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv-create-signed-request.html), [AWS: Authorization header for S3](https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-auth-using-authorization-header.html)).

```mermaid
flowchart TD
  P[Payload xstring] --> H[SHA-256 hex of payload]
  H --> CR["Canonical request<br/>method, URI, headers, payload hash"]
  CR --> STS["String to sign<br/>AWS4-HMAC-SHA256, date, scope, hash of CR"]
  K[Secret key] --> DK[DateKey → RegionKey →<br/>ServiceKey → SigningKey]
  STS --> SIG["Signature = HMAC SigningKey, StringToSign"]
  DK --> SIG
  SIG --> AUTH[Authorization header]
  AUTH --> PUT["HTTP PUT to<br/>bucket.s3.region.amazonaws.com/key"]
```

## Prerequisites

- An S3 bucket, region, and credentials (access key, secret key, and a session token if you use temporary credentials).
- SSL: the Amazon root CA in the SSL client PSE (`STRUST`), and outbound HTTPS allowed from the application server.
- A safe place for the credentials. Do not hard-code them or keep them in a plain Z-table; use a secure store your Basis team approves (verification needed for what is available in your landscape).

## Step-by-step

The code is organized as methods of one class. `get_aws_s3_access_info( )` returns bucket, region, access key, secret key and token from your secure store.

### 1. Timestamps

SigV4 needs the current UTC time in two formats: `YYYYMMDDTHHMMSSZ` and `YYYYMMDD`.

```abap
METHOD iso8601_utc.
  GET TIME STAMP FIELD DATA(lv_ts).
  DATA(lv_str) = CONV string( lv_ts ).
  rv_timestamp = |{ lv_str(8) }T{ lv_str+8(6) }Z|.
ENDMETHOD.

METHOD datestamp_utc.
  GET TIME STAMP FIELD DATA(lv_ts).
  rv_date = CONV string( lv_ts )(8).
ENDMETHOD.
```

### 2. Hash and HMAC helpers

```abap
METHOD calc_sha256_hex.  " IMPORTING iv_xstring TYPE xstring  RETURNING rv_hex TYPE string
  TRY.
      cl_abap_message_digest=>calculate_hash_for_raw(
        EXPORTING if_algorithm  = 'SHA256'
                  if_data       = iv_xstring
        IMPORTING ef_hashstring = rv_hex ).
      rv_hex = to_lower( rv_hex ).
    CATCH cx_abap_message_digest.
      CLEAR rv_hex.
  ENDTRY.
ENDMETHOD.

METHOD calc_hmac_sha256.  " key xstring + data string -> xstring
  TRY.
      cl_abap_hmac=>calculate_hmac_for_char(
        EXPORTING if_algorithm   = 'SHA256'
                  if_key         = iv_key
                  if_data        = iv_data
                  if_length      = strlen( iv_data )
        IMPORTING ef_hmacxstring = rv_xstring ).
    CATCH cx_abap_message_digest.
      CLEAR rv_xstring.
  ENDTRY.
ENDMETHOD.

METHOD calc_hmac_sha256_hex.  " same, but returns the hex string
  TRY.
      cl_abap_hmac=>calculate_hmac_for_char(
        EXPORTING if_algorithm  = 'SHA256'
                  if_key        = iv_key
                  if_data       = iv_data
                  if_length     = strlen( iv_data )
        IMPORTING ef_hmacstring = rv_string ).
    CATCH cx_abap_message_digest.
      CLEAR rv_string.
  ENDTRY.
ENDMETHOD.
```

### 3. Build the signed headers

```abap
METHOD generate_sigv4_request.
  " IMPORTING iv_method, iv_service ('s3'), iv_canonical_uri (object key),
  "           iv_payload TYPE xstring, iv_content_type
  " EXPORTING ev_url, et_http_header TYPE tihttpnvp

  DATA(ls_s3) = get_aws_s3_access_info( ).
  DATA(lv_content_type) = COND string( WHEN iv_content_type IS NOT INITIAL
                                       THEN iv_content_type
                                       ELSE `application/octet-stream` ).

  DATA(lv_host) = |{ ls_s3-bucket }.{ iv_service }.{ ls_s3-region }.amazonaws.com|.
  ev_url        = |https://{ lv_host }/{ iv_canonical_uri }|.

  DATA(lv_amz_date)    = iso8601_utc( ).
  DATA(lv_yyyymmdd)    = datestamp_utc( ).
  DATA(lv_payload_hex) = calc_sha256_hex( iv_payload ).

  " Step 1: canonical request
  DATA(lv_canonical_headers) =
    |host:{ lv_host }\n| &&
    |x-amz-content-sha256:{ lv_payload_hex }\n| &&
    |x-amz-date:{ lv_amz_date }\n| &&
    |x-amz-security-token:{ ls_s3-token }\n|.
  DATA(lv_signed_headers) = `host;x-amz-content-sha256;x-amz-date;x-amz-security-token`.

  DATA(lv_canonical_request) =
    |{ iv_method }\n| &&
    |/{ iv_canonical_uri }\n| &&
    |\n| &&                                 " no query string
    |{ lv_canonical_headers }\n| &&
    |{ lv_signed_headers }\n| &&
    |{ lv_payload_hex }|.

  " Step 2: string to sign
  DATA(lv_scope) = |{ lv_yyyymmdd }/{ ls_s3-region }/{ iv_service }/aws4_request|.
  DATA(lv_cr_hash) = calc_sha256_hex( cl_abap_hmac=>string_to_xstring( lv_canonical_request ) ).
  DATA(lv_string_to_sign) =
    |AWS4-HMAC-SHA256\n{ lv_amz_date }\n{ lv_scope }\n{ lv_cr_hash }|.

  " Step 3: signing key and signature
  DATA(lv_k_secret)  = cl_abap_hmac=>string_to_xstring( |AWS4{ ls_s3-secret_key }| ).
  DATA(lv_k_date)    = calc_hmac_sha256( iv_key = lv_k_secret  iv_data = lv_yyyymmdd ).
  DATA(lv_k_region)  = calc_hmac_sha256( iv_key = lv_k_date    iv_data = CONV #( ls_s3-region ) ).
  DATA(lv_k_service) = calc_hmac_sha256( iv_key = lv_k_region  iv_data = iv_service ).
  DATA(lv_k_signing) = calc_hmac_sha256( iv_key = lv_k_service iv_data = `aws4_request` ).
  DATA(lv_signature) = to_lower( calc_hmac_sha256_hex( iv_key  = lv_k_signing
                                                       iv_data = lv_string_to_sign ) ).

  " Step 4: headers
  et_http_header = VALUE #(
    ( name = 'host'                 value = lv_host )
    ( name = 'Content-Type'         value = lv_content_type )
    ( name = 'x-amz-content-sha256' value = lv_payload_hex )
    ( name = 'x-amz-date'           value = lv_amz_date )
    ( name = 'x-amz-security-token' value = ls_s3-token )
    ( name = 'Authorization'
      value = |AWS4-HMAC-SHA256 Credential={ ls_s3-access_key }/{ lv_scope },| &&
              |SignedHeaders={ lv_signed_headers },Signature={ lv_signature }| ) ).

  IF lv_content_type = `application/gzip`.
    APPEND VALUE #( name = 'Content-Encoding' value = 'gzip' ) TO et_http_header.
  ENDIF.
ENDMETHOD.
```

### 4. Send the request

```abap
METHOD execute_http_method.
  " IMPORTING iv_url, iv_method, iv_data TYPE xstring, it_http_header
  " RETURNING rv_err_msg TYPE string
  cl_http_client=>create_by_url(
    EXPORTING  url    = iv_url
    IMPORTING  client = DATA(lo_client)
    EXCEPTIONS OTHERS = 1 ).
  IF sy-subrc <> 0.
    rv_err_msg = 'HTTP client could not be created (check SSL/ICM settings)'.
    RETURN.
  ENDIF.

  lo_client->request->set_method( iv_method ).
  lo_client->request->set_data( iv_data ).
  lo_client->request->set_header_fields( it_http_header ).

  lo_client->send( EXCEPTIONS OTHERS = 1 ).
  IF sy-subrc = 0.
    lo_client->receive( EXCEPTIONS OTHERS = 1 ).
  ENDIF.
  IF sy-subrc <> 0.
    lo_client->get_last_error( IMPORTING message = rv_err_msg ).
    lo_client->close( ).
    RETURN.
  ENDIF.

  lo_client->response->get_status( IMPORTING code = DATA(lv_status) ).
  IF lv_status <> 200.
    " S3 returns an XML error body: <Error><Code>...</Code><Message>...</Message></Error>
    DATA(lv_body) = lo_client->response->get_cdata( ).
    DATA(lv_code) = segment( val = segment( val = lv_body index = 1 sep = '</Code>' )
                             index = 2 sep = '<Code>' ).
    DATA(lv_msg)  = segment( val = segment( val = lv_body index = 1 sep = '</Message>' )
                             index = 2 sep = '<Message>' ).
    rv_err_msg = |{ lv_status } { lv_code }: { lv_msg }|.
  ENDIF.
  lo_client->close( ).
ENDMETHOD.
```

### 5. Put it together

```abap
generate_sigv4_request(
  EXPORTING iv_method        = 'PUT'
            iv_service       = 's3'
            iv_canonical_uri = 'outbound/2026/file.csv'
            iv_payload       = lv_file_xstring
  IMPORTING ev_url           = DATA(lv_url)
            et_http_header   = DATA(lt_header) ).

DATA(lv_error) = execute_http_method( iv_url         = lv_url
                                      iv_method      = 'PUT'
                                      iv_data        = lv_file_xstring
                                      it_http_header = lt_header ).
```

## Pitfalls

- **`SignatureDoesNotMatch`.** Almost always a mismatch between the canonical request and the real request: a header listed in `SignedHeaders` but sent with a different value, an extra slash in the URI, or upper-case hex. Compare your intermediate values with an online SHA-256/HMAC tool or the [AWS signing examples](https://github.com/aws-samples/sigv4-signing-examples).
- **Clock skew.** S3 rejects requests whose `x-amz-date` is too far from AWS time. Keep the application server clock in sync.
- **Session token.** `x-amz-security-token` is only needed for temporary credentials. With long-term keys, drop it from both the headers and `SignedHeaders`.
- **Object keys with special characters** must be URI-encoded in the canonical URI exactly as in the request URL.
- **`sy-subrc` after `CL_HTTP_CLIENT` exceptions.** Read the error right away; later calls overwrite it.

## Clean Core view

| Part | Clean Core level | Note |
| --- | --- | --- |
| `CL_HTTP_CLIENT`, `CL_ABAP_HMAC`, `CL_ABAP_MESSAGE_DIGEST` in classic ABAP | Level B (estimate) | Classic, documented APIs. |
| ABAP Cloud alternative: `CL_WEB_HTTP_CLIENT_MANAGER` with a communication arrangement | Level A | Preferred for new developments; the destination then also handles the TLS setup. |
| SAP BTP side-by-side (e.g. Integration Suite with an AWS adapter) | Level A | Keeps credentials and signing out of the ERP. |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).

## References

- [AWS: Authenticating requests (SigV4, header-based)](https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-header-based-auth.html)
- [AWS: Create a signed AWS API request](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv-create-signed-request.html)
- [AWS: Using the Authorization header](https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-auth-using-authorization-header.html)
- [aws-samples/sigv4-signing-examples (GitHub)](https://github.com/aws-samples/sigv4-signing-examples)
