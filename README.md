# aws

An AWS client for CeeSafe: Signature Version 4, credentials from code, the environment and the shared files, and
clients for SQS, S3 (and S3-compatible services such as MinIO and Cloudflare R2) and SES v2. It is written for
CeeSafe's port of Laravel for Rust, whose `sqs` queue driver, `s3` storage disk and `ses` mailer need them, and its
feature set follows what those drivers use. HTTP goes through httpclient and TLS through ceetls.

```ceesafe
import aws.AwsConfig;
import aws.S3Client;
import aws.S3GetOptions;
import aws.S3PutOptions;
import aws.S3PresignOptions;
import aws.SesClient;
import aws.SesEmail;
import aws.SqsClient;
import aws.SqsSendOptions;

let config = await Async.blocking(() => AwsConfig.fromEnvironment())?;   // AWS_REGION, AWS_ACCESS_KEY_ID, ~/.aws, …

let sqs = await SqsClient.connect(config)?;
let queue = await sqs.getQueueUrl("emails")?;
var send = SqsSendOptions.none();
send.delaySeconds = Some(30);
await sqs.sendMessage(queue.view(), "{\"job\":\"SendWelcome\"}", send)?;

let s3 = await S3Client.connect(config)?;
var put = S3PutOptions.none();
put.contentType("application/pdf")?;
await s3.putObject("invoices", "2026/12/0042.pdf", pdf.view(), put)?;
var range = S3GetOptions.none();
range.range(0, Some(1023))?;
let head = await s3.getObject("invoices", "2026/12/0042.pdf", range)?;   // status 206, the first KiB
let link = s3.presignGetObject("invoices", "2026/12/0042.pdf", 3600, S3PresignOptions.none())?;

let ses = await SesClient.connect(config)?;
var email = SesEmail.raw(mime.view())?;                   // the whole MIME message
email.addTo("ada@example.com")?;
let sent = await ses.sendEmail(email)?;                    // sent.messageId
```

## What it does

- **Configuration.** `AwsConfig.create(region, credentials)` with AWS's own endpoints, or
  `AwsConfig.fromEnvironment()`, which finds what the AWS SDKs find: the region from `AWS_REGION`,
  `AWS_DEFAULT_REGION` or the profile's `region` (else `us-east-1`); endpoints from `AWS_ENDPOINT_URL_SQS`,
  `AWS_ENDPOINT_URL_S3`, `AWS_ENDPOINT_URL_SESV2`, `AWS_ENDPOINT_URL`, the profile's `services` section and its
  `endpoint_url`, unless `AWS_IGNORE_CONFIGURED_ENDPOINT_URLS=true`; path-style S3 from `s3 = addressing_style =
  path`. `setEndpoint(url)` sends every service to one place (LocalStack), `setServiceEndpoint("s3", url)` one service
  (MinIO, R2). Default endpoints are `https://sqs.<region>.amazonaws.com`, `https://s3.<region>.amazonaws.com` and
  `https://email.<region>.amazonaws.com` (`.amazonaws.com.cn` in China). `retry`, `connectTimeoutMs` (10 s),
  `timeoutMs` (per attempt, none by default), `s3PathStyle` and `s3UnsignedPayload` are fields.
