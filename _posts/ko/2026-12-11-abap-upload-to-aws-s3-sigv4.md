---
title: "ABAP에서 AWS S3로 파일 업로드하기 (Signature Version 4)"
date: 2026-12-11 18:20:00 +0900
categories: [Integration, Interface]
tags: [aws, s3, sigv4, http-client, abap, migration]
mermaid: true
lang: ko
---

## 요약

AWS SDK 없이도 HTTP `PUT` 하나로 SAP에서 S3 버킷에 파일을 올릴 수 있습니다. 어려운 부분은 **Signature Version 4(SigV4)** `Authorization` 헤더 하나뿐이고, ABAP으로는 다음 순서로 만듭니다.

1. Payload의 SHA-256 해시 (`CL_ABAP_MESSAGE_DIGEST`)
2. *Canonical Request* 문자열, 그 다음 *String to Sign*
3. Secret Key로부터 HMAC-SHA256을 네 번 거쳐 Signing Key 생성 (`CL_ABAP_HMAC`)
4. Signature를 계산해 다른 `x-amz-*` 헤더와 함께 `Authorization` 헤더에 넣기
5. `CL_HTTP_CLIENT`로 `PUT`

시작 전에 `STRUST`에서 AWS 서버 인증서 체인을 SSL Client PSE에 등록해야 합니다. 안 하면 HTTPS 호출이 실패합니다.

## 배경

S3는 SigV4로 서명된 요청을 받습니다. 클라이언트는 요청 내용을 정해진 형식으로 정리한 뒤 Secret Key로 서명해서 자신이 키를 갖고 있음을 증명하고, 서버는 같은 계산을 해서 비교합니다. 단계별 설명은 AWS 문서에 자세히 나와 있습니다([AWS: Create a signed request](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv-create-signed-request.html), [AWS: Authorization header for S3](https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-auth-using-authorization-header.html)).

```mermaid
flowchart TD
  P[Payload xstring] --> H[Payload SHA-256 hex]
  H --> CR["Canonical Request<br/>method, URI, headers, payload hash"]
  CR --> STS["String to Sign<br/>AWS4-HMAC-SHA256, date, scope, CR hash"]
  K[Secret Key] --> DK[DateKey → RegionKey →<br/>ServiceKey → SigningKey]
  STS --> SIG["Signature = HMAC SigningKey, StringToSign"]
  DK --> SIG
  SIG --> AUTH[Authorization 헤더]
  AUTH --> PUT["HTTP PUT<br/>bucket.s3.region.amazonaws.com/key"]
```

## 사전 준비

- S3 버킷, 리전, 자격 증명(Access Key, Secret Key, 임시 자격 증명이면 Session Token)
- SSL: SSL Client PSE(`STRUST`)에 Amazon Root CA 등록, 애플리케이션 서버에서 외부 HTTPS 허용
- 자격 증명 보관 장소. 코드에 하드코딩하거나 일반 Z-테이블에 평문으로 두지 말고, Basis 팀이 승인한 보안 저장소를 쓰세요(사용 가능한 방법은 환경별로 검증 필요).

## Step-by-Step

코드는 한 클래스의 메서드로 구성합니다. `get_aws_s3_access_info( )`는 보안 저장소에서 버킷, 리전, Access Key, Secret Key, Token을 읽어 오는 메서드입니다.

### 1. 타임스탬프

SigV4에는 현재 UTC 시각이 두 가지 형식(`YYYYMMDDTHHMMSSZ`, `YYYYMMDD`)으로 필요합니다.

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

### 2. 해시·HMAC 헬퍼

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

### 3. 서명된 헤더 만들기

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

### 4. 요청 전송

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

### 5. 전체 호출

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

## 주의점

- **`SignatureDoesNotMatch`.** 거의 항상 Canonical Request와 실제 요청이 다른 경우입니다. `SignedHeaders`에 넣은 헤더가 다른 값으로 전송됐거나, URI에 슬래시가 하나 더 있거나, hex가 대문자인 경우가 흔합니다. 중간값을 온라인 SHA-256/HMAC 도구나 [AWS 서명 예제](https://github.com/aws-samples/sigv4-signing-examples)와 비교해 보세요.
- **서버 시간 차이.** `x-amz-date`가 AWS 시간과 너무 차이 나면 S3가 거부합니다. 애플리케이션 서버 시간을 동기화하세요.
- **Session Token.** `x-amz-security-token`은 임시 자격 증명에서만 필요합니다. 장기 키를 쓴다면 헤더와 `SignedHeaders` 양쪽에서 모두 빼세요.
- **특수문자가 있는 Object Key**는 요청 URL과 똑같이 Canonical URI에서도 URI 인코딩해야 합니다.
- **`CL_HTTP_CLIENT` 예외 후 오류 메시지**는 바로 읽으세요. 다음 호출이 덮어씁니다.

## Clean Core 관점

| 구성 요소 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| Classic ABAP의 `CL_HTTP_CLIENT`, `CL_ABAP_HMAC`, `CL_ABAP_MESSAGE_DIGEST` | Level B (추정) | 문서화된 Classic API. |
| ABAP Cloud 대안: Communication Arrangement + `CL_WEB_HTTP_CLIENT_MANAGER` | Level A | 신규 개발이라면 우선 검토. TLS 설정도 Destination이 처리합니다. |
| SAP BTP Side-by-Side (예: Integration Suite의 AWS 어댑터) | Level A | 자격 증명과 서명 로직을 ERP 밖에 둘 수 있습니다. |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [AWS: Authenticating requests (SigV4, header-based)](https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-header-based-auth.html)
- [AWS: Create a signed AWS API request](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv-create-signed-request.html)
- [AWS: Using the Authorization header](https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-auth-using-authorization-header.html)
- [aws-samples/sigv4-signing-examples (GitHub)](https://github.com/aws-samples/sigv4-signing-examples)
