# SAP TM Archive

<https://seokyeoncodes.github.io> · [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 테마 기반

## 글 쓰기

1. `docs/post-template.md`를 복사해 `_posts/YYYY-MM-DD-영문-슬러그.md`로 저장합니다. (파일명 슬러그가 URL이 됩니다.)
2. front matter의 `categories`, `tags`를 채웁니다.
3. `main`에 푸시하면 GitHub Actions가 빌드해 배포합니다. (보통 1~2분)

쓰다 만 글은 `_drafts/`에 두면 배포되지 않습니다.

## 카테고리 체계 (2단계)

| 1단계 | 2단계 |
| --- | --- |
| `SAP TM` | `Order Management`, `Freight Order`, `Planning`, `Charge Management`, `Freight Settlement`, `Integration` |
| `Development` | `ABAP`, `BOPF`, `RAP`, `Enhancement` |
| `Clean Core` | `Extensibility`, `Migration` |
| `Career` | `Retrospective`, `Certification` |
| `Blog` | (공지·블로그 운영) |

## 글 안에서 쓰는 기능

- 코드 하이라이트: ` ```abap `, ` ```sql `, ` ```json ` 등
- 다이어그램: front matter에 `mermaid: true` 후 ` ```mermaid ` 블록
- 안내 박스: 문단 아래 `{: .prompt-tip }`, `.prompt-info`, `.prompt-warning`, `.prompt-danger`
- 파일 경로 표시: `` `/SCMTMS/TOR`{: .filepath} ``

## 로컬 미리보기

```bash
bundle install
bundle exec jekyll s   # http://127.0.0.1:4000
```
