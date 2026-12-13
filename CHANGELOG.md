# Changelog


## Unreleased

* Replace the unmaintained rusoto client with `aws-sdk-dynamodb` and
  `aws-config`. This clears the open RustSec advisories (rustls 0.19, ring 0.16,
  webpki, h2 0.3) reported by `cargo audit`.
* Breaking: `DynamoDbLockClient::for_region` is async and takes an
  `aws_config::Region`. The `Default` implementation for `DynamoDbLockClient`
  is removed.
* Breaking: `with_client` takes an `aws_sdk_dynamodb::Client`.
* Breaking: `DynamoError` no longer derives `PartialEq`.
* Breaking: the `sts` and `native-tls` features are removed. Web identity
  credentials are covered by the AWS default credential chain.
* Upgrade `thiserror` to 2 and `pretty_env_logger` to 0.6 (dev-dependency).
* Remove the unused `log` dependency.

## v0.5.0

* Remove exported `DEFAULT_MAX_RETRY_ACQUIRE_LOCK_ATTEMPTS` which is not used within the
  crate
* Introduce the `sts` feature to add `WebIdentityProvider` support for
  authentication
* Refactored `DynamoDbLockClient` instantiation to follow a builder pattern, start with `for_region` rather than `new`
