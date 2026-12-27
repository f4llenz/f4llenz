# F4llen

I'm a software engineer. I build software with parallel AI coding agents, and I contribute to [T3 Code](https://github.com/pingdotgg/t3code), the open source app I run them in. I work in Go, Rust, TypeScript and Laravel.

**I'm open to software engineering roles.**

## How I ship

For larger changes, I start with a written proposal that says what the change must do. Agents then build and test in separate git worktrees, a model from another provider reviews the result, and each finding is verified before anything changes. In my own repositories, a pull request merges only after its checks pass on the reviewed commit.

In the 12 months to 27 December 2026, **more than 3,100 of my pull requests were merged** across public and private repositories. [About 50 of them are public](https://github.com/search?q=author%3Af4llenz+is%3Apr+is%3Amerged+is%3Apublic+merged%3A2025-12-28..2026-12-27&type=pullrequests).

## Merged contributions

- **T3 Code**: [8 merged PRs](https://github.com/pingdotgg/t3code/pulls?q=is%3Apr+author%3Af4llenz+is%3Amerged). I fixed [settings saves that reverted edits made on disk](https://github.com/pingdotgg/t3code/pull/18582) and [running turns that changed when the model list refreshed in the background](https://github.com/pingdotgg/t3code/pull/59689).
- **Home Assistant**: added three health status sensors for Tractive pet trackers, from the [Python client](https://github.com/zhulik/aiotractive/pull/235) to the [integration](https://github.com/home-assistant/core/pull/190347) and the [documentation](https://github.com/home-assistant/home-assistant.io/pull/50173).
- **Spatie laravel-mobile-pass**: contributed [per-pass authentication for Apple Wallet](https://github.com/spatie/laravel-mobile-pass/pull/83), so the token in one pass can't be used to reach another. It shipped as an opt-in setting in [1.12.0](https://github.com/spatie/laravel-mobile-pass/releases/tag/1.12.0).

## Packages I maintain

- **Klaviyo for Laravel** ([Go](https://github.com/f4llenz/laravel-klaviyo-go), [Rust](https://github.com/f4llenz/laravel-klaviyo-rust)): profiles, events and marketing consent. If someone opts out of email while a signup is waiting to retry, the Go version retries SMS only ([test](https://github.com/f4llenz/laravel-klaviyo-go/blob/v0.2.0/consent_test.go#L62-L87)).
- **Phone numbers for Laravel Go** ([repo](https://github.com/f4llenz/laravel-phone-go)): validation, formatting and a model field.
- **Meta Conversions API for Laravel** ([Go](https://github.com/f4llenz/laravel-meta-capi-go), [Rust](https://github.com/f4llenz/laravel-meta-capi-rust)): both versions pass the same normalisation test cases.
