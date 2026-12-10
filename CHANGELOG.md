# Changelog

## [1.2.2](https://github.com/healdropper/terraform-provider-goalert/compare/v1.2.1...v1.2.2) (2026-12-10)


### Bug Fixes

* **client:** retry escalation step creation on deadlocks ([c680727](https://github.com/healdropper/terraform-provider-goalert/commit/c680727f496864030f9efe9afe325444df502118))
* resolve GoAlert users by exact email filter ([32a24c4](https://github.com/healdropper/terraform-provider-goalert/commit/32a24c4419fab6b9b9204dc20f7cdece10d219b1))

## [1.2.1](https://github.com/healdropper/terraform-provider-goalert/compare/v1.2.0...v1.2.1) (2026-11-25)


### Bug Fixes

* **policy:** remove all escalation steps with empty step IDs ([e3bf16f](https://github.com/healdropper/terraform-provider-goalert/commit/e3bf16f1fb8098eaed40641b3eee69ca44fa74a1))

## [1.2.0](https://github.com/healdropper/terraform-provider-goalert/releases/tag/v1.2.0) (2026-11-11)

### Features

* **policy:** Slack channel targets in escalation policy steps ([#100](https://github.com/healdropper/terraform-provider-goalert/issues/100), [#101](https://github.com/healdropper/terraform-provider-goalert/pull/101))

## [1.1.0](https://github.com/healdropper/terraform-provider-goalert/releases/tag/v1.1.0) (2026-10-28)

### Features

* **config:** goalert_system_config resource with write-only secrets and zero-diff import ([#88](https://github.com/healdropper/terraform-provider-goalert/issues/88), [#92](https://github.com/healdropper/terraform-provider-goalert/pull/92))

## [1.0.0](https://github.com/healdropper/terraform-provider-goalert/releases/tag/v1.0.0) (2026-10-01)

### Features

* **provider:** initial release of Terraform Provider for GoAlert