- **Credentials.** `Credentials.create(key, secret)` and `withToken(key, secret, token)`.
  `CredentialsProvider.defaults()` tries the environment (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`,
  `AWS_SESSION_TOKEN`), then the profile of `AWS_PROFILE` (else `default`) in `AWS_SHARED_CREDENTIALS_FILE` or
  `~/.aws/credentials` and `AWS_CONFIG_FILE` or `~/.aws/config`; `chain()` with `addFixed`, `addEnvironment`,
  `addProfile` and `addProfileFiles` builds another order. `ProfileFiles` reads both files: `[default]`,
  `[name]`, `[profile name]`, `[services name]` and other sections, nested keys (`s3.addressing_style`), and `#`/`;`
  comments. A profile whose credentials come from a role, SSO or a process is an error, not skipped, so a later
  source can't hide it.
- **SigV4.** `SigV4.sign` (header fields) and `SigV4.presign` (query string), for any service: the canonical request
  (URI encoding and dot-segment normalization, or S3's single encoding), sorted and strictly encoded query, trimmed and
  joined header fields, `X-Amz-Date`, `X-Amz-Security-Token`, `x-amz-content-sha256` with the body's hash or
  `UNSIGNED-PAYLOAD`. `SigV4.canonicalRequest`, `stringToSign`, `signingKey` and `signatureOf` are public for checking.
- **Transport.** Each request is signed when it is sent, so a retry is signed again. Retries: up to
  `retry.maxAttempts` (3) with full-jitter exponential backoff (1 s base, 20 s ceiling) for 429, 500, 502, 503, 504,
  the throttling codes (`Throttling`, `ThrottlingException`, `SlowDown`, `TooManyRequestsException`,
  `RequestLimitExceeded`, …), transient codes (`RequestTimeout`, `InternalError`, …) and network failures.
  `RetryConfig.never()` turns them off. Redirects are not followed (S3's `PermanentRedirect` is an error that names
  the right endpoint).
- **Errors.** `AwsError` is `Service(ServiceError)` (HTTP status, code, message, request ID, and SQS's query-protocol
  code), `Http`, `Config`, `Credentials`, `Response` (an answer that couldn't be read), `Invalid` (refused before
  sending), `Async` or `OutOfMemory`. `code()`, `message()`, `requestId()`, `status()`, `hasCode(c)`,
  `isNotFound()`, `isThrottling()`, `isRetryable()`, `isPermanent()` (a 4xx other than 408, 409 and 429, and not
  throttling: what Laravel's mailer treats as a refusal that won't succeed later) and `describe(out)`:
  `NoSuchKey (HTTP 404): The specified key does not exist. (request 4442587FB7D0A2F9)`. Each protocol's error format
  is read: AWS JSON's `__type` (`com.amazonaws.sqs#QueueDoesNotExist`), REST JSON's `x-amzn-ErrorType`, REST XML's
  `<Error>` and `<ErrorResponse>`, and a bodiless answer (`HEAD`) by its status.
- **SQS** (AWS JSON 1.0): `getQueueUrl`, `getQueueUrlOf(name, account)`, `sendMessage` (`delaySeconds` up to 900,
  `MessageGroupId`, `MessageDeduplicationId`, string message attributes), `sendMessageBatch` (1 to 10 entries; each
  entry's success or failure), `receiveMessage` (1 to 10 messages, `visibilityTimeout`, `waitTimeSeconds` up to 20,
  system and message attributes, `ReceiveRequestAttemptId`; `receiveCount()`), `deleteMessage`,
  `changeMessageVisibility` (up to 12 hours), `getQueueAttributes`, `purgeQueue`. It asks for the query protocol's
  error code too, as the SDKs do, so `hasCode("AWS.SimpleQueueService.NonExistentQueue")` works as well as
  `QueueDoesNotExist`.
- **S3** (REST XML): `putObject` (content type, cache control, disposition, encoding, ACL, storage class, user
  metadata, any field), `getObject` (ranges, suffix ranges, `If-Match`, `If-None-Match`, `versionId`; the status,
  `Content-Range`, metadata and body), `headObject`, `objectExists`, `deleteObject`, `deleteObjects` (up to 1000, with
  `Content-MD5`, quiet or not; what was deleted and each key's error), `copyObject` and `copyObjectWith` (replacing
  the metadata), `listObjectsV2` (prefix, delimiter, max keys, continuation token, start after; keys asked for and read
  URL-encoded, so any key lists) and `listAllObjects`, `createMultipartUpload`, `uploadPart`,
  `completeMultipartUpload`, `abortMultipartUpload`. A `200` whose body is an `<Error>` (copy, complete) is that error,
  and retried when it is transient. `presignGetObject` (`response-content-type`, `response-content-disposition`),
  `presignPutObject` (with a signed `Content-Type`), `presignAt` for a given time; 1 s to 7 days. `objectUrl` for a
  public object.
- **S3 addressing.** Virtual-hosted (`bucket.s3.region.amazonaws.com`) by default; path-style with `s3PathStyle`, and
  always for an endpoint that is an IP address or `localhost`, a bucket name that isn't a DNS label, and a dotted
  bucket over HTTPS (whose name the certificate wouldn't cover). Keys are encoded once, `/` kept.
- **SES v2** (REST JSON): `sendEmail` with `SesEmail.raw(mime)` (`Content.Raw`, the destinations optional) or
  `SesEmail.simple(from, subject)` with a text and/or HTML body, reply-to addresses and header fields; to, cc and bcc,
  `EmailTags` (checked: letters, digits, `_`, `-`), `ConfigurationSetName`, `FeedbackForwardingEmailAddress`. It
  signs as `ses` and reaches `email.<region>.amazonaws.com`.
- **XML.** `Xml.parse` reads S3's answers: elements by local name, text with the five entities, character references
  and CDATA; comments and processing instructions are skipped, a `DOCTYPE` is refused (no entity expansion), and
  nesting is limited to 64 levels. `Xml.appendElement` writes escaped text.
- **TLS.** `create(config)` reads the system's trusted certificates, which blocks the thread; `connect(config)` does
  it through `Async.blocking`; `withTls(config, tls)` takes a `TlsConfig` (share one between clients).
  `AwsConfig.fromEnvironment` and `CredentialsProvider.resolve` read files and block too: call them before
  `Async.run` or through `Async.blocking`.

## Not supported

- **Credentials from AWS itself:** EC2 instance metadata (IMDS), ECS and EKS Pod Identity container credentials, web
  identity tokens (EKS IRSA), IAM Identity Center (SSO), `credential_process`, and profiles that assume a role
  (`role_arn`, `source_profile`). Each needs an STS or metadata client and refreshing credentials before they expire;
  they are left out for now. Static keys and session tokens given in the environment or the files work.
- **Streaming bodies.** Requests and answers are held in memory whole (httpclient's buffered body, up to 1 GiB),
  though httpclient can stream both (`Client.open`, streamed request bodies): an S3 stream API is left for later.
  Read a large object in ranges and write it with a multipart upload. `aws-chunked` (streaming SigV4) isn't
  implemented.
- **S3:** the flexible checksums (`x-amz-checksum-crc32` and others), SigV4A (multi-region access points), S3 Express
  One Zone, access point and Outposts ARNs, dual-stack, FIPS and Transfer Acceleration endpoints, following a
  region redirect, `UploadPartCopy` (a copy over 5 GiB), `ListObjects` v1, `ListParts`/`ListMultipartUploads`, bucket
  operations, and object tagging, ACL and retention operations (their header fields can be sent with
  `S3PutOptions.header`). SSE-C works through the header fields as well.
- **SQS:** message attributes of type `Number` and `Binary` (strings only), queue management (`CreateQueue`,
  `DeleteQueue`, tags, permissions), `DeleteMessageBatch` and `ChangeMessageVisibilityBatch`, and the older query
  (XML) protocol.
- **SES:** templates, `ListManagementOptions`, identity ARNs, bulk email and every operation but `SendEmail`; SES v1.
- **Endpoints:** partitions other than `aws` and `aws-cn` need an explicit endpoint (GovCloud's names follow the
  `aws` pattern and work). No correction for a skewed clock (`RequestTimeTooSkewed` is an error) and no adaptive
  retry rate.

## Tests

```sh
ceesafec test --jobs 2
```

71 tests, none of which reaches AWS; every key in them is made up.

- **SigV4** against AWS's published examples: the SigV4 test suite's `get-vanilla` (canonical request, string to
  sign and signature), `get-vanilla-query-order-key-case`, `get-vanilla-empty-query-key`, `get-unreserved`,
  `get-vanilla-query-unreserved`, `get-utf8`, `get-vanilla-utf8-query`, `get-space`, `get-relative-relative`,
  `get-slash`, `get-slash-dot-slash`, `post-vanilla`, `post-vanilla-query`, `post-x-www-form-urlencoded`,
  `post-header-value-case`, `post-header-key-sort`, `get-header-value-trim`, `get-header-key-duplicate` and
  `post-sts-header-before`; IAM's `ListUsers` example (canonical request hash, signing key and signature); and the S3
  documentation's GET object, PUT object, GET `?lifecycle`, list objects and presigned URL examples, plus
  `UNSIGNED-PAYLOAD` and an encoded path being encoded again outside S3.
- **SQS, S3 and SES end to end** against a fake AWS (`tests/fake_aws.cee`): an HTTP server on 127.0.0.1 that answers
  each request with the test's scripted answer, AWS's error bodies included, and checks the SigV4 signature from the
  bytes it received, the way AWS does. The tests check method, path, query, header fields and body; every operation
  above; error codes, request IDs and messages in each protocol; retries after throttling and 5xx answers (and giving
  up after the last attempt), an S3 `200` with an `<Error>`, no retry for a 4xx; session tokens.
- **Addressing and presigning:** virtual-hosted and path-style URLs for AWS, MinIO, an IP address and R2;
  presigned GET and PUT URLs, the 7-day limit.
- **Configuration:** the shared files written to a temporary directory (profiles, nested keys, services sections,
  comments, precedence of the credentials file), the provider chain, refused profiles, and the region and endpoints
  from the environment, the profile and `AWS_IGNORE_CONFIGURED_ENDPOINT_URLS` (one test, which sets made-up variables
  and clears them after). The XML reader and writer.
