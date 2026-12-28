# F4llen

I work on backend systems and developer tools in Go, Rust, TypeScript and Laravel. Much of my public work deals with bugs that are easy to miss: retries that undo newer data, saves that overwrite someone else's edit, credentials that open more than they should.

I develop with parallel AI coding agents and own the specifications, the review decisions and the releases. In the 12 months to 27 December 2026, more than 3,100 of my pull requests were merged across public and private repositories ([public ones](https://github.com/search?q=author%3Af4llenz+is%3Apr+is%3Amerged+is%3Apublic+merged%3A2025-12-28..2026-12-27&type=pullrequests)).

## Selected work

**Apple Wallet pass security, [spatie/laravel-mobile-pass](https://github.com/spatie/laravel-mobile-pass/pull/83).** Every pass carried the same secret, so anyone who opened one could access any other pass whose serial number they knew. I contributed per-pass tokens that holders of older passes can't forge, with a way to keep already issued passes updating. Released as an opt-in mode in [1.12.0](https://github.com/spatie/laravel-mobile-pass/releases/tag/1.12.0).

**State bugs in [T3 Code](https://github.com/pingdotgg/t3code/pulls?q=is%3Apr+author%3Af4llenz+is%3Amerged), the open source app I run my agents in.** Eight merged pull requests, including fixes for [settings saves that reverted edits made on disk](https://github.com/pingdotgg/t3code/pull/18582), [queued results that switched a thread back to an old model](https://github.com/pingdotgg/t3code/pull/22579) and [running turns that changed when the model list refreshed](https://github.com/pingdotgg/t3code/pull/59689).

**Pet health sensors in [Home Assistant](https://github.com/home-assistant/core/pull/190347).** Three sensors for Tractive trackers, delivered across the [Python client](https://github.com/zhulik/aiotractive/pull/235), the integration and the [documentation](https://github.com/home-assistant/home-assistant.io/pull/50173). Tractive doesn't document the values, so I worked them out from recorded tracker data.

## Packages

I maintain five packages for Laravel Go and Laravel Rust.

- **Klaviyo** ([Go](https://github.com/f4llenz/laravel-klaviyo-go), [Rust](https://github.com/f4llenz/laravel-klaviyo-rust)): profiles, events and marketing consent, built so a delayed signup doesn't undo a newer opt-out.
- **Meta Conversions API** ([Go](https://github.com/f4llenz/laravel-meta-capi-go), [Rust](https://github.com/f4llenz/laravel-meta-capi-rust)): queued event delivery, with customer contact details hashed before storage.
- **Phone numbers** ([Go](https://github.com/f4llenz/laravel-phone-go)): a port of Laravel Phone.

Open to software engineering roles.
