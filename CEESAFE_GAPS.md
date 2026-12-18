# Gaps found in CeeSafe

Gaps met while writing this AWS client (SigV4, SQS, S3, SES v2) for CeeSafe's port of Laravel for Rust, to fix later.
Each says what it is, what Laravel needs it for, and how it was worked around here, if it was.

Checked against: ceesafec 0.95.107, httpclient a2d76ff, ceetls 972652b, CeeSafeLibs json and encoding 01b4db6.

| Gap | Kind | Laravel needs it for | Here |
|---|---|---|---|
| No XML reader in lib/std or a released CeeSafeLibs package. | workaround | The `s3` disk: every S3 answer and error is XML; also any SOAP or RSS integration. | `src/xml.cee`: a small non-validating reader (elements by local name, the five entities, character references, CDATA, comments and processing instructions skipped, `DOCTYPE` refused, 64 levels at most) and an escaping writer. |
| No civil date in lib/std: no date from Unix time, no RFC 7231 (`Wed, 12 Oct 2009 17:50:00 GMT`) or ISO 8601 reading or writing. Already in Laravel's own list, with fixes on the `claude/laravel-gaps-std-adrs` branch (ADRs 0390–0393). | workaround | SigV4's `X-Amz-Date` and scope, S3's `Last-Modified` and listing dates, the disk's `lastModified`. | `src/text.cee` has Howard Hinnant's days-to-civil and civil-to-days, `amzDate`, `httpDate`, `parseIsoDate` and `parseHttpDate` (a third copy, after Laravel's `schedule.cee` and `model.cee`). |
| No strict RFC 3986 percent-encoding (unreserved set only, uppercase hex) or decoding in lib/std or the released CeeSafeLibs; a `url` package is on the unmerged `claude/laravel-new-libs` branch. | workaround | SigV4's canonical URI and query, S3 keys in paths and `x-amz-copy-source`, presigned URLs; Laravel's `url()` and query strings. | `uriEncode`, `uriEncoded` and `uriDecoded` in `src/text.cee`. |
| ceetls's `TlsConfig.trustSystem()` reads the trust store with blocking file I/O, so async code can't make TLS settings without `Async.blocking`, and a constructor that needs them can't be one `async fn`. | papercut | Every driver that opens a TLS client at boot or lazily inside a request (queue, mail, storage). | Each client has `create` (blocking), `connect` (async, reads the trust store through `Async.blocking`) and `withTls` (takes a shared `TlsConfig`). |
| Tests share the process's environment: `Environment.setVariable` in one test is seen by every other test of the run, and there is no way to give a test its own variables. | papercut | `.env` and `config()` tests, and anything that reads `AWS_*`, `APP_*` or `DB_*` variables. | Every check that reads the environment is in one test (`theEnvironmentGivesCredentialsRegionAndEndpoints`), which clears the variables it reads, sets made-up ones and clears them again; no other test reads them. |
| `Check.fail(text)` gives `Result<void, TestFailure>` only, so a test helper that returns a value can't end with it. | papercut | Test helpers that unwrap a result into a value (`configOf`, `parsed`). | `Err(TestFailure.create(text))`. |
| `drop` is a keyword, so a method can't be named `drop`. Already in Laravel's list, with a fix on the `claude/laravel-gaps-language-adrs` branch. | papercut | Test fixtures that clean up a temporary directory. | A `drop { … }` block in the struct, as redisclient's tests do. |

Not language gaps, and so not in the table: streamed S3 bodies (httpclient can stream; this package doesn't use it
yet), and the credential sources that need an STS or metadata client (IMDS, ECS, web identity, SSO, assume-role).
See the README's "Not supported".

CeeSafeLibs' unmerged `claude/laravel-new-libs` branch has a `sigv4` package. This package doesn't use it (it isn't
released), and has its own SigV4, checked against AWS's published examples; the two should become one.
