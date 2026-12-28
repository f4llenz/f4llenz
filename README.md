# F4llen

I build backend systems, mobile apps and developer tools with TypeScript, React Native, Go, Rust, PHP and Laravel. I pay most attention to the failure cases: lost connections, late retries, and payments that finish after a checkout has expired.

I work with parallel AI coding agents and own the specifications, review decisions and releases. More than 3,100 of my pull requests were merged in the 12 months to 27 December 2026, across public and private repositories ([public ones](https://github.com/search?q=author%3Af4llenz+is%3Apr+is%3Amerged+is%3Apublic+merged%3A2025-12-28..2026-12-27&type=pullrequests)).

## Products

Private codebases, covering backend, web and mobile.

**Event ticketing platform.** Ticket sales, guest lists and door check-in, built with Laravel and React Native. The door app is used in production and keeps check-in running when the venue loses its connection.

**Online grocery platform, in development.** Ordering, fulfilment and payments, built with TypeScript, Medusa and React Native, with separate apps for customers and store staff.

## Open source

**[spatie/laravel-mobile-pass](https://github.com/spatie/laravel-mobile-pass/pull/83).** Every Apple Wallet pass carried the same secret, so anyone who opened one could access any other pass whose serial number they knew. I contributed per-pass tokens that holders of older passes can't forge, with a way to keep already issued passes updating. Released as an opt-in mode in [1.12.0](https://github.com/spatie/laravel-mobile-pass/releases/tag/1.12.0).

**[T3 Code](https://github.com/pingdotgg/t3code/pulls?q=is%3Apr+author%3Af4llenz+is%3Amerged).** Eight merged pull requests in the open source app I use to run coding agents, including fixes for [settings saves that reverted edits made on disk](https://github.com/pingdotgg/t3code/pull/18582) and [queued results that switched a thread back to an old model](https://github.com/pingdotgg/t3code/pull/22579).

**[Home Assistant](https://github.com/home-assistant/core/pulls?q=is%3Apr+author%3Af4llenz+is%3Amerged).** Contributions merged into the core project and its documentation.

## Packages

I maintain five packages for Laravel's Go and Rust frameworks.

- **Klaviyo** ([Go](https://github.com/f4llenz/laravel-klaviyo-go), [Rust](https://github.com/f4llenz/laravel-klaviyo-rust)): profiles, events and marketing consent, built so a delayed signup doesn't undo a newer opt-out.
- **Meta Conversions API** ([Go](https://github.com/f4llenz/laravel-meta-capi-go), [Rust](https://github.com/f4llenz/laravel-meta-capi-rust)): server-side ad conversion events, with customer contact details hashed before storage.
- **Phone numbers** ([Go](https://github.com/f4llenz/laravel-phone-go)): a port of Laravel Phone.

Open to software engineering roles.
