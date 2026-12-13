# Changelog


## v0.7.0

* Replace the unmaintained rusoto client with `aws-sdk-dynamodb` and
  `aws-config`. This clears the open RustSec advisories (rustls 0.19, ring 0.16,
  webpki, h2 0.3) reported by `cargo audit`.
* Move the crate to the Rust 2024 edition. The minimum supported Rust version is
  now the one required by `aws-sdk-dynamodb`, currently 1.94 or later.
* Upgrade `thiserror` to 2 and `pretty_env_logger` to 0.6 (dev-dependency).
* Remove the unused `log` dependency.

Breaking changes:

* `DynamoDbLockClient::for_region` is async and takes an `aws_config::Region`
  (re-exported as `dynamodb_lock::Region`). Replace
  `Region::default()` and `Region::UsEast2` style values with `Region::new(..)`.
* The `Default` implementation for `DynamoDbLockClient` is removed. Use
  `DynamoDbLockClient::for_region(region).await`.
* `with_client` takes an `aws_sdk_dynamodb::Client`.
* `DynamoError` no longer derives `PartialEq`. Match on variants instead.
* `DynamoError::AuthenticationError` is removed.
* The `sts` and `native-tls` features are removed. Web identity credentials are
  covered by the AWS default credential chain. The `rustls` feature remains and
  is the default.

## v0.5.0

* Remove exported `DEFAULT_MAX_RETRY_ACQUIRE_LOCK_ATTEMPTS` which is not used within the
  crate
* Introduce the `sts` feature to add `WebIdentityProvider` support for
  authentication
* Refactored `DynamoDbLockClient` instantiation to follow a builder pattern, start with `for_region` rather than `new`
