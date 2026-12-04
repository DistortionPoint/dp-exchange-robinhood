# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Status: EXPERIMENTAL

Stated here rather than only per-release, because a reader arriving at a specific version
needs it as much as one reading the top.

This package has not run in production. While it is `0.x` the API may change without a
major version. Coverage is uneven by design: fakes are well covered, order placement and
authenticated flows are not.

**Whenever an endpoint moves to `:proven`, the entry that does it states the evidence** —
what was run against the live venue, and when.

## [Unreleased]

## [0.3.119] - 2026-12-04

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.118] - 2026-11-11

### Changed

- Requires `dp_exchange_core` 0.3.123 or later, the release that adds the required
  `start_options/0` and `call_options/1` callbacks and conformance group 55.

### Added

- **`start_options/0` and `call_options/1` declare the option keys each call accepts**
  (DistortionPoint/dp-exchange-core#43). `DpExchange.Robinhood.start_options/0` is the list
  `start_link/1` and `child_spec/1` check against, so a consumer can
  `Keyword.take(opts, start_options())` instead of being refused `:channels` or
  `:priority_symbols` at start. `call_options/1` answers `{:ok, keys}` for a facade function,
  `{:error, :not_supported}` for an endpoint the venue does not serve, and
  `{:error, {:unknown_function, name}}` for anything else. Both read the one list the check
  uses (new public `Rest.allowed_options/1`, which `Rest.validate_opts/2` now calls), and
  `Rest.call_options/2` holds the shared mapping. `Fake` exports both and accepts every key
  the facade declares. Tests: test/dp_exchange/robinhood/declared_options_test.exs.

## [0.3.117] - 2026-10-21

### Fixed (tick AR: documentation against code, tests that cannot fail, order lifecycle)

- **`Fake.cancel_order/3` no longer rewrites an order that is already closed.** It stamped
  `status: :cancelled` and a new `updated_at` on whatever order it found, so a second cancel moved
  a cancelled order's clock and a filled order would have been reported cancelled. The real v2
  cancel answers the order's own state (`V2CryptoOrder`), so the Fake now cancels only a live
  order (`:pending`, `:open`, `:partially_filled`) and answers any other as it stands. Tests:
  `OrderLifecycleTest`, "the Fake never rewrites a terminal order".
- **`get_orders/2` with `:limit` N answers min(N, every matching order), never a short page.** It
  used to fetch one page and return it however few rows it held, with a `next` unread: the venue's
  endpoint has no `limit` parameter, so a page smaller than N was silently a truncated answer. It
  now follows `next` (same 50-page bound, loop guard and host checks) until N rows are held or
  there is no `next`, then returns the first N; a page that reaches N exactly ends the walk with no
  further request; the page bound reached first is `{:error, :history_truncated}`. The Fake caps at
  N too. Tests: `OrderLifecycleTest`, "get_orders/2 :limit is a cap" (walks past a short page,
  stops at exactly N, takes N of a larger page, bound refuses, loop refuses).
- **A venue order row whose state contradicts its own fill is refused, not built.** Core's
  `Order.new/1` raises on `filled`/`partially_filled` with nothing filled, on `pending`/`open`/
  `partially_filled` with the whole size filled, and on `filled` with only part filled; this
  package built the struct by literal and would have handed a consumer an order that raises when
  it is rebuilt. Such a row is now `{:error, :unexpected_response_shape}` from `get_order/3`,
  `cancel_order/3` and `get_orders/2` (the whole list), and `{:error, {:order_unconfirmed, id,
  :unexpected_response_shape}}` from `place_order/3`. An unstated fill or size (`nil`, which
  includes a quote-sized order's `quantity`) judges nothing, and `cancelled`/`rejected` are never
  judged on fill. The Fake's orders (open, nothing filled, a size above zero, a declared
  time-in-force, no legs, and `cancelled/1` only on a live order) are consistent; a test rebuilds
  every one through `Order.new/1`. Tests: `OrderLifecycleTest`, "a row whose state contradicts its
  own fill is refused" and "every order the Fake answers is one Order.new/1 accepts".
- **`get_order/3` and `cancel_order/3` refuse an answer about a different order.** A row whose `id`
  is not the one asked for (compared down-cased: ids are UUIDs) is
  `{:error, :unexpected_response_shape}`, not a cancel or read "confirmed" for an order the caller
  did not name. Two `RequestIntegrityTest` cases (`get_order/3` for `x/cancel/?y=1`,
  `cancel_order/3` for `a/b#c`) fed a row naming order `x` and asserted `{:ok, _}`, i.e. that the
  substitute is accepted; they now expect the refusal (they still assert the request path).
  Tests: `OrderLifecycleTest`, "an answer about a different order is refused" (mismatch refused
  on both reads, upper-case UUID accepted, the Fake answers its own id).

### Documentation

- `usage-rules.md` said the package "Requires `dp_exchange_core ~> 0.3.114`"; the floor in
  `mix.exs` is `~> 0.3.119`. The README's install and pin lines read `~> 0.3.116`. (The doc was
  wrong, the code right.)
- The order-refusal sequence of `place_order/3` was documented in an order the code does not
  follow (a missing quantity was listed ahead of an unsupported type). The real sequence is now
  stated, in `usage-rules.md` and `Rest.place_order/3`: request is a map, unread key, `symbol`,
  `side`, `order_type`, `time_in_force`, `quantity`, the price fields the type does not use,
  `price`, `stop_price`, `client_order_id`, account option, credentials. (The code is shared with
  the Fake and unchanged.)
- The order-read mapping is now written down: every vendor `state`, `side`, `type` and
  `time_in_force` and what it becomes; that a venue word in the wrong case is `{:unknown_enum, _,
  _}`; that `filled_quantity` and `average_price` survive a cancel after a partial fill; that the
  `executions` list is not decoded; that an order sized in `quote_amount` has `quantity: nil`; and
  that a cancel of an already-filled order answers `{:ok, %Order{status: :filled}}`.
- The vendor's v2 order list has no `partially_filled` state filter (its v1 list had one), so
  `state: :partially_filled` is refused; the docs now say so, and that a caller who needs every
  live order reads without `:state`, since the vendor does not say whether `open` includes a
  partly filled order.
- The `:limit` docs (`usage-rules.md`, `Rest.get_orders/2`, the facade) state the precise rule:
  min(N, everything that exists), `:history_truncated` if the page bound is hit first.

### Tests

- `OrderLifecycleTest` reads the vendor's OpenAPI enums from the committed document
  (`test/support/vendor_spec.ex`) and walks every `OrderResponse` state, side and type, every
  `TimeInForce` value and every enum of the order-list filters, so a word the vendor adds fails
  a test instead of becoming `nil`. Also: an order cancelled or failed after a partial fill keeps
  its fill, the filled size is not summed from `executions`, a wrong-case venue word is refused
  on a read and a cancel, and a quote-sized order's `quantity` is `nil`.
- `TradingTest`'s order-state test now asserts the size, fill, average price and limit price (it
  asserted only status, side, type, symbol and fee), and the facade test asserts the order the
  place and read calls return instead of `{:ok, _}`. A test named for "oldest row first" that
  asserted only that the venue's order is kept is renamed to say so.

### Dependencies

- `dp_exchange_core` floor raised to `~> 0.3.120` (tick AR: conformance group 54 rebuilds
  every Order and Fill the Fake answers through `new/1`, and `Order.new/1` refuses a status
  that contradicts its filled quantity; groups 33, 35 and 37 no longer pass having examined
  nothing).

## [0.3.116] - 2026-10-21

### Fixed (tick AQ: numbers and identifiers, start-up and options, unbounded state)

- **An order amount past the vendor's documented precision is refused, not sent.** A quantity,
  price or stop price accepted up to 40 fractional digits. The vendor documents `asset_increment`
  and `quote_increment` as "up to 18 decimal places" (`V2TradingPair`,
  `docs/reference/robinhood/openapi`), so an amount with a 19th fractional digit is a multiple of
  no increment and could only be refused by the venue or rounded by it, the substitute this family
  refuses. Now `{:invalid_quantity | :invalid_price | :invalid_stop_price, value}` for more than 18
  fractional digits or more than 34 digits in all (and `{:invalid_field, :quantity}` on the
  estimate call), on the Fake alike. An accepted amount is still sent in full notation and never
  rounded or reformatted (`"1e-8"` is `"0.00000001"`; trailing zeros are kept, so a 19 digit
  `"0.1000000000000000000"` is refused and `"0.1"` is what to send). Per-pair increments and
  `max_order_size` stay the venue's to state (`quantization/2`). Tests: `TickAqTest`, "an order
  amount is bounded by what the vendor documents".
- **A venue number past 34 digits is unreadable.** `Rest.decimal/1` bounded the exponent to
  +-1000 but not the coefficient, so a 100,000 digit string parsed and then cost every compare a
  consumer made. A coefficient of 35 digits or more is now `nil` like `NaN`, so a book side,
  holding, buying power, order amount or fee carrying one is the usual `{:invalid_decimal, field,
  value}` and an increment or size limit is stated as `nil`; never truncated. Tests: `TickAqTest`,
  "a venue number past 34 digits is unreadable".
- **A symbol is validated before it is signed into a request line.** `subscribe/2`,
  `update_symbols/2`, `unsubscribe/2` and a feed's boot `symbols:` accepted any non-blank string,
  so `" BTC-USD"`, `"BTC USD"` or a megabyte of text was kept in the wanted set and polled every
  cycle, to be refused by the venue and bisected. A symbol is now 1 to 32 characters of ASCII
  letters, digits and `-_.`; anything else is `{:error, {:invalid_symbols, list}}` (a feed started
  with one stops with `{:invalid_option, :symbols}`), on the Fake alike. Test: `TickAqTest`, "a
  symbol is 1 to 32 characters".
- **A tree that could never poll refuses to start.** `DpExchange.Robinhood.start_link/1` (and
  `Fake.start_link/1`) now judge their options first: a key the tree does not read is
  `{:error, {:unknown_option, key}}` (a misspelt `start_dely_ms:` used to start a feed that polled
  at once), options that are not a keyword list are `{:error, {:invalid_options, value}}`, and
  `environment: :sandbox` is `{:error, {:unsupported_option, :environment}}`. **Credentials are
  judged with the signer's own rules at start**: a private key that is not the base64 32-byte
  Ed25519 seed is `{:error, {:invalid_private_key, reason}}`, a blank or partial pair (a `.env`
  line `NAME=` is `""`) is `{:error, {:missing_credentials, :robinhood}}` and padding or a control
  character is `{:error, {:invalid_credentials, :robinhood}}`; none names a value. Before, the
  tree started and every poll failed `invalid_private_key` for the life of the process.
  Credentials that are absent, `nil` or `%{}` still start, as before. The keys are
  `Rest.function_options(:start_link)` plus the transport keys. Tests: `TickAqTest`,
  "DpExchange.Robinhood.start_link/1 judges its options and its credentials".
- **A feed refuses a request option it would fail on every cycle.** `Feed.init/1` stops with
  `{:invalid_option, key}` for a `base_url:` that is cleartext (non-loopback `http`), schemeless or
  not a string, and for a `timeout:`, `retry_attempts:`, `retry_delay:`, `max_body_bytes:`,
  `weight:`, `max_retry_after_s:`, `log_requests:` or `rate_limit_blocking:` that
  `Core.HttpClient` would raise `ArgumentError` on. That raise happened inside the poller's fetch,
  was counted as a failed fetch and repeated every cycle, so a mistyped option looked like a venue
  outage. `nil` is absent, as everywhere. Test: `TickAqTest`, "a feed refuses a request option it
  would fail on every cycle".
- **The wanted set and the subscribers are bounded.** `subscribe/2` and `update_symbols/2` kept
  any number of symbols, and registered subscriber NAMES (which are never monitored, so never
  pruned) any number of atoms. Now `{:error, {:too_many_symbols, 1000}}` for a wanted set past
  1,000 distinct symbols and `{:error, {:too_many_subscribers, 1000}}` for a 1,001st distinct data
  or notice subscriber; an already registered one is never refused. A refused call is refused
  whole and keeps nothing, **not even a monitor** (the cap is judged before the pid is
  monitored). The Fake refuses the same. At 1,000 symbols a cycle is ten bulk requests, 20 a
  minute against the vendor's documented 100. The figures are this package's own, not the
  venue's. Tests: `TickAqTest`, "the wanted set is bounded" and "subscribers are bounded".
- **A forwarded `name: nil` is the default name.** The facade's, the tree's, the feed's and the
  Fake's `child_spec/1` took `Keyword.get(opts, :name, default)`, so a `nil` (this family forwards
  `opts` unchanged) became the child id `nil`, and `Supervisor.start_link/1` registered nothing
  for it while its ledger, limiter and feed took the default names. Now `Config.opt/3`, as the
  derived process names already read it. Test: `TickAqTest`, "a forwarded name: nil".
- **Verified, no change: an add/remove cycle returns the feed's state to its start.** Symbols,
  `added`, `refused`, the subscriber sets, monitors and `dropping`, and the poller's own symbols,
  `scheduled`, `refused`, `last_ok` and `timers`, are all back to their starting sizes after
  `subscribe/2`, a venue refusal, `unsubscribe/2` and the subscribers dying, repeated. Test:
  `TickAqTest`, "an add/remove cycle leaves no residue".

### Changed

- `DpExchange.Robinhood.start_link/1` returns `{:error, term()}` for the refusals above instead of
  starting. A consumer passing an option this tree never read (and which was silently ignored)
  must now remove it.

### Dependencies

- `dp_exchange_core` floor raised to `~> 0.3.119` (tick AQ: value types refuse non-positive
  prices and negative sizes, conformance groups 52 and 53, group 26 requires coverage to
  empty after the last unsubscribe).

## [0.3.115] - 2026-10-20

### Dependencies

- **Requires `dp_exchange_core ~> 0.3.116`** (was `~> 0.3.114`). Its conformance groups
  now have teeth this package passes: group 39 counts a success only if it holds something to
  inspect, group 37 judges a bar's timeframe label, group 42 requires the sent
  `client_order_id` on `:order_unconfirmed`, and group 19 checks all 37 secret names.

### Fixed (tick AP: time, clocks and timers)

- **A caller-pinned `:timestamp` is no longer replayed on a retry.** `Rest` re-signs every
  retry, but the signer passed the same `opts` each time, so a present `:timestamp` was signed
  again as given and a retry sent after the venue's 30-second window carried the stale stamp it
  existed to avoid. The pin now signs the first attempt only (two signings on a blocking
  limiter); every later signing reads the clock. Test: `RestTest`, "a pinned :timestamp signs
  the first attempt only".
- **A cycle report from a replaced poller is ignored.** `Feed` now numbers its pollers and each
  cycle's `:poll_result` / `:poll_budget` carries the number of the poller that ran it. A
  report already queued when that poller crashed could close the `:link_down` the crash had
  just opened ("poll is answering again") before the replacement had polled, or move the
  budget latch. Test: `FeedTest`, "a cycle report from a replaced poller".
- **A venue timestamp is ISO 8601 with an offset or `nil`; a number is no longer read as an
  epoch.** `Rest` accepted an integer (or integer string) and guessed seconds or milliseconds
  from its magnitude (above 1e11 was ms). The vendor documents no epoch field: its examples
  and fixtures are ISO 8601 with `Z`, and `OrderResponse.created_at` / `.updated_at` are a bare
  `string` that no `required` list names, so the guess was a nearby substitute for an error and
  an unreadable stamp is "not said" (`nil`), never a refusal of an order that exists.
  `venue_time` / `created_at` / `updated_at` from a numeric stamp are now `nil`, as an
  unparseable one already was; an offset is converted to UTC and a stamp with no zone is `nil`.
  No field this package decodes is a `required` timestamp (`OrderExecution.timestamp` is, and
  is not decoded). Tests: `RestTest`, "an epoch is not a documented spelling" and "an ISO
  instant with an offset"; `UnexercisedBranchesTest`, "reads ISO 8601 with an offset as UTC".
- **Docs:** `Robinhood.start_link/1` now names the ledger beside the limiter and the feed
  (`:rest_for_one`); `usage-rules.md` states that the poll cadence runs from the end of a
  cycle and what a venue timestamp may be.

### Changed

- Documented that the poll interval runs from the end of a cycle (`Core.PollingFeed`), so the
  period is the interval plus the cycle's duration. `usage-rules.md` states the pinned
  `:timestamp` rule.

## [0.3.114] - 2026-10-20

### Dependencies

- **Requires `dp_exchange_core ~> 0.3.114`** (was `~> 0.3.111`). The conformance suite now runs
  group 51 against this package: its supervisor, feed, ledger and socket are started with
  canary credentials (`test/support/process_probe.ex`) and `:sys.get_status/2` of each must
  not print one. 0.3.114 also refuses an improper-list `opts` instead of raising.

### Fixed (tick AO: secret hygiene and process identity)

- **`{:error, {:invalid_options, value}}` no longer carries a credential.** Options passed as a
  map, or the credentials map passed where the options go, were inspected into the error tuple
  (`bounded_raw/1` cuts at 64 characters and ten elements; a 44-character base64 seed fits in
  both). The value is now walked first and every `credentials`, `api_key` and `private_key`
  entry (atom or string key, nested maps and lists, improper tails) is replaced by `:redacted`.
  The same value rides the `ArgumentError` the Fake and the facade raise for `coverage/1`,
  `coverage_by_kind/1` and `wanted/1`.
- **Credentials in the wrong shape no longer reach a crash report.** A keyword list or a
  string given as `credentials:` stayed in the supervisor's stored start argument and then in
  the `FunctionClauseError` argument list when `Feed.init/1` tried to wrap it; a host's own
  credentials struct made `Credentials.wrap/1` raise `Protocol.UndefinedError`, which prints the
  struct. `Credentials.wrap_opt/1` now replaces such a value with the marker `:invalid`,
  `Credentials.wrap/1` converts a foreign struct to a map first, and `Feed` refuses to start with
  `{:error, {:invalid_option, :credentials}}` (a map or `nil` is still accepted; `nil` is still
  refused at the first fetch as `missing_credentials`).
- **Remembered-refused symbols are probed one request each, not as a bisected batch.** They
  were asked for together and bisected again whenever that batch was refused: about 2M - 1
  requests a cycle for M symbols that are all still refused (over the venue's 100 a minute at
  M of 50). Now M requests a cycle, each still reporting its own refusal once per cycle or
  rejoining when it answers; the order rotates with the cycle so a budget too small for all of
  them starves a different one each time, and a 401 or 403 ends the probes. No existing test
  pinned the batch pattern (every one has a single remembered symbol, which is one request
  either way). New test: 10 refused symbols among 40 cost 11 requests in the second cycle,
  one of 30 symbols and ten of one.
- **A second tree needs only its own `name:`.** The feed and limiter default names were fixed,
  so a second tree collided on both unless `feed:` and `limiter:` were also given. With no
  explicit `feed:` / `limiter:` they are now derived from the tree's `name:`
  (`<name>.Feed`, `<name>.RateLimiter`); the default tree name, no name, or a name that is not
  an atom keep today's `DpExchange.Robinhood.Feed` / `RateLimiter`. The feed is handed the
  limiter the tree started. Every facade call that addresses a feed or limiter now accepts
  `name:` (in `Rest.function_options/1`; the Fake accepts it and ignores it, as it has no
  tree) and resolves the same derived names; `feed:` and `limiter:` still win.
- **A crashed `Feed` no longer loses the symbols and subscribers added since boot, silently.**
  The supervisor restarted it from the tree's static options, so every `subscribe/2`,
  `update_symbols/2`, `unsubscribe/2` and `subscribe_notices/1` since was gone and no one was
  told. New `DpExchange.Robinhood.Ledger` (per tree, `<name>.Ledger` or `ledger:`) is started
  first under `:rest_for_one`; the feed writes a snapshot of its wanted symbols and its data and
  notice subscribers after every accepted change (a refused call writes nothing) and, after a
  restart, reads it back in `handle_continue/2` (`init/1` does no work), re-monitors the pids
  and sends each notice subscriber a `:coverage_change` notice with
  `details.reason: :feed_restarted` (a kind Core already defines). Credentials are not stored
  (they stay in the tree's wrapped start arguments); observed state (refused symbols) is
  re-learned. A limiter crash now also restarts the feed behind it, which resumes the same way.
  Existing test changed: the tree now has three children (`robinhood_test.exs`). New tests:
  kill the feed, same wanted set, the subscriber still receives deliveries and the notice.

### Audited, no change (tick AO)

- Signing: the base64 seed is decoded per request, inside `Auth.headers/5`, and used directly
  as the Ed25519 private key; it is held by no process state, no closure outlives the request
  (the signer closure captures the wrapped credentials and is called by Core per attempt) and
  no error tuple names a value or a field.
- Polling cost: one bad symbol among a 100-symbol chunk costs 1 + 2 x ceil(log2 100) = 15
  requests the first cycle and then 2 a cycle (the bulk request without it, and the remembered
  symbol on its own), because `state.refused` remembers it until it delivers again or leaves
  scope. A 401 or 403 is never split. (M remembered symbols: see the fix above.)
- No `String.to_atom`, no ETS, `:persistent_term`, Registry or `:global` use, and no `Logger`
  call in `lib/`.

## [0.3.113] - 2026-10-19

### Dependencies

- **Requires `dp_exchange_core ~> 0.3.111`** (was `~> 0.3.109`). That release refuses a GET with a body
  before sending (Req 0.7.0-0.7.2, which the Core floor admits, sent it as a retried POST) and
  refuses URL userinfo over plain http.

### Changed (tick AN: tests, HTTP paths and consumer docs audited against the vendor's document)

- Ed25519 signing re-checked against the committed OpenAPI document: the message
  (`api_key <> timestamp <> path-with-query <> METHOD <> body`), standard base64, whole-second
  timestamp and the 30-second window all match, and every attempt is signed afresh. No code
  change. The published `x-signature` vector is still reproduced byte for byte.
- `usage-rules.md`: new "What every HTTP answer becomes" section. It states what a read, a
  429, a non-JSON or wrong-shape 2xx, an oversized response, a placement and a cancel each
  answer, including that a 4xx other than 400/401/403/404 on a READ is a plain
  `{:error, {:exchange_error, :robinhood, "HTTP n: ..."}}` (the every-4xx-is-a-refusal rule is
  the write rule). It also names the tuples it used to leave out: `{:unknown_enum, field,
  value}`, `{:missing_required_field, :increments}`, `{:unsupported_side, v}`,
  `{:error, :empty_result}`, `{:error, :symbol_not_in_response}` and
  `{:error, :too_many_trading_pair_pages}`. The stated `dp_exchange_core` floor was
  `~> 0.3.101`; `mix.exs` has required `~> 0.3.109` for a while.
- `README.md` pinned `~> 0.3.92`; it now says `~> 0.3.112`. The idea doc
  `docs/design/ideas/bulk-best-bid-ask-fetch.md` named `Feed.fetch_all/5` and a
  `Rest.first_result/1` that do not exist (`fetch_all/6`, `Rest.result_for/2`).
- Dependency floors (decimal 2.0.0 and 3.x, jason 1.4.0, Elixir 1.18) re-read call by call in
  `lib/` and `test/`: every `Decimal` call (`new`, `parse`, `from_float`, `compare`, `equal?`,
  `gt?`, `lt?`, `nan?`, `inf?`, `negative?`, `positive?`, `add`, `sub`, `to_string/2`) exists in
  2.0.0; `lte?`/`gte?` (added in 2.2) are not used anywhere. No change.

### Tests

- Signatures are now verified, not just present. New `test/support/signature_check.ex`
  recomputes the signed message from the request as it ARRIVED (path with query string,
  uppercase method, the body bytes) and verifies `x-signature` under the seed's public key,
  with the 30-second freshness window. Used by: the query-string test in `rest_test.exs` (it
  asserted only that the query reached the wire), the cancel test in
  `request_integrity_test.exs` ("signs the empty string" asserted only an empty body), the
  trailing-slash test in `transport_security_test.exs` (its moduledoc claimed a signature check
  nothing made), and new tests that a placement's signature covers the exact body sent, that a
  read signs its query string, and that all three attempts of a retried placement verify.
- New `http_paths_test.exs` (lens J), each a gap with no test before it: a transport failure
  (`:timeout`, `:closed`, `:econnrefused`) on a placement is `order_unconfirmed` under the one
  key every attempt carried, on a cancel is a plain error sent once, on a read is retried to
  `retry_attempts`; a 2xx of `null`, a number, a boolean, a list, a bare JSON string or nothing
  on EVERY read and on a placement; the vendor's `ErrorResponse` shape for the unlisted-symbol
  400, for 401/403/404 and for an order's 404; a read's 429 (sent once, never a refusal) and
  503 (retried); a placement's response past `max_body_bytes`.
- `order_writes_test.exs`: "a 2xx that is not JSON is unconfirmed" served the body as
  `application/json`, so it never reached the `text/html` path `Rest` classifies and asserted
  nothing about the reason; it now pins `{:undecodable_response, :robinhood}` for text and keeps
  a separate case for a body that claims to be JSON.
- `trading_test.exs`: a refused write matched `{:refused, _}`, which any reason satisfies; it
  now pins `{:venue_error, 400, "insufficient funds"}`. A describe block still said "the third
  price" where the package documents two. `feed_test.exs`: two tests named "a bisected request
  is capped to the budget left" never observed the cap (a `plug:` cannot see request options);
  renamed for what they prove.

## [0.3.112] - 2026-10-19

### Fixed

- A `:timestamp` option that is not a positive integer of seconds is now
  `{:error, {:invalid_field, :timestamp}}` before anything is signed or sent (facade, Fake and
  `Auth.headers/5`; credentials are checked first in `Auth`). It reached `to_string/1`: a float
  signed as `"1.7e9"`, a map raised in the caller's process, and on `place_order/3` a signing
  failure would have read as an unconfirmed write. A string timestamp that used to be signed
  verbatim is now refused.
- `Fake` refuses a `:base_url` the real path would not sign for (`{:insecure_url, :robinhood}`,
  `{:invalid_base_url, :not_a_string}`) on all eleven request-sending calls, after arguments
  and options and before credentials (`place_order/3`: after credentials, as `Rest` does). It
  used to serve a call the venue package refuses. New `Rest.check_base_url/1` shares the rule.
- `Feed` raises the poller's `fetch_timeout_ms` to `:bisect_budget_ms` plus 10s when that is
  above the 30..60s `PollingFeed` derives from the interval. A larger budget used to be killed
  by the fetch timeout part-way through a bisection, losing every finding. Defaults unchanged.
- `Feed` sends one `:link_down` per unanswered-coverage outage instead of one per `coverage/1`
  read while the poller is unresponsive (a health check reading every few seconds flooded every
  notice subscriber); the next good poll still closes it with the one `:link_up`.
- `Fake.get_estimated_price/5` no longer answers a row whose `side` is `"both"`: the vendor's
  `V2EstimatedPrice.side` enum is `bid` / `ask`, so a `both` request now gets a bid row then an
  ask row per quantity. Their order at the venue is unmeasured.
- `Feed` closes an outage that has nothing left to deliver. `Core.PollingFeed` never polls an
  empty symbol set, so a `:link_down` (a crashed poller, an unanswered coverage read) opened
  while no symbol was wanted stayed open until a symbol was added. The restarted, idle poller,
  or emptying the set while an outage is open, now sends the one `:link_up`
  (`details.reason: :poll_idle`, `symbols: []`).
- `Feed`: `update_symbols/2` against a poller that has just died was checked for the exit it
  was feared to raise. `PollingFeed.update_symbols/2` is a cast, so it cannot exit, and the
  restart that follows the pending `EXIT` is built from `state.symbols`. Pinned by a test; no
  behaviour change.
- Tests: the canned venue bodies for `best_bid_ask`, orders, accounts and holdings now use the
  vendor schema's types (JSON numbers for `bid`, `ask` and order amounts, a `results` page for
  accounts). The hostile-input tests keep their string and malformed forms on purpose.

## [0.3.111] - 2026-10-18

### Changed

- `market_status/1` (facade and Fake) now checks its options like every other call: it sends no
  request and reads no key, so anything but `:credentials` is `{:error, {:unknown_option, key}}`
  (`timeout:` included) and a non-keyword is `{:error, {:invalid_options, _}}`. It used to
  accept and ignore any options. The answer for valid options is still `{:ok, :open}`.
- `cancel_order/3` (facade and Fake) no longer accepts `:retry_attempts` or `:retry_delay`: a
  cancel is an unkeyed write sent exactly once, so either key (any value) is
  `{:error, {:unknown_option, key}}` before anything is sent. It used to accept the key and
  overwrite it internally. `place_order/3` keeps both (it retries under `client_order_id`).
- Hot paths: the duplicate-order-id check in `get_orders/2` is one `MapSet` pass instead of
  `ids -- Enum.uniq(ids)` (quadratic in history length), and `Feed` collects a cycle's chunk
  outcomes by prepending and concatenating once instead of `acc ++ outcomes` per chunk. No
  behaviour change.

## [0.3.110] - 2026-10-18

Depends on dp_exchange_core 0.3.105 (conformance group 46: a call that sends no request takes no transport key).

### Changed

- **BREAKING:** a call that sends no HTTP request (`subscribe/2`, `unsubscribe/2`,
  `update_symbols/2`, `subscribe_notices/1`, `coverage/1`, `coverage_by_kind/1`, `wanted/1`)
  accepts only its own keys (`:feed`, `:to`, and the four unsupported market keys where they
  were listed) plus `:credentials`. A shared transport key it could never honour (`:timeout`,
  `:plug`, `:retry_attempts`, `:limiter`, `:weight`, `:max_body_bytes`, ...) now answers
  `{:error, {:unknown_option, key}}` on the facade and the Fake, and the three reads raise
  `ArgumentError`, instead of being accepted and ignored. This includes `:environment`: on a
  no-request call it is no longer checked for a value, it is simply not an allowed key
  (`{:unknown_option, :environment}`). Every request-sending call still reads every shared
  transport key, so its list is unchanged. `Rest.function_options/1` documents the split.

## [0.3.109] - 2026-10-18

Depends on dp_exchange_core 0.3.103 (conformance groups 44, fake export parity, and 45, notice shapes).

### Changed

- **BREAKING:** `:environment` is refused unless absent, `nil` or `:production`. It is one of
  Core's shared transport keys, so the unknown-option check accepted `environment: :sandbox`,
  and Robinhood Crypto has no sandbox: the call (a `place_order/3` among them) went to
  production under a name that said it was a test. Every facade call and the Fake now answer
  `{:error, {:unsupported_option, :environment}}` before anything is signed or sent;
  `coverage/1`, `coverage_by_kind/1` and `wanted/1` raise `ArgumentError`; a `Feed` started
  with one stops with `{:invalid_option, :environment}`. `Rest.check_environment/1` is the one
  check.

### Fixed

- `:adapter`, `:weight`, `:max_retry_after_s` and `:max_body_bytes` passed the option check
  and were then dropped before `Core.HttpClient`, so `max_body_bytes: 1_024` bounded nothing
  and `weight:` never reached the limiter. They are forwarded on every signed call, and by the
  poll (`Feed`) too.
- `Feed` defined no `handle_cast/2`, so a stray `GenServer.cast/2` to it crashed it, losing
  every `update_symbols/2` and `subscribe_notices/1` made since boot. Ignored now, as an
  unknown `handle_info/2` message is.
- `Rest.asset_codes/1`'s `@doc` said `get_balances/2` sends each code as an `asset_code`
  parameter; it sends one code and narrows two or more locally. Doc corrected.

## [0.3.108] - 2026-10-17

### Changed

- **BREAKING:** a facade option the call does not read now answers
  `{:error, {:unknown_option, key}}` instead of being silently ignored (`limt:`, `sinse:`,
  and stray keys copied from another venue such as `account_id:`/`account_hash:`), on every
  option-taking call and on the Fake; `coverage/1`, `coverage_by_kind/1` and `wanted/1` raise
  `ArgumentError`. Decided with `DpExchange.Core.Options.check/2` against
  `Options.transport_options/0` plus the per-function table `Rest.function_options/1`, before
  anything is signed or sent. `Rest.validate_opts/1` and `validate_market_opts/1` became
  `/2` (they take the function name) and delegate to `Options.check/2`. The Fake checks
  options before consulting an injection, so a refused call no longer consumes a queued
  outcome. Requires `dp_exchange_core ~> 0.3.101`.

### Fixed

- Options that are not a keyword list (a map, a string, an improper list) are refused as
  `{:error, {:invalid_options, value}}` by every facade call that reads them, on the Fake as
  well. They raised `FunctionClauseError`/`ArgumentError` in the caller's process,
  `place_order/3` and `cancel_order/3` among them. `coverage/1`, `coverage_by_kind/1` and
  `wanted/1` have no error channel and raise `ArgumentError` (bounded value) instead of
  answering an empty "nothing covered".
- The contract's market-data options `:limit`, `:depth`, `:since` and `:include_partial` are
  `{:error, {:unsupported_option, key}}` on `get_top_of_book/2`, `get_symbols/1`,
  `list_instruments/1`, `subscribe/2` and `update_symbols/2` (and the Fake's). They were
  accepted and dropped, so `get_symbols(limit: 1)` returned the whole catalogue to a caller
  who believed it had asked for one row. `get_orders/2` keeps its `:limit` (one page).
- `get_balances/2` refuses a holding quantity the venue sent and this package cannot read
  (`NaN`, `Infinity`, text, a boolean) or that is negative, as `{:error, {:invalid_decimal,
  :balance | :available_balance, value}}`. It carried `nil` ("unknown") for a value the venue
  did state, and a negative holding as the number sent. A null, empty or absent quantity is
  still `nil`.
- `get_balances/2` refuses a negative account `buying_power` as `{:error, {:invalid_decimal,
  :buying_power, value}}` instead of returning it as the cash balance. Zero is kept.
- Negative `refute_receive` windows in the feed tests raised to 500 ms (were 200 and 300).

## [0.3.107] - 2026-10-17

### Fixed

- `DpExchange.Robinhood.Fake` now exports every public function the facade does. It was
  missing `venue_does_not_serve/0` and `quotes/0`, so a consumer's tier-1 test calling
  either raised `UndefinedFunctionError` where production answered. Both delegate to the
  real facade. A parity test fails if the two modules' function lists ever diverge.

## [0.3.106] - 2026-10-17

### Dependencies

- Requires `dp_exchange_core ~> 0.3.99`: its tightened conformance groups 12 and 38 run
  against this package's fake and pass.

### Fixed

- `get_balances/2` with two or more `asset_codes:` no longer sends a repeated `asset_code`
  query parameter. The vendor documents `asset_code` as one string and never says it repeats
  (unlike `symbol`), so a venue keeping only the last value would have answered one asset and
  read as "no other asset held". One code is still sent as the venue's filter; several are
  asked for as the whole account and narrowed in the package. The narrowing is also applied to
  a single code, so a venue that ignores its filter cannot widen the answer, matches codes
  case-insensitively (the cash row too, and `Fake.get_balances/2`), and never hides a row whose
  `asset_code` it cannot read.
- `get_estimated_price/5` refuses more than the vendor's stated maximum of 10 quantities per
  request as `{:error, {:too_many_quantities, 10}}`, locally and unsent (the Fake refuses it
  identically, after the per-quantity checks), instead of sending a request the venue 400s.
- The poll now forwards `retry_delay:` to its requests like `retry_attempts:` and `timeout:`
  (the facade's calls accepted it and the feed silently dropped it).

### Changed

- `usage-rules.md` lists every option the supervision tree reads, and documents the
  `asset_codes:` and `get_estimated_price/5` behaviour above.

## [0.3.105] - 2026-10-16

### Changed

- The contract test opts into Core conformance group 42 (`ambiguous_place_order:`): the real
  `place_order/3` with a 503 on every attempt must answer `order_unconfirmed`. Requires
  `dp_exchange_core ~> 0.3.98`.

## [0.3.104] - 2026-10-16

### Changed

- `place_order/3` now states its retry count (3, re-signed per attempt, safe because
  `client_order_id` is the venue's idempotency key) instead of relying on Core's default,
  which Core 0.3.98 lowers to one attempt for a POST. A caller's `:retry_attempts` still wins.

## [0.3.103] - 2026-10-16

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.102] - 2026-10-16

- **Feed releases the symbols of a dead subscriber (tick AG).** `subscribe/2` registered a
  monitored data subscriber, but when the last one died (and the feed had no boot
  `:subscriber`) its symbols stayed in the polled set, so the poller kept requesting books
  nobody could receive. The symbols added for registered subscribers are now tracked and
  released when the last registered subscriber goes; boot-configured symbols and a feed
  with a boot `:subscriber` are untouched. `update_symbols/2` makes the set configuration.
  The Fake already refused `:cursor` as `{:invalid_field, :cursor}` (as the real path does for
  a blank or non-string cursor); no change there.

## [0.3.101] - 2026-10-15

- **Fake/real parity, input-validation parity and decoder edge cases (tick AF).**
  - `Fake.get_estimated_price/5` added. The facade's one public function outside the
    behaviour had no fake, so a consumer swapping the fake in got an undefined function. It
    refuses what `Rest.get_estimated_price/5` refuses, in the same order (symbol, side,
    quantity, credentials; an unlisted symbol is `{:refused, :not_listed}`) through the new
    `Rest.estimate_request/3`, and answers only fields it can state (no fees).
  - `get_orders/2` validated `:limit` nowhere: `0`, `-1`, `1.5` and `"ten"` all meant "one
    page". It must now be a positive integer (or absent or `nil`), otherwise
    `{:error, {:invalid_field, :limit}}` before anything is signed, in `Rest` and in
    `Fake.get_orders/2` (`Rest.validate_limit/1`).
  - **Behaviour change: reads refuse a plausible-but-wrong decode.**
    `get_order/3`, `get_orders/2` and `cancel_order/3` answer
    `{:error, {:invalid_decimal, field, value}}` for a present amount that is unreadable or on
    the wrong side of zero (size, `price`, `stop_price` not positive; filled size, average
    price, fee negative). They used to decode it as `nil` or as a negative `Decimal`. The
    answer to `place_order/3` is unchanged (the order exists).
  - **Behaviour change: duplicates are refused.** A history listing an order id twice is
    `{:error, {:duplicate_order_id, id}}`; two holdings for one asset
    `{:error, {:duplicate_asset, code}}`; two accounts with one number
    `{:error, {:duplicate_account, number}}`; a pair listed twice with different meanings
    `{:error, {:duplicate_symbol, symbol}}` from `list_instruments/2` (an identical repeat is
    one entry). `get_symbols/2` lists each pair once.
  - **Behaviour change:** a top of book with the bid above the ask is
    `{:error, {:crossed_book, bid, ask}}` (the poll drops that symbol for the cycle). An
    estimate row carrying a negative number is `{:invalid_decimal, key, value}`, and a row
    that is not an object refuses the whole answer as `{:error, :unexpected_response_shape}`
    (it was carried as sent). An improper quantity list (`[1 | 2]`) is
    `{:invalid_field, :quantity}`; it raised.
  - No `Process.send_after` exists in this package (the poll's timers live in
    `Core.PollingFeed`), so there is no stale-timer finding here.
  - Tests: `test/dp_exchange/robinhood/parity_edge_cases_test.exs`.

## [0.3.100] - 2026-10-15

- **`dp_exchange_core` floor raised to `~> 0.3.95` (tick AE).** The old floor predated `wanted/1`
  (0.3.93), the conformance group 41 options this package's contract test passes (0.3.94,
  ignored by an older Core: a silent pass) and the groups that no longer pass vacuously
  (0.3.95).

- **Documentation accuracy and test margins (tick AE).** No runtime behaviour changed.
  - `usage-rules.md` said `get_accounts/2` reads only the first page; it walks every page
    (bounded at 50, `{:error, :too_many_account_pages}`), as `Rest.get_accounts/2` has since
    the account-paging fix. It also listed `{:missing_field, :symbol}` for `place_order/3`;
    an absent symbol is `{:invalid_symbol, nil}`. `Rest.place_order/3`'s doc is corrected the
    same way.
  - `Rest.get_top_of_book/3`'s doc said `Feed` falls back to it per symbol when a bulk request
    is refused; `Feed` bisects through `get_top_of_book_bulk/3` and never calls it.
    `Rest.get_estimated_price/5` now names `{:unsupported_side, side}`; `Fake.get_top_of_book/2`
    now says an unlisted symbol is `{:refused, :not_listed}`.
  - `Supervisor`'s limiter comment claimed the venue publishes no burst depth; the limiter is
    given the documented burst of 300 from `capabilities/0`. `Feed.start_link/1`'s doc now
    states that a non-integer `:max_queue_len` raises from `init/1`.
  - Tests: `assert_receive_timeout` is 5_000 ms suite-wide (ExUnit's 100 ms default flaked
    every bare `assert_receive` under a full `--cover` run).

## [0.3.99] - 2026-10-14

### Added

- The conformance suite runs Core's group 41 (family reasons) with `unlisted_symbol:` and
  `padded_credentials:`, so an unlisted symbol answering anything but `{:refused, :not_listed}`
  or a padded credential answering anything but `{:error, {:invalid_credentials, venue}}` fails
  this package's own suite. `dp_exchange_core` 0.3.94.

## [0.3.98] - 2026-10-14

- **Facade consistency (tick AD part 2)**. Items marked BREAKING change a returned reason:
  - BREAKING: `get_top_of_book`, `quantization` and `get_estimated_price` answer the venue's
    400 `"Invalid symbol: X"` as `{:refused, :not_listed}` (was
    `{:refused, {:venue_error, 400, "Invalid symbol: X"}}`); the Fake answers the same. The
    poll's per-symbol refusal message keeps the venue's reason.
  - BREAKING: `get_balances` for an account the credential does not hold is
    `{:refused, {:account_not_found, account}}` (was `{:error, ...}`, retryable by contract);
    the Fake too.
  - BREAKING: a credential with surrounding whitespace or control characters is
    `{:error, {:invalid_credentials, :robinhood}}` (was
    `{:invalid_api_key | :invalid_private_key, :surrounding_whitespace_or_control_characters}`).
  - BREAKING: a plaintext `:base_url` is `{:error, {:insecure_url, :robinhood}}` (was
    `{:insecure_base_url, scheme}`).
  - `Feed` emits one latched `:link_up` on the first good poll after a `:link_down` (crashed
    poller or unanswered coverage read), and one latched `:credentials_rejected` notice on a
    401/403 poll, cleared by the next good poll. Coverage is unchanged.
  - `Fake.wanted/1` mirrors the facade's. `coverage_by_kind/1`'s doc no longer calls it
    "required family-wide" (Core lists it optional).

## [0.3.97] - 2026-10-14

- **Decoders refuse hostile and malformed venue payloads (tick AC)**, each with a test in
  `decoder_robustness_test.exs`:
  - `get_symbols/2` and `list_instruments/2` drop a row whose `symbol` is blank; an empty
    string was published as a catalogue entry. `list_instruments/2` carries `asset_code` and
    `quote_code` only when they are non-blank text, else `nil` (a number or object was carried
    into `Core.Instrument` as sent).
  - `quantization/3`: a zero or negative `quote_increment`, `asset_increment` or
    `max_order_size`, and a negative `min_order_amount`, is `nil` (unreadable) rather than the
    number sent; both increments unusable is `{:missing_required_field, :increments}`. A
    `status` that is not text is `nil`.
  - Error bodies: an `errors[0].detail` that is not text is no longer carried into
    `{:venue_error, status, detail}` (it was, however large); the answer is
    `{:venue_error, status}`.
  - `get_accounts/2` refuses a row that is not an object or names no `account_number`
    (`{:error, :unexpected_response_shape}`); they were returned inside `{:ok, accounts}`.
  - `get_orders/2`: a `:cursor` that is not a non-blank string is
    `{:error, {:invalid_field, :cursor}}`; a map or tuple raised in `to_string/1` in the
    caller's process. The `Fake` already refused every cursor with the same answer.
  - A `next` cursor whose query holds whitespace, a control character or more than 2 KB is
    refused (`:unexpected_response_shape`) instead of being put on a signed request line.
  - `get_estimated_price/5`: a body with no `results` list (`{}`, an error-shaped 200,
    `"results": "x"`) is `:unexpected_response_shape` rather than an estimate; a numeric field
    that is present and not a number (`"abc"`, `"NaN"`, `true`, a list) is
    `{:invalid_decimal, key, value}`.

## [0.3.96] - 2026-10-14

- **Docs:** `{:error, :feed_timeout}` is documented as "no answer", not "not applied": the request
  is still applied when the feed reaches it, and the streaming calls are idempotent.

## [0.3.95] - 2026-10-13

- **The `Fake`'s order `:state` filter accepted `"failed"` but not `:failed`**, which the real
  filter accepts; both now read as rejected.
- **`Feed` no longer forwards a malformed `{:dp_exchange, :robinhood, payload}` message** to its
  subscribers; nothing in the package sends one, and a stray one is ignored.
- **Tests:** every line the suite never executed was read and either tested, proven dead and
  removed, or kept as a commented defensive clause.

## [0.3.94] - 2026-10-12

- **Security: signed requests are https only.** A `:base_url` that is not https with a host
  (loopback may use http for a local stub) answers `{:error, {:insecure_base_url, scheme}}`, or
  `{:invalid_base_url, :not_a_string}`, before anything is signed; it sent the API key,
  signature and order body in the clear, and a refused `place_order/3` is a plain error, never
  `order_unconfirmed`. A trailing `/` on `:base_url` is trimmed so the sent path matches the
  signed one.
- **Security: `Supervisor.child_spec/1` wraps `:credentials`**, so a consumer supervising it
  directly no longer has the raw key in OTP's `Start Call:` crash-report line.
- **`{:unknown_enum, _, value}` and `{:foreign_next_url, host}` carry a bounded copy** of the
  venue's text.

## [0.3.93] - 2026-10-12

- **Docs (`usage-rules.md` checked line by line against the code):** documents the poller
  crash-loop bound (`{:poller_crash_loop, reason}` after more than 5 crashes in 60s), the
  `:link_down` notice for an unanswered coverage read, every notice `subscribe_notices/1` receives,
  and that a fetch task killed from outside no longer kills the poll; README pin updated.

## [0.3.92] - 2026-10-12

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.91] - 2026-10-12

- Docs: every public facade function is documented in HexDocs (162 added); docs build is
  warning-free.

## [0.3.90] - 2026-10-12

- **Test suite (tick V, every test file read line by line):** feed tests run under
  `start_supervised!` so no polling feed outlives its test; the linked-poller and
  credentials-nil tests no longer rest on timing windows; duplicate order tests removed; a test of
  Decimal's own NaN behaviour and an exports check removed; `rate_limit_blocking` covers `false`
  and `nil`; holdings pagination asserts its cursor; the v1-path guard scans all of `lib/`.

## [0.3.89] - 2026-10-12

### Fixed -- tick U (test-suite quality)

- Tests only, no behaviour change. The tick T exponent-bound test used values that
  `Decimal.parse/1` itself refuses (past 6144), so it never reached this package's own
  +-1000 bound; it now also sends `1E+2000`, `1E-2000` and `1E+1001`, which `Decimal`
  parses. The two link-telemetry tests now require the emitting poller to descend from the
  test's own feed (the provider atom alone is shared by every concurrent test). The
  declared-`:unsupported` sweeps assert they sweep something, and the auth timestamp unit
  check no longer fails on a one-second scheduling stall.

## [0.3.88] - 2026-10-12

### Fixed -- tick T (regression review of tick S, docs vs code, hot path)

- **A number with an absurd exponent from the venue is unreadable, not a price.** `Rest`'s
  decimal reader let `"1E+999999999"` through (finite to `Decimal`), and the first
  `Decimal.compare/2` against it allocates a billion-digit integer. An exponent beyond +-1000
  is now treated like `NaN`: `{:invalid_decimal, :bid | :ask, value}` on a book, `nil`
  elsewhere. The same bound the other venues' readers have.
- **`get_top_of_book_bulk/3` returns only symbols it was asked for, each once.** A `results`
  row naming another symbol was returned (and `Feed` filtered it), and a symbol answered twice
  came back as two books that may disagree. Extra rows are dropped and a repeat returns its
  first readable row.
- Hot path: `Feed` tests a delivered book's symbol against a `MapSet` (`state.symbol_set`,
  kept in step with `state.symbols`) instead of scanning the list once per book, which was
  O(n^2) over a 1,000-symbol universe each cycle; `remove_symbols/2` no longer scans the
  list once per removed symbol.
- Docs: `Feed` and `Rest` named `fetch_all/5` (it is `/6`) and `Rest.first_result/1` (it is
  the `result_for/2` comment); a run-on line in `Feed`'s moduledoc is wrapped; `usage-rules.md`
  states the bounded `value`, the exponent bound and the bulk read's filtering; the README
  pins `~> 0.3.87`.

## [0.3.87] - 2026-10-12

### Fixed

- **A refused top-of-book side quoted the venue's raw value unbounded in the error.** It is
  returned as sent when short and cut otherwise, so a broken reply cannot ride the error tuple.

## [0.3.86] - 2026-10-12

### Fixed -- regression review of the trading conventions (family tick R)

- **BREAKING: every 4xx except 429 answering a placement's ONLY attempt is
  `{:refused, {:venue_error, status, ...}}` (DV6).** 405, 406 and 415 used to be plain
  errors, and 422, 409 and every other undocumented 4xx used to be `:order_unconfirmed`. The
  venue received the request and said no. The venue's 429 on the only attempt stays a plain
  `{:error, _}`. A 429 or a 4xx answering a RETRY stays `:order_unconfirmed` (a 4xx's reason
  is `{:refused_after_retry, refusal}`), because the earlier attempt may have been accepted.
  `cancel_order/3` follows the same rule.
- **BREAKING: an absent order `symbol` is `{:invalid_symbol, nil}` (DV2)**, as
  `symbol: nil` always was; it was `{:missing_field, :symbol}`. The Fake follows.
- **BREAKING: `get_orders/2` walking past its page bound answers
  `{:error, :history_truncated}` (DV7)**, the family's one spelling; it was
  `{:error, :too_many_order_pages}`.
- **BREAKING: `get_top_of_book/3` refuses a present but unreadable bid or ask (MD6).** A
  non-number, an empty string, NaN, Infinity or a negative is
  `{:error, {:invalid_decimal, :bid | :ask, value}}`; it used to become `nil`, which
  `TopOfBook` reads as "no resting order". A `0` is now that statement (`nil`); an absent or
  `null` side is `nil`; both sides absent is still `{:missing_required_field, :bid_ask}`;
  both `0` is an empty book. In `get_top_of_book_bulk/3` and the `Feed` poll a refused row is
  dropped (that symbol is uncovered this cycle) and the rest of the batch is unaffected.
- **DV9 verified, with a test:** `subscribe([])` registers the subscriber, changes nothing
  in the polled set and sends no request (`Core.PollingFeed` never fetches for an empty set).
- **Only a signature that was actually produced counts as a send attempt** in
  `place_order/3`'s unconfirmed-versus-plain decision.
- Docs: `cancel_order/3` named `{:missing_field, :id}` for a blank id (it is
  `{:invalid_order_id, id}`); `usage-rules.md` said a non-string `client_order_id` counts as
  absent (it is `{:invalid_client_order_id, value}`).

## [0.3.85] - 2026-10-12

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.84] - 2026-10-12

### Changed (BREAKING) -- trading conventions (family tick P)

- **BREAKING: an unconfirmed placement is `{:error, {:order_unconfirmed, client_order_id,
  reason}}`.** A 5xx or transport failure after the retries, a 2xx that is not JSON
  (was `{:error, {:undecodable_response, :robinhood}}`), is not an object (was
  `{:error, :unexpected_response_shape}`) or has no `id` (was `{:error,
  {:missing_required_field, :id}}`), and a refusal on a retried attempt (was
  `{:refused, _}`; the first attempt may have been accepted) now carry the `client_order_id`
  that was sent, the generated one included, so a caller can reconcile instead of retrying
  into a duplicate. Errors decided before a send (validation, credentials, our own rate
  limiter refusing the first send) stay plain.
- **A confirmed placement is never an error.** A 2xx with an `id` whose `side`, `type`,
  `state` or `time_in_force` holds a value outside the venue's enums was
  `{:error, {:unknown_enum, field, value}}` for an order that existed; it is now
  `{:ok, %Order{}}` with that field `nil`. `get_order/3` still refuses it.
- **BREAKING: `order_type` and `time_in_force` are required; nothing is silently dropped.**
  `time_in_force` absent on `limit`/`stop`/`stop_limit` was sent as none (the venue's
  default applied): now `{:error, {:missing_field, :time_in_force}}`. A `time_in_force` on a
  market order (any value, including undeclared `:ioc`/`:fok`/`:garbage`) was dropped: now
  `{:error, {:unexpected_field, :time_in_force}}`. A `price` or `stop_price` on a type that
  does not use it was dropped: now `{:error, {:unexpected_field, key}}`. A tif outside
  `:gtc`/`:day`/`:gfw`/`:gfm` was `{:unsupported_time_in_force, tif}`: now
  `{:unsupported_order_combination, type, tif}`.
- **BREAKING: unknown request keys are refused** (`post_only`, `reduce_only`, ...):
  `{:error, {:unsupported_order_field, key}}`; they were ignored.
- **BREAKING: validation tags unified.** Request not a map `{:invalid_request, :not_a_map}`
  -> `{:invalid_order_request, request}`; `{:unsupported_side, v}` -> `{:invalid_side, v}`
  (strings are accepted in any case); `{:invalid_field, :quantity}` -> `{:invalid_quantity,
  v}`; price/stop price `{:invalid_field, key}` -> `{:invalid_price, v}` /
  `{:invalid_stop_price, v}`; symbol `{:invalid_field, :symbol}` -> `{:invalid_symbol, v}`;
  `{:invalid_field, :client_order_id}` -> `{:invalid_client_order_id, v}`. **A float
  quantity/price is refused** (it was converted; the digits it lost were not the caller's).
  Check order: request, unknown keys, symbol, side, type, duration, quantity, prices,
  client_order_id, account, credentials (the account used to come first).
- **BREAKING: order ids.** `get_order/3` / `cancel_order/3` with a nil, non-string or blank
  id: `{:missing_field, :id}` -> `{:invalid_order_id, id}`, and `get_order/3` now checks the
  id before the account option (the cancel never took one).
- **BREAKING: a 404 on an order call is `{:refused, :not_found}`** (was
  `{:refused, {:venue_error, 404, detail}}`); the Fake answers the same for an unknown id.
- **BREAKING: `{:error, {:account_number_required, :robinhood}}` is now
  `{:error, {:missing_option, :account_number}}`** on every account-scoped call.
- **`cancel_order/3` is sent once.** It went through the client's default three attempts;
  `:retry_attempts` is now forced to 1 for it.
- `Rest.validate_order_request/1` is replaced by `Rest.normalize_order_request/1`, which
  returns the validated, normalised order (the Fake builds its order from it).
- `place_order`, `cancel_order`, `get_order` take `opts \\ []`, `get_orders/1` and
  `get_order_book/1` exist (the latter answers `{:error, :not_supported}`), on the facade and
  the Fake.
- `:retry_delay` is now forwarded to the HTTP client (it was dropped by the option filter).

## [0.3.83] - 2026-10-11

### Fixed

- **A universe too slow for the poll budget starved its tail chunks every cycle, silently.**
  Chunks after the first share `bisect_budget_ms`; once it was spent they were skipped as an
  `{:error, :bisect_budget_exhausted}` that was dropped whenever another chunk delivered, and
  the same chunks (always the last) were skipped next cycle too. Now (1) the chunk requested
  first rotates each cycle (`Feed` keeps a cycle counter; a multi-chunk universe is sorted
  so it chunks the same way each cycle), so across cycles every symbol is requested; (2) a
  symbol left unrequested is not in `coverage/1` (coverage is windowed on fresh books); and
  (3) the exhaustion is reported: one `%Core.Notice{kind: :degraded, severity: :warning,
  details: %{skipped: n, bisect_budget_ms: ms}}` on the first cycle that skips, and one
  `severity: :info` when a cycle again requests everything, latched like the feed's other
  notices, not one per cycle. The request order for more than 100 symbols is now
  sorted-chunk order.
- **A 401/403 met inside a bisection no longer lets the other half be sent.** Only the
  top-level chunks stopped on a rejected key; the right half of a split was still requested
  after the left half was rejected. Both now stop.
- **`Fake.subscribe/2` sent a book twice to a process registered both as a pid and by name**,
  which `Core.Fanout` (the real feed's path) does not. Recipients are de-duplicated.
- **A whitespace-only order `symbol` was accepted** by `Rest.place_order/3` (and so by
  `Fake.place_order/3`) and went out as a blank `symbol`. It is
  `{:error, {:invalid_field, :symbol}}` before anything is signed.

## [0.3.82] - 2026-10-11

### Fixed

- **`subscribe/2` ignored `to:`.** Data reached only the `:subscriber` fixed at boot, against
  `Core.Venue.subscribe/2`'s "events arrive as messages to the subscribing process, or to a
  pid given in `opts`". `Feed` now keeps a set of data subscribers: `subscribe/2` registers
  `opts[:to]` (default the caller) beside the boot `:subscriber`, which stays one of them.
  Delivery goes through `Core.Fanout` with `:max_queue_len`; pids are monitored and pruned on
  `:DOWN`, registered names are kept. `unsubscribe/2` still only narrows the polled set.
  `subscribe([])` registers the subscriber and polls nothing. `Fake` does the same
  (`subscribe/2` delivers to `to:`; a name nobody holds is skipped).
- **`Fake.update_symbols/2` reported coverage for symbols it never pushed.** `coverage/1`
  now lists only symbols a book was delivered for; `update_symbols/2` delivers a newly added
  symbol to the registered subscribers, and with none registered delivers and covers nothing.
- **`coverage/1`, `coverage_by_kind/1` and `wanted/1` raised for a feed given as a pid on
  another node** (`Process.alive?/1`). Such a feed is now treated as not running.
- **`coverage_by_kind/1` with no feed running answered `%{top_of_book: %{}}`**; it now
  answers `%{}`, as every other venue does. A running feed still answers
  `%{top_of_book: coverage}`.
- **`private_key: nil` was `{:invalid_private_key, :not_a_string}`** while an absent key was
  `{:missing_credentials, :robinhood}`. `nil` and a blank key are now missing, in `Auth` and
  so in `Fake`. A non-string, non-nil key is still `:not_a_string`.
- **An improper symbol list** (`["A" | "B"]`) raised in `Feed` and `Rest`; it is now refused
  like any other malformed list.

### Changed

- **BREAKING: a bad subscriber is `{:error, {:invalid_subscriber, to}}`** (was
  `{:invalid_field, :to}`) from `subscribe/2` and `subscribe_notices/1`, `Feed`, and `Fake`.
  `true` and `false` are refused (they were accepted as registered names and never
  delivered to), and so is a boot `subscriber: true | false`. It is checked before the feed
  is looked at.
- **BREAKING: a bad symbol list is `{:error, {:invalid_symbols, value}}`** (was
  `{:invalid_field, :symbols}`) from `subscribe/2`, `unsubscribe/2`, `update_symbols/2`, the
  `Feed` calls and `Rest.get_top_of_book_bulk/3`. Arguments are checked (symbols, then
  subscriber) before `{:error, :feed_not_started}`, so bad input answers the same with or
  without a feed. `Feed.add_symbols/2` gained an optional third argument, the subscriber.
- **BREAKING: a bad single symbol is `{:error, {:invalid_symbol, value}}`** (was
  `{:invalid_field, :symbol}`) from `get_top_of_book`, `quantization` and the estimate call,
  `Rest` and `Fake`, and a symbol that is only whitespace is now refused too (it built
  `symbol=%20%20`). `place_order`'s `{:invalid_field, :symbol}` is unchanged: that names a
  request field.
- Convention 12 (`DpExchange.Robinhood.Supervisor.start_link/1` and `Feed.start_link/1` wrap raw credentials) was
  done in 0.3.81 and re-confirmed this round.

## [0.3.81] - 2026-10-11

### Fixed

- **A large symbol universe went out as one unbounded signed URL.** `best_bid_ask` takes a
  repeated `symbol` parameter and the whole query string is part of the signed path; with
  1,000 symbols that is a request line of about 20 KB, which a proxy or CDN may refuse (414,
  431, 400) and which bisection would then blame on a symbol. The vendor states no maximum
  and none has been measured, so the cap is this package's own, conservative one:
  `Rest.max_bulk_symbols/0` = 100 (about 2 KB). `Feed` splits a larger set into requests of
  at most that many and merges the books exactly as one request would have; a refused chunk
  is bisected within itself as before, only the first request of a cycle runs on the caller's
  own timeout, and a 401/403 ends the cycle's requests. `Rest.get_top_of_book_bulk/3` called
  directly with more than the cap refuses `{:error, {:too_many_symbols, 100}}` rather than
  sending it. At the ~86-pair catalogue the behaviour is unchanged (one request).
- **A raw `:credentials` map could reach a supervisor's or feed's start argument.**
  `DpExchange.Robinhood.Supervisor.start_link/1` and `Feed.start_link/1` now wrap it (idempotently) as
  `child_spec/1` already did, so a consumer calling `start_link/1` directly no longer leaves
  the secrets in an OTP supervisor's state, which its crash report prints.

## [0.3.80] - 2026-10-11

### Changed

- Docs and tests follow Core 0.3.75, whose `PollingFeed` emits `[:dp_exchange, :link, :up]`
  on its first delivery: `usage-rules.md` states that the poll has a link (`:up` on first
  delivery and on recovery, `:down` on entering an outage), and a feed test asserts the
  `:up` event for `provider: :robinhood`. No behaviour of this package changed.
- Tests: two probe waits in `forwarded_nil_test.exs` use 5_000 ms.

## [0.3.79] - 2026-10-11

### Fixed

- **`Fake.get_symbols/1` listed symbols unsorted.** `Rest.get_symbols/2` returns them sorted;
  the fake answered `BTC-USD, ETH-USD, DOGE-USD`, so a consumer's test could pass against the
  fake on an order the real package never gives. It is sorted now.
- **The facade's `coverage/1`, `coverage_by_kind/1` and `wanted/1` raised
  `FunctionClauseError` for a `{:global, _}` or `{:via, _, _}` `:feed` name.** They answer
  the empty value when such a feed is not running, as they do for an atom name.

## [0.3.78] - 2026-10-11

### Fixed

- **A `:bisect_budget_ms` that was not a positive integer broke every cycle.** A string, a
  float, `0` or a negative number made the deadline arithmetic raise inside the fetch, so the
  feed delivered nothing, every cycle, with only a fetch failure to show for it. The feed now
  refuses to start: `{:error, {:invalid_option, :bisect_budget_ms}}`.
- **A rejected key still cost a second request.** When the cycle's main request came back 401
  or 403 and symbols were remembered as refused, those were asked for as well, to be told the
  same. They are not asked for after an authentication failure.
- **`Fake.subscribe_notices/1` accepted a `:to` the real feed refuses.** A string, a `{:via,
  ...}` tuple or a number answered `:ok`; it is now `{:error, {:invalid_field, :to}}`, with
  `nil` meaning the caller, as in `Feed`.
- Docs: `Feed.start_link/1` and `Feed.child_spec/1` have `@doc`; the README pin is
  `~> 0.3.77`; `usage-rules.md` states the poll's cadence, its refusal handling and its
  options.

### Changed

- Tests: the "dropping the refused symbol" test passed whether or not the symbol was dropped
  (the remembered-refusal path sends the same bulk request); it now also requires that the
  symbol is no longer asked for on its own. The `credentials: nil` feed test asserts that no
  request is sent and no book delivered. Waits on spawned processes use 5_000 ms, and the
  facade's notice-registration test no longer races the first failed cycle.

## [0.3.77] - 2026-10-11

### Fixed

- **A non-UUID `client_order_id` was sent.** The spec types it `format: uuid` and the venue
  answers "Must be a valid UUID." It is now refused before signing as `{:error,
  {:invalid_field, :client_order_id}}` (canonical 8-4-4-4-12 hex, either case; `nil` and `""`
  still mean none supplied, any other non-string is refused). One function,
  `Rest.supplied_client_order_id/2`, serves `Rest` and the Fake; the Fake also treats UUIDs
  differing only in case as one key. A test that used `"mine-123"` now uses a UUID.
- **Credentials with surrounding whitespace or control characters were signed with.** A
  trailing newline from a `.env` file went into `x-api-key` and the signed payload, or made
  the private key fail as `:not_base64`. `Auth.headers/5` and `validate_credentials/1` now
  answer `{:error, {:invalid_api_key | :invalid_private_key,
  :surrounding_whitespace_or_control_characters}}`, naming the field and never the value.
- **A `next` cursor on another endpoint was followed.** The cursor walk (trading pairs,
  holdings, orders, accounts) checked host and an `/api/` prefix only, so a `next` naming a
  different endpoint was requested and its rows decoded as the wrong kind. It is now
  `{:error, {:unexpected_next_path, path}}`; only the query (the cursor) may differ.
  Tests that used v1 trading-pairs cursors against the v2 walk now use v2 ones.
- **`get_balances/2` sent a blank or non-string `:asset_codes` entry.** A `nil` became
  `asset_code=` on a signed request and a map raised in the query encoder. Now
  `{:error, {:invalid_field, :asset_codes}}` before signing (`Rest.asset_codes/1`, shared
  with the Fake).
- **`HTTP <status>` error messages carried the whole response body.** A CDN error page
  went uncapped into the `{:exchange_error, ...}` tuple (Core capped its own long ago). The
  excerpt is limited to Core's 2_048 bytes, and a refusal `detail` to 1_024 bytes; shorter
  text is unchanged.
- **`Fake.place_order/3` ignored `client_order_id`.** The key is the venue's idempotency
  key, but the Fake placed a second order for a repeated one. It now returns the original,
  as it stands.

### Changed

- **Signing no longer derives the public key.** `Auth.headers/5` signs with the seed
  directly instead of calling `:crypto.generate_key/3` first (a curve multiplication per
  request and per retry attempt). Ed25519 is deterministic: signatures are byte-identical.

## [0.3.76] - 2026-10-11

### Fixed

- **A limiter wait inside bisection could carry a cycle past its deadline.** Every request
  after the cycle's first is now sent with Core's `:timeout` capped to the budget left
  (`Core.HttpClient` bounds the limiter wait by it), so a wait that would pass the deadline
  fails at once as a rate-limit timeout, the cycle ends with the findings so far and is
  retried next tick, and once the budget is spent no further request is sent
  (`:bisect_budget_exhausted`). The budget is the new `:bisect_budget_ms` option (default
  20_000).
- **`get_orders/2` sent a date string that is not ISO 8601.** `"yesterday"` went to the venue
  to be 400ed; it is now `{:error, {:invalid_field, key}}` before signing.
  `Rest.filter_instant/1` is public for the Fake.
- **`Fake.get_orders/2` ignored the date filters and `:cursor`.** It applies the four date
  filters (on `created_at`, and on `updated_at`, which a cancel now moves; bounds inclusive,
  unmeasured), refuses a `:cursor` with `{:error, {:invalid_field, :cursor}}` since it issues
  none, and `:limit` changes nothing because it holds a single page.

- **`Feed`'s own calls could crash the feed.** `Feed.update_symbols/2`, `add_symbols/2` and
  `remove_symbols/2` took whatever they were given: a non-list raised inside the feed
  process, which restarted from its boot-time opts and lost every later subscription. The
  facade checked, but `Feed` is public. They now check and upper-case like the facade and
  boot do, answering `{:error, {:invalid_field, :symbols}}` and leaving the set as it was
  (`remove_symbols(feed, ["btc-usd"])` now removes `"BTC-USD"`).
- **`subscribe_notices/2` stored a `:to` that is neither a pid nor a registered name.**
  `Core.Fanout.resolve/1` has no clause for it, so the feed crashed on its next notice. Now
  `{:error, {:invalid_field, :to}}`. A `subscriber:` of that kind stops the feed at start
  (`{:invalid_option, :subscriber}`) for the same reason.
- **The poller outlived a feed stopped with `:normal`.** The link carries only an abnormal
  exit, so `GenServer.stop(feed)` left the poll running against the venue for a feed nobody
  could reach. `Feed.terminate/2` now shuts the poller down.
- **`DpExchange.Robinhood.Fake` differed from the venue in three places.** `get_orders/2`
  ignored the `:type` filter and did not match `state: :canceled`; `subscribe/2` dropped a
  symbol the venue does not list without a word, where the real feed delivers
  `{:refused, symbol, {:venue_error, 400, "Invalid symbol: ..."}}`. It does that now.
  (It still does not apply the four date filters, `:limit` or `:cursor`; stated in
  `usage-rules.md`.)
- Docs: `usage-rules.md` and the facade moduledoc said a call "keeps nothing" of the
  credentials, which the supervised poll does not do; the `get_orders/2` filter refusals are
  documented; the README pin is `~> 0.3.75`.

### Changed

- Test waits on spawned processes and timers use a 5_000 ms margin throughout.

## [0.3.75] - 2026-10-11

### Fixed

- **Calls with unusable arguments raised in the caller's process or went out with an empty
  parameter.** `Rest.get_top_of_book/3` and `quantization/3` raised `FunctionClauseError`
  on a symbol that was not a string and signed `symbol=` for `""`; `get_order/3` and
  `cancel_order/3` raised on an id that was not a string; `get_top_of_book_bulk/3` raised on
  any non-string symbol in its list. They now refuse locally, before anything is signed:
  `{:error, {:invalid_field, :symbol}}`, `{:error, {:missing_field, :id}}` and
  `{:error, {:invalid_field, :symbol}}` / `{:invalid_field, :symbols}` respectively.
- **A blank `:account_number` (`""`, `"  "`) was signed and sent as `account_number=`.** It is
  now refused as `{:error, {:account_number_required, :robinhood}}`, like an absent one.
- **A repeated symbol was asked for twice.** The bulk `best_bid_ask` read sends each symbol
  once, and `subscribe/2`, `unsubscribe/2` and `update_symbols/2` de-duplicate after
  upper-casing (`["btc-usd", "BTC-USD"]` was two entries in the polled set).
- **`get_orders/2` sent filters the venue's enums do not have.** `side` (`buy`, `sell`),
  `type` (`market`, `limit`, `stop_loss`, `stop_limit`; `:stop` is sent as `stop_loss`) and
  `state` (`open`, `canceled`, `filled`, `failed`, `pending`; `:cancelled` and `:rejected`
  are mapped) are checked against the committed spec. Anything else, including
  `partially_filled` (not in v2's filter enum), is refused as `{:error, {:invalid_field,
  key}}` before signing; so is a `symbol` that is not a non-empty string. The four date
  filters take a `%DateTime{}` (ISO 8601) or a string; a `NaiveDateTime`, `Date` or number
  was sent in Elixir's own format and is now refused the same way.
  `Rest.validate_order_filters/1` is public for the Fake.
- `DpExchange.Robinhood.Fake` mirrors all of the above (symbol, order id, blank account,
  order filters).

## [0.3.74] - 2026-10-11

### Fixed

- **An order carrying a value outside the vendor's enums was decoded with `nil` in that
  field.** `OrderResponse.side` (`buy`, `sell`), `type` (`market`, `limit`, `stop_loss`,
  `stop_limit`), `state` (`open`, `partially_filled`, `filled`, `canceled`, `failed`, plus
  the filter word `pending`) and the config's `time_in_force` (`gtc`, `gfd`, `gfw`, `gfm`)
  are now checked in `Rest.get_order/3`, `place_order/3`, `cancel_order/3` and
  `get_orders/2`; a present, unknown value refuses with
  `{:error, {:unknown_enum, field, value}}` (a whole `get_orders/2` page refuses on one such
  row). An absent field is still `nil`.

- **An order or estimate amount with a huge exponent was expanded to full
  notation, building a string of that many digits in the caller's process.** (Decimal 3.2's
  parser already refuses a string exponent past 6144; this guards the 41..6144 range and
  `%Decimal{}` values passed in directly.) Amounts whose
  exponent exceeds 40 places either way are now refused locally as
  `{:error, {:invalid_field, key}}`, before anything is signed.

### Added

- Tests that the fake's order ids round-trip through its own `get_order/3` and
  `cancel_order/3`, and that `place_orders/3`, `replace_order/4` and `close_position/3`
  (declared `:unsupported`) answer `{:error, :not_supported}` in the fake, so core's
  conformance assertion 31 has nothing to mint.

## [0.3.73] - 2026-10-11

### Fixed

- **The fake read back and cancelled a canned order, not the one that was placed.**
  `get_order/3` answered a BTC-USD partially-filled buy for ANY id, `get_orders/2` always
  answered `[]`, and `cancel_order/3` answered a `nil`-filled order. The fake now remembers
  what `place_order/3` placed (per process): `get_order/3` and `get_orders/2` (narrowed by
  `:symbol`, `:side`, `:state`) return those orders with their own symbol, side, size and
  price, and `cancel_order/3` returns the full order as cancelled, so later reads say so. An
  id the fake never issued is the venue's 404 (`{:refused, {:venue_error, 404}}`) on a read
  and on a cancel, as `Rest` delivers it; tests that read or cancelled the invented id `id`
  now place first.

- **The fake issued the literal order id `rh-order-1` for every placement.** The venue's
  `OrderResponse.id` is `format: uuid` and unique per order
  (`docs/reference/robinhood/openapi/crypto-trading.openapi.json`), so a consumer validating
  the id failed against the fake, and two orders placed in one test shared an id, so a
  place, place, cancel-the-first test could not tell them apart. `place_order/3` now issues a
  UUID, a new one per order in the calling process; `get_order/3` and `cancel_order/3` take
  any non-blank id, as `Rest` does, so the issued id round-trips.

## [0.3.72] - 2026-10-11

### Fixed

- **The declared rate ceilings were six times the vendor's, under a note saying the vendor
  publishes none.** `capabilities/0` carried `limit: 10, per_ms: 1_000` (600 a minute) and
  `measured_against` said the documentation "publishes no rate-limit numbers". The vendor's
  OpenAPI document does, in its "Rate Limiting" section: 100 requests a minute per user
  account, 300 in bursts, as a token bucket. The limiter `Supervisor` builds from that
  ceiling therefore let through traffic the venue answers with 429. Both ceilings are now
  `limit: 100, per_ms: 60_000, burst: 300, scope: :account`, labelled as documented and not
  probed (the vendor says the values fluctuate and differ per endpoint). A test reads the
  figures out of the committed document so the declaration cannot drift from it unnoticed.
- **A malformed symbol list crashed the feed.** `subscribe/2`, `unsubscribe/2` and
  `update_symbols/2` passed a non-list through to `Feed`, where `state.symbols ++ symbols`
  raised and killed it; it came back from the supervisor's boot-time opts with every later
  subscription and notice registration lost. A non-binary or blank element was polled as a
  symbol, and a bulk request carrying one is refused whole. All three now answer
  `{:error, {:invalid_field, :symbols}}` and leave the feed untouched, and `Fake` answers the
  same.
- **A feed started with lower-case `symbols:` polled forever and delivered nothing.** The
  facade upper-cased later calls but the boot list went in verbatim, the venue answers under
  `BTC-USD`, and `Feed` drops a book whose symbol it does not want. The boot list is
  upper-cased and de-duplicated, and a list that is not non-blank strings stops the feed with
  `{:invalid_option, :symbols}`.

## [0.3.71] - 2026-10-11

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.70] - 2026-10-11

### Fixed

- `Fake.get_balances/2` refuses an account it does not hold with
  `{:error, {:account_not_found, account}}`, as `Rest.get_balances/2` refuses an account
  `get_accounts/2` does not list. It answered a portfolio for any account number.
- The signer is pinned to the vendor's published signature vector. Measured: the published
  `x-signature` is reproduced only over the Python repr of the example body (what the
  vendor's snippet actually signs), not the compact JSON its table shows.

Found by reading the signing, order, holdings, account, estimated-price and pagination paths
against the committed vendor OpenAPI document (2026-10-10).

- **An order id could rewrite the signed path.** `get_order/3` and `cancel_order/3` used
  `URI.encode/1`, which leaves `/`, `?`, `#` and `&` alone, so an id like `"x/cancel/?y"`
  signed and sent a different endpoint. The id is now one percent-encoded segment, and a blank
  id is refused as `{:error, {:missing_field, :id}}` instead of sent as `/orders//cancel/`.
  `get_top_of_book/3` and `quantization/3` built their `symbol` query the same way and now go
  through `URI.encode_query/1`, so a symbol cannot smuggle a second parameter into a signed
  path.
- **A signed POST went out with no `content-type`.** The vendor's own client sends order
  bodies as `application/json`; this package sent none. And cancel sent a `{}` body signed as
  `{}` where the vendor's client sends no body at all (signed as the empty string). An order
  now carries `content-type: application/json`; cancel sends no body and no content type.
- **Pagination followed whatever the venue's `next` said.** A `next` on another host was
  followed with its path re-homed onto the base URL; one with no path raised on `nil <> "?"`;
  and a `next` that was present but not a string was read as "no more pages", returning a
  truncated list as complete. A foreign host is now `{:error, {:foreign_next_url, host}}`, a
  path outside `/api/` is `{:error, {:unexpected_next_path, path}}`, and an unreadable `next`
  is `{:error, :unexpected_response_shape}`. The host must be the base URL's or
  `trading.robinhood.com`.
- **`get_accounts/2` returned the first page as if it were all of them.** It now walks
  `next` with the same bounded, loop-guarded walk as every other cursor
  (`{:error, :too_many_account_pages}` on the bound). `get_balances/2` finds its account by
  number in that list, so an account on page two used to read as
  `{:error, {:account_not_found, _}}`. A bare object is an account only if it names one: `{}`
  or `{"detail": ...}` answered with a 200 used to come back as a phantom account.
- **A quantity or price was sent as whatever `to_string/1` made of it.** `"NaN"`, `"abc"`,
  `"0"`, `"-1"` and `""` went into the signed body of an order. `place_order/3` (and
  `Fake.place_order/3`, which shares the validation) now refuses a quantity, price or stop
  price that is not a positive finite number as `{:error, {:invalid_field, key}}`, a `side`
  outside `buy`/`sell` as `{:error, {:unsupported_side, side}}`, a blank or non-string `symbol`
  as `{:error, {:invalid_field, :symbol}}`, and a request that is not a map as
  `{:error, {:invalid_request, :not_a_map}}` (it raised `BadMapError`).
- **`get_estimated_price/5` sent unvalidated input and returned float money.** `side` must be
  `bid`/`ask`/`both` and `quantity` a positive finite number (or a non-empty list of them),
  refused locally otherwise. The numeric fields of each result row (`quantity`, `bid`, `ask`,
  `fee_ratio`, `est_fee`, `est_total_cost`, `est_total_credit`) now come back as `Decimal`
  rather than float. **Behaviour change** for a caller that read them as floats.
- **`"pending"` orders decoded as an unknown state.** The `state` filter's enum on the orders
  endpoint includes `pending`; it now decodes as Core's `:pending`.
- **The `:type` order filter sent `"stop"`** for the contract's `:stop`, a word the venue's
  enum does not have. It is sent as `"stop_loss"`, as a POST already was.
- **`quantization/3` answered success for a row with no readable increment**, a rounding rule
  that states no rounding. Both increments unreadable is now
  `{:error, {:missing_required_field, :increments}}`; one unreadable is still `nil`.
- **`Auth.headers/5` with a forwarded `timestamp: nil`** produced an empty `x-timestamp` and a
  signature over a payload with no timestamp. `nil` is now an absent option.
- **`Fake.place_order/3` echoed the request** (`quantity: "1"`, `symbol: "btc-usd"`,
  `:stop_loss`) where the real path returns the decoded order: a canonical symbol, `Decimal`
  amounts, `:stop`, and `price` / `stop_price` / `time_in_force` only for the types whose
  config carries them. `Fake.get_order/3` and `Fake.cancel_order/3` now refuse a blank id as
  the real path does.

## [0.3.69] - 2026-10-10

### Fixed

- **`Fake` refused an unlisted symbol with a shape the real package never returns.**
  `get_top_of_book/2` and `quantization/2` answered `{:refused, :not_listed}`; the real
  venue answers a 400 that `Rest` delivers as
  `{:refused, {:venue_error, 400, "Invalid symbol: <SYMBOL>"}}` (measured, DpCryptoManagement
  issue #25). A consumer matching on the fake's shape never matched production. The fake now
  answers the measured shape.
- **`Fake` instruments state `status: :tradable`.** `dp_exchange_core` no longer defaults an
  unstated instrument status to `:tradable`, and every pair the fake lists is one it serves.

- **`capabilities/0` provenance was stale.** `measured_at` read 2026-08-28 although the
  order types, time-in-force values and v2 response shapes it declares were taken from the
  vendor's OpenAPI document fetched 2026-09-29. `measured_at` is now `~D[2026-09-29]` and
  `measured_against` says which claims come from that document, and that none has been
  exercised against the live venue. No capability value changed.
- **Documentation contradicted the code in several places.** `usage-rules.md` said
  `time_in_force` is passed in `opts` (it is the request map's `:time_in_force`), omitted the
  `{:missing_field, key}` / `{:unsupported_order_type, type}` refusals and the
  `{:missing_required_field, :id}` answer for an order object with no `id`, listed only one
  of the three `{:invalid_private_key, _}` reasons, and said `coverage_by_kind/1` answers an
  empty map when the feed is down (it answers `%{top_of_book: %{}}`). `DpExchange.Robinhood`'s
  supervision example omitted `subscriber:`, without which a feed delivers to nobody;
  `quotes/0` was documented as the venue's settlement currencies when it is the normaliser's
  parsing vocabulary; `Fake`'s moduledoc claimed it honours `subscribe_notices/1`'s `:to`
  (it accepts the call and registers nothing); and the README pinned `~> 0.2.0`, which no
  longer resolves to a current release.

## [0.3.68] - 2026-10-10

### Fixed

- **A forwarded `limiter: nil` bypassed this venue's rate limiter on every facade call.**
  `with_limiter/1` used `Keyword.put_new/3`, which keeps a present `nil`; `Core.HttpClient`
  then resolved it to Core's global default limiter, which this package never starts, and the
  call failed closed against a limiter that was running. It now always names the supervisor's
  limiter (the caller's own, when set).
- **A forwarded `rate_limit_blocking: nil` put the supervised poll back on `check/3`.** The
  feed's `put_new(:rate_limit_blocking, true)` kept the `nil`, which `HttpClient` reads as
  `false`, the 87-of-87-to-8-of-87 failure that default exists to prevent. An explicit `false`
  is still honoured. The feed also now forwards `:timeout` and `:log_requests` to its requests,
  as the facade's REST calls already did; a consumer's `timeout:` on the child was ignored by
  the poll.
- **`Fake` accepted what the real path refuses.** It now applies the real rules, through new
  public validators (`Auth.validate_credentials/1`, `Rest.validate_order_request/1`):
  a blank `api_key` or a `private_key` that is not the base64 32-byte seed is refused;
  `place_order/3` refuses a request with a missing field, an unsupported type or an
  unrepresentable time in force (after the account check, before the credential check, as
  `Rest.place_order/3` does) instead of answering an open order; a lower-case symbol is
  served under its canonical name; `quantization/2` refuses an unlisted symbol; and
  `get_balances/2` honours `:asset_codes` for the holding as well as the cash. The fake's
  `subscribe/2` no longer routes through the credential gate with a throwaway key.

## [0.3.67] - 2026-10-10

### Fixed

- **The supervised feed polled without this venue's rate limiter.** `Feed` forwarded
  `:limiter` only when the consumer passed one, but the supervisor starts the limiter under
  `DpExchange.Robinhood.RateLimiter` and hands the feed just the consumer's options. A
  consumer who never named a limiter (the documented `{DpExchange.Robinhood, credentials: ...}`
  child) had every poll metered against `DefaultRateLimiter`'s own default-named process,
  which this package never starts, so each poll failed `:rate_limiter_unavailable` and the
  feed delivered nothing. The feed now defaults `:limiter` to the supervisor's limiter, as
  the facade's REST calls already did.

## [0.3.66] - 2026-10-10

### Fixed

- **A book with no readable price was delivered as an empty book.** `get_top_of_book/3`
  returned `TopOfBook{bid: nil, ask: nil}` when both fields were renamed, empty or `NaN`.
  It now answers `{:error, {:missing_required_field, :bid_ask}}`; `get_top_of_book_bulk/3`
  (and so the feed) drops such a row like a row with no symbol. A one-sided book is still
  returned.

### Changed

- **`dp_exchange_core` 0.3.61.** The poll's `[:dp_exchange, :link, …]` telemetry now names
  `provider: :robinhood`, the same atom as its notices, instead of the label string
  `"robinhood"`. A telemetry handler matching the string must match the atom.

## [0.3.65] - 2026-10-10

### Fixed

- **A book or refusal for a symbol already removed was still delivered.** A poll in flight
  when `update_symbols/2` dropped the symbol answered afterwards, and its book reached the
  subscriber. A late refusal put the removed symbol back into the refused set, where nothing
  would ever take it out. Both are now dropped.

## [0.3.64] - 2026-10-10

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.63] - 2026-10-10

### Fixed

- **A `Feed` started without `:subscriber` delivered to itself, in a loop.** The default was
  `self()` inside `init/1`, which is the Feed, so each polled book went back to its own
  mailbox and was delivered again, forever, and reached nobody. There is now no default: a
  feed without `:subscriber` delivers data to nobody, and notices only to `subscribe_notices`
  registrations. The host already passes one.

## [0.3.62] - 2026-10-10

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.61] - 2026-10-10

### Fixed

- **`place_order/3` ignored the request's own `client_order_id`.** Only `opts[:client_order_id]`
  was read, so a caller who put the key on the request, where the other venues take it, got a
  fresh one every call, and a caller-level retry after a timeout placed a second order. The
  request's key is now read first, then the option, then one is generated.
- **`get_orders(limit: nil)` fetched one page.** A forwarded `nil` took the one-page branch and
  returned a truncated history as complete. It now walks every page, as an absent `:limit` does.

## [0.3.60] - 2026-10-10

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.59] - 2026-10-10

### Fixed

- **A poll whose bulk reply had an empty `results` raised.** `no_events/1` reached
  `elem(nil, 1)` when no outcome was an error or a refusal. It is now an empty, successful poll.
- **A 403 on the bulk request was bisected like a per-symbol refusal.** That cost about 2N
  requests a cycle and marked symbols as refused when only the key's permission was at fault.
  A 403 is now request-wide, like a 401.
- **`get_top_of_book/3` and `quantization/3` took the first row, not the requested symbol's.**
  A reordered or unfiltered `results` published another pair's book or increments under this
  name. They now read the row naming the symbol. A row naming a different symbol is
  `{:error, :symbol_not_in_response}`.
- **`get_orders/2` dropped `:updated_at_start`, `:updated_at_end`, `:side` and `:type`**, which
  its doc said were passed through. It returned unfiltered history as success. All four are
  now sent, and a `Core` status for `:state` is mapped to the venue's spelling
  (`:cancelled` → `"canceled"`, `:rejected` → `"failed"`).
- **A float quantity or price was sent in scientific notation.** `0.00001` went out as
  `"1.0e-5"`. Floats now go through `Decimal` in full notation.
- **`credentials: nil` crashed `Feed.init/1`.** It now wraps to an empty credential, which
  `Auth` refuses with `missing_credentials`. A nil `private_key` returns
  `{:error, {:invalid_private_key, :not_a_string}}` instead of raising.
- **A poller that crashed on every start was restarted forever.** More than five crashes in a
  minute now stop `Feed` with `{:poller_crash_loop, reason}`, for its supervisor to handle.

### Documentation

- `get_order/3`'s path is not in the vendor's OpenAPI `paths`, only its sample client. The
  endpoint inventory and the function doc now say so.

## [0.3.58] - 2026-10-05

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.57] - 2026-10-03

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.56] - 2026-10-02

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.55] - 2026-10-02

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.54] - 2026-10-01

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.53] - 2026-09-29

### Fixed

- **`get_balances/2` includes the account's cash** (dp-exchange-core issue #35). Holdings are
  crypto only, so a funded account's cash never appeared: a host summing cash read zero on an
  account holding dollars. The reply now ends with a cash `Balance` from the account's
  `buying_power` and `buying_power_currency`: `available_balance` is the buying power, and
  `balance` is `nil` because the venue states no total. An account that cannot be found, or
  whose amount or currency cannot be read, refuses the call rather than answering without its
  cash. With `:asset_codes`, the cash row appears only when its currency is named. `Fake`
  matches.

## [0.3.52] - 2026-09-29

### Fixed

- An order's `price` and `stop_price` are read from its config's `limit_price` and
  `stop_price`, and `updated_at` from the order. All three were documented in the vendor's
  `OrderResponse` and never read, so they were always `nil`.

### Added

- Spec-example tests drive every endpoint this package calls with a response built from the
  vendor's committed OpenAPI schema, and check the request against its documented parameters.

## [0.3.51] - 2026-09-29

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.50] - 2026-09-29

### Fixed

Checked against the vendor's v2 OpenAPI, extracted from the Robinhood docs bundle on
2026-09-29.

- An order's `quantity` is its size, not how much of it has filled. It was read from
  `filled_asset_quantity`, which is always present, so every order's `quantity` equalled its
  `filled_quantity`: an open order read as size 0 and a partial fill as its filled part. It
  now comes from the order config's `asset_quantity`.
- `get_balances/2` follows the holdings `next` cursor. Holdings past the first page were
  dropped, which reads as holding none of those assets. The walk is bounded and fails
  closed with `{:error, :too_many_holdings_pages}`.
- `get_orders/2` without `:limit` walks every page, bounded (`:too_many_order_pages`).
  It returned the first page as the whole list, and no caller could ever obtain the cursor
  `opts[:cursor]` asked for. With `:limit` it returns one page, and `:cursor` selects it.
- A trading pair the venue marks `is_api_tradable: false` is excluded from `get_symbols/2`
  and is `:unknown`, not `:tradable`, in `list_instruments/2`. The v2 endpoints refuse such
  a pair, so the feed polled it into a 400 every cycle. A pair without the field is unchanged.
- A `DateTime` passed as `:created_at_start`/`:created_at_end` is sent as ISO 8601. It was
  sent with a space in place of the `T`.

## [0.3.49] - 2026-09-29

### Fixed

- A page whose `"results"` is neither a list nor `null` is now `{:error,
  :unexpected_response_shape}` instead of an empty list. `get_balances/2` answered such a
  page with `{:ok, []}`, "you hold nothing", and `get_accounts/2` and `get_orders/2` with no
  accounts and no orders, from a response that said nothing about any of them. A body that
  is not an object at all is refused the same way. `"results": null` is still an empty page.
- Locked `dp_exchange_core` 0.3.48, whose bulk `PollingFeed` no longer counts a tick with
  no symbols as a failure.

## [0.3.48] - 2026-09-29

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.47] - 2026-09-28

### Fixed

- A retried request is signed again. `Core.HttpClient` retries a timeout or a 5xx, and every
  retry carried the first attempt's `x-timestamp` and signature; one that came after the
  venue's roughly 30-second window was refused as an authentication failure. Headers are now
  a function `Core.HttpClient` calls per attempt. Writes stay safe to retry because each
  carries its `client_order_id`. Requires `dp_exchange_core` 0.3.46.

## [0.3.46] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.45] - 2026-09-28

### Fixed

- **The fake upper-cases subscribed symbols, as the real facade has since the previous
  release.** `Fake.subscribe/2`, `unsubscribe/2` and `update_symbols/2` took symbols exactly
  as given. So a `btc-usd` subscription delivered nothing against the fake while the real
  package delivered `BTC-USD`, and a consumer's tier-1 tests certified silence where the
  venue delivers.

## [0.3.44] - 2026-09-28

### Fixed

- **A lower-case symbol subscribes under its canonical form again.** `subscribe/2`,
  `unsubscribe/2` and `update_symbols/2` now upper-case their symbols. `dp_exchange_core`
  0.3.44 made `PollingFeed` treat a result for a symbol nobody asked for as a failure. The venue returns the
  canonical upper-case symbol, so a `btc-usd` subscription received nothing, where before
  it had received data. Measured 2026-09-28: `update_symbols(["btc-usd"])`, then a
  `BTC-USD` quote, and `coverage/1` was `%{}`. Case is the only difference normalised.

## [0.3.43] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.42] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.41] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.40] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.39] - 2026-09-28

### Changed

- **`decimal` may now resolve to 3.x** (`~> 2.0 or ~> 3.0`), alongside `dp_exchange_core`
  0.3.41, which widened the same way. Decimal 3.0 makes the mitigations for
  CVE-2026-32686 the default, so an input such as `1e1000000000` is rejected rather than
  materialised. This package's full suite, its REST mutation fuzz and its socket frame
  fuzz were run on 3.1.1 first, with numbers of more than 34 digits added to the fuzz
  values, since 3.x refuses to parse those. All pass with no raise and no hang.

## [0.3.38] - 2026-09-27

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.37] - 2026-09-27

### Fixed

- **A streaming facade call answers instead of exiting the caller's process.**
  `subscribe/2`, `unsubscribe/2`, `update_symbols/2`, `subscribe_notices/1`, `coverage/1`
  and `coverage_by_kind/1` called into `Feed` with a bare `GenServer.call/3`, which exits
  the caller when no `Feed` is running (`:noproc`) or when one is too busy to answer in
  its call budget (`:timeout`). Every one of these callbacks is specified to return a
  value. An `alive?/1` check covered a `Feed` never started, but not one that died between the check and the call, or a busy one. They now answer `{:error, :feed_not_started}` (`:ok` for `unsubscribe/2`),
  `{:error, :feed_timeout}`, or `{:error, {:feed_exited, reason}}`, and the coverage calls
  answer an empty map.
- **A second `subscribe/2` no longer drops symbols that have not delivered yet.** It
  rebuilt the polled set from `coverage/1`, which is what has been observed arriving,
  not what was asked for. So subscribing `ETH-USD` right after `BTC-USD`, before BTC's
  first poll landed, replaced BTC instead of adding ETH. `unsubscribe/2` had the same
  flaw and dropped every wanted symbol that was not delivering at that moment. Both
  were also a read then a write from the caller's process, so two concurrent callers
  could overwrite each other. The set is now changed inside `Feed`, against what was
  asked for: see `Feed.add_symbols/2`, `Feed.remove_symbols/2` and `Feed.wanted/1`.
- **`wanted/1` on the facade**: the polled set as it was asked for, alongside
  `coverage/1`'s observed one. It mirrors `dp_exchange_schwab`'s `wanted/1`.

## [0.3.36] - 2026-09-27

### Fixed

- **A response value of the wrong type raised inside the caller's process.** Found by
  mutating every value of real response bodies into wrong shapes:
  - A `symbol` that was not a string raised in `SymbolFormat` from `list_instruments/2`,
    `get_symbols/2`, `get_orders/2` and `get_order/3`. Instrument and symbol rows with one
    are now skipped, as rows with no symbol already were, and an order's is `nil`.
  - A holdings row that was not an object raised in `Access` from `get_balances/2`. It is
    now refused as `{:error, :unexpected_response_shape}`, as a row with no readable
    currency already was.

  0 raising mutations remain across eight read calls. Break-verified: all three new tests
  fail on the previous code.

## [0.3.35] - 2026-09-24

### Documentation

- **The bulk-fetch design note and the endpoint inventory still described the per-symbol
  fallback** that 0.3.34 replaced with bisection, and the inventory still said the feed did
  not use `best_bid_ask`'s repeatable `symbol` parameter. Both now match the code, and the
  inventory records that no per-request symbol maximum is published or measured.

## [0.3.34] - 2026-09-24

### Fixed

- **One refused symbol could stop the whole feed at scale, every cycle.** When the bulk
  `best_bid_ask` request was refused, `Feed` fell back to one request per symbol,
  sequentially, inside `PollingFeed`'s fetch. That fetch is killed at 30s, and this venue's
  limiter allows 10 requests a second, so a large enough universe could not finish. A
  killed fetch publishes nothing, and the same refused batch was sent again next cycle, so
  every symbol delivered nothing for as long as the bad one stayed in scope. It also fell
  back on a 401, spending one refused request per symbol per cycle. Now a refused batch is
  bisected (one bad symbol among 300 is found in about 17 requests), within a 20s budget.
  A refused symbol is remembered until it delivers again or leaves scope, so the next
  bulk request leaves it out and it is asked for on its own. A 401 is not split.
  Break-verified: three of the four new tests fail on the previous code.

## [0.3.33] - 2026-09-24

### Fixed

- **An empty object became a phantom order.** `get_orders/2` read its rows through
  `account_rows/1`, whose bare-object clause is right for the accounts endpoint and wrong
  here: `{}` came back as `{:ok, [%Order{id: nil, symbol: nil, side: nil, …}]}`, and
  `get_order/3` accepted any map as an order. Orders now read their rows only from the page's
  `"results"`, and an order with no id is refused as `{:missing_required_field, :id}` — the
  whole page, by this module's own rule that a list with an order silently missing reads as
  complete.

  Two test fixtures changed with it. The cancel tests answered `{"cancel_requested": true}`,
  with no id — but `cancel_order/3`'s own @doc records, checked against the vendor's OpenAPI
  document, that the v2 cancel returns a full `V2CryptoOrder`, which carries one. Those
  fixtures passed only because an id-less order was accepted; they now use the documented
  shape.

  Found by feeding every active facade callback a set of plausible-but-wrong bodies — `[]`,
  `null`, `{}`, an object whose list fields are all `null`, and `{"data": {}}` — and
  flagging any call that raised, or that answered with a wrapper as a row or a record with
  no identity. `Core.Venue`'s error discipline is that a facade answers and never raises in
  the caller's process. `response_shape_test.exs` pins each body that used to fail, driven
  through the facade, red against the previous code.

## [0.3.32] - 2026-09-24

### Fixed

- **A page came back as an account.** `account_rows/1` ended in a clause that wraps any map as
  one row, and a page with `"results": null` fell through to it: measured, `get_accounts/2`
  answered **`{:ok, [%{"next" => nil, "results" => nil}]}`** — the pagination wrapper as an
  account, whose number a caller would then pass to every account-scoped call. When
  `"results"` is present it now decides the shape whatever it holds, and this answers
  `{:ok, []}`. The same defect `dp_exchange_webull`'s `rows/1` had, found the same day.

## [0.3.31] - 2026-09-23

### Fixed

- **A forwarded `nil` option was used as the value instead of meaning "not set".** This
  family forwards `opts` unchanged through every layer, so an option a caller's own caller
  never set arrives as `key: nil`, and `Keyword.get/3` substitutes its default only for an
  ABSENT key. `Core.Config.opt/3` exists for exactly this; these call sites predated it and
  now use it.

  The one that mattered most was **`:to`**, and its two halves failed in opposite
  directions. The real `Feed` put `nil` in its subscriber set, and `Core.Fanout.deliver/4`
  resolves `nil` the way it resolves any name nothing answers to — nobody — so
  `subscribe/2` answered `:ok` and **data never arrived**. The fake called `send(nil, _)`,
  which raises. A consumer's tier-1 tests could not have shown them the real behaviour even
  by accident: the fake crashed where the venue went quiet.

  **`:limiter`** returned `nil` from `DpExchange.Robinhood.Supervisor.limiter_name/1`: the limiter started
  unnamed while REST resolved `limiter: nil` to `Core.DefaultRateLimiter`'s global default —
  a different, usually absent limiter. **`:subscriber`** and `:interval_ms` on the feed are
  converted for the same reason.

  **`:name` was deliberately left alone.** There `nil` is not "unset" — it is OTP's own way
  to say "do not register this process", and this package's test support starts unnamed
  feeds with it. The first pass converted it too and several test files went red at once,
  which is how that was found; it is recorded so it is not tried again. `:credentials` is
  unchanged as well, since `nil` and `%{}` already end in the same `missing_credentials`
  refusal.

  Each changed call site is tested red-before, green-after: `forwarded_nil_test.exs` drives
  `Feed.subscribe/3` and `subscribe_notices/2` against a probe standing in for the feed
  process, so what is measured is exactly the client-side resolution that changed. Core's
  conformance suite gains assertion 27 for the fake half.

## [0.3.30] - 2026-09-23

### Fixed

- **A forwarded `client_order_id: nil` sent the order with a null idempotency key — three
  times.** `order_body/2` read `Keyword.get(opts, :client_order_id, generate())`, and
  `Keyword.get/3` substitutes its default only for an ABSENT key, never for one present and
  `nil`. This family forwards `opts` unchanged by convention — the facade passes
  `with_limiter(opts)` straight through — so a caller whose own caller never set one handed
  `client_order_id: nil` down, and the order went out with `"client_order_id": null`.

  Measured against a transport answering 500: **three submissions of the same order, each
  carrying `client_order_id: null`**, because `request_opts/1` forwards `:retry_attempts`
  and `Core.HttpClient`'s default of 3 applied. The key is the whole reason those retries are
  safe; a null one is no key at all. After the fix the same run sends three attempts carrying
  one identical generated key.

  It is the forwarded-`nil` trap `Core.Config.opt/3` exists for, and the two sibling venues
  had each already got it right — `dp_exchange_coinbase` with `||`, `dp_exchange_webull` with
  an explicit `nil ->` clause. Anything that is not a non-empty string is now treated as
  absent: an empty key would be one every order shared.

  The new tests deliberately do not pin `retry_attempts: 0`, because the package's real
  retry default is what is under test and pinning it away is how it stayed invisible. They
  also assert the other half of the property — two separate orders get two different keys.

## [0.3.29] - 2026-09-15

### Fixed

- **`Fake.subscribe/2` replaced the live subscription instead of adding to it.** It was the
  identical line `update_symbols/2` carries — the two callbacks were byte-for-byte the same
  function — so a second `subscribe/2` silently dropped whatever the first had subscribed.

  The real facade unions (`wanted: MapSet.union(state.wanted, MapSet.new(symbols))` in
  `Feed`), and so does every other venue package in this family. A consumer's tier-1 tests
  against this fake therefore certified the opposite of what the venue does: subscribe twice,
  keep one symbol here and both there. That is precisely the "differently capable" divergence
  a fake exists not to have.

  `c:DpExchange.Core.Venue.subscribe/2`'s own doc does not state which it is, and it does not
  need to — the contract settles it by shape. `c:DpExchange.Core.Venue.update_symbols/2` exists to "change a live
  subscription's symbol set" and `c:DpExchange.Core.Venue.unsubscribe/2` to stop delivery for named symbols; neither
  has any purpose if `subscribe/2` already replaces, since a caller would just subscribe the
  new list. Two callbacks the contract distinguishes, implemented as one function, is the tell.

  Found by asking all five fakes the same three questions in order — subscribe, subscribe
  again, unsubscribe, replace — and four of the five answered differently from the fifth.
  Core's conformance suite gains assertion 26 so the next venue cannot reintroduce it.

  One of this package's own tests was pinning the defect. "subscribe works without options,
  and an unlisted symbol pushes nothing" asserted `coverage() == %{}` after subscribing a
  LISTED symbol and then an unlisted one — and passed only because the second call wiped the
  first. The empty map came out of the bug, not out of the property under test. It now asserts
  the listed symbol IS covered and the unlisted one is not, which holds whichever way
  `subscribe/2` composes.

## [0.3.28] - 2026-09-15

### Fixed

- **An empty or blank `api_key` was signed with rather than refused.** `is_binary/1` was the
  whole gate and `""` satisfies it. `:api_key` is not decoration on this venue — it is the
  `kid` of the scheme, it ships as `x-api-key` and it goes into the signed payload — so a
  blank one produced a fully-formed request that the venue answered 401, which `headers/5`'s
  own `@doc` says it refuses to cause ("clearer than the 401 they would otherwise become").
  Reachable by
  the commonest misconfiguration there is: a `.env` line reading `NAME=` with nothing after
  it. `System.get_env/1` returns `""` for that, not `nil`, so every `nil`-shaped guard
  upstream passes it through intact. Blank is now trimmed and treated as absent, which is the
  answer `{:missing_credentials, _}` already existed to give. Two venues in this family were
  already safe from this, and both by accident rather than by check — their credential
  formats are structured (base64 key material, a trimmed token), so the blank failed a format
  test rather than a presence test. The fields that are opaque strings had nothing to fail.
  This package is the sharp illustration of that last point: the `:private_key` half was
  already safe because `decode_seed/1` refuses anything that is not 32 bytes of base64. The
  field with a structural format was guarded; the opaque string beside it was not. A
  non-binary `:api_key` also no longer crashes the caller inside `payload/5`'s
  concatenation — it is the same condition as an absent field and gets the same answer.

## [0.3.27] - 2026-09-14

### Added

- **A test pinning that a retried order carries the SAME idempotency key.** This venue's
  order writes retry — safely, because `client_order_id` is documented as an idempotency key
  and is generated here when the caller gives none, so a retry asks the venue to complete the
  same order rather than place another.

  That safety rests on the key being generated once, while the body is built, with the retry
  loop re-sending that body unchanged. **Nothing pinned it.** Move the generation inside the
  loop and every attempt becomes a distinct order, with the whole suite still green — the
  worst failure available here, arrived at by a change that looks like a refactor.

  Found while fixing `dp_exchange_schwab` and `dp_exchange_gemini`, whose order writes had no
  such key and were retrying anyway; they now send once. The rule across the family is not
  "never retry a write" but "never repeat an action the venue cannot tell apart from the
  first one", and this test is what makes this venue's half of it verifiable.

## [0.3.26] - 2026-09-14

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.25] - 2026-09-14

### Fixed

- **`to_exchange_symbol/1` no longer decorates a non-pair with this venue's separator.**
  `"AAPL"` came back `"AAPL-"` and `""` came back `"-"`, because this venue maps with
  `sep: "-"` and `CanonicalPair.to_exchange/2` joined `base <> sep <> quote` unconditionally.
  The fix is in `dp_exchange_core` 0.3.23 and the floor moves to match, so a consumer
  resolving an older core cannot silently get the old behaviour back.

  The string it produced was plausible, which is what made it expensive: it went into a
  request URL, the venue answered 404, and `classify/1` reported `{:refused, :not_listed}` —
  this package telling a caller the VENUE said their symbol is not listed, when what happened
  is that the normaliser invented a symbol the venue was never asked about.

- **The moduledoc promised a defensive boundary it does not provide, and the code is right.**
  It said any un-canonical form "gets normalised here rather than leaking upward — a
  lowercase `btc-usd`, or a separatorless form". A separatorless form is NOT normalised on
  this venue: `CanonicalPair` consults the quote list only for a mapping declaring `sep: ""`,
  so `"BTCUSD"` comes back uppercased and unsplit.

  The promise was removed rather than the behaviour changed. Guessing a split from a quote
  suffix is safe on a venue that only ever names pairs and unsafe in general — a bare ticker
  ending in a quote code (`PLUSD`) would silently become `PL-USD`, a different instrument —
  and an unrecognised symbol that collects nothing is the cheaper of the two failures.

- **A timestamp of zero or less decoded to 1970 instead of being refused.** `from_epoch/1`
  already used the non-raising `DateTime.from_unix/2` and already picked seconds or
  milliseconds by threshold, so the out-of-range hazard never applied here — but
  `from_unix/2` answers `{:ok, ~U[1970-01-01 00:00:00Z]}` for `0` and a 1969 instant for
  negatives, and those are perfectly valid `DateTime`s. That is the dangerous case rather
  than the obvious one: `0` is a common venue sentinel for "unknown", and a row dated 1970 is
  a real timestamp to every consumer that only checks for `nil`.

  The comment there called 1970 "loud". It is not — a consumer computing an age gets
  fifty-six years and may skip the row, but one that logs or charts the timestamp shows 1970
  and calls it data. The family settled this for level timestamps ("an unreadable level
  timestamp does not become the epoch") and the same answer now holds wherever an epoch is
  converted, in this package and in the other four.

## [0.3.24] - 2026-09-14

### Fixed

- **The poll's notices named this venue as a string, so half of them were unroutable.**
  `Core.PollingFeed` named its notices by its `label`, so this package emitted `:robinhood`
  on the `:link_down` notices `Feed` builds itself and `"robinhood"` on every
  `:coverage_change` the poll raised. A consumer matching `notice.provider == :robinhood`
  saw the first kind and silently missed the second — which is the kind that says this
  feed is delivering nothing, the thing most worth hearing from a venue with no stream.
  `Feed` now passes Core 0.3.17's `provider: :robinhood`, and `details.label` still names
  which feed spoke. The `dp_exchange_core` floor moves to `~> 0.3.17` accordingly: below
  that the option does not exist and would be silently ignored, which is the same bug
  wearing a passing test suite.

## [0.3.23] - 2026-09-13

### Changed

- **`quantization/2` was never called through the facade.** Every assertion about it went
  straight to `Rest`, so the facade clause that threads `credentials/1` and `with_limiter/1`
  into the call had never executed. A delegate wired to the wrong `Rest` function, or one
  dropping the limiter wrap, compiles and type-checks and leaves the suite green — verified
  by making that exact swap, which now fails.

  No delegation was wrong. Found by reading which lines of `DpExchange.Robinhood` the suite
  never executes, with the `def ... \\ []` head artifact filtered out.

  Coverage 95.34% to 95.52%.

## [0.3.22] - 2026-09-13

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.21] - 2026-09-13

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.20] - 2026-09-13

_No consumer-facing changes to this package._ The release carried a `mix.lock` move
only: `dp_exchange_core` 0.3.10 → 0.3.13, which is what makes Core's assertion 25 (order
book ordering) run against this package's conformance suite. Nothing in `lib/` changed.

Backfilled by hand on 2026-09-13 — see dp-exchange-coinbase issue #2, which reported the
identical shape here. The heading was absent from the published tarball because
`## [Unreleased]` was empty at release time and the pipeline skipped the cut. **The 0.3.20
tarball on Hex cannot be changed and still has no heading**; this entry makes the record
complete from the next release onward.

## [0.3.19] - 2026-09-12
### Changed

- **`usage-rules.md` documents the error shapes this package started returning this week.**
  Several calls that used to answer `{:ok, _}` with a value a consumer could not act on now
  refuse instead, and none of those refusals had reached the document a consuming agent
  actually reads. CLAUDE.md is explicit that `usage-rules.md` "is not optional and it is not
  the README", and shipping the behaviour without it left a consumer to discover the new
  shapes from a crash.

  A consumer matching only `{:ok, _}` needs no change. One that enumerates error reasons now
  has them, each with whether retrying is worth anything — which is the part that decides
  what a caller does next, and the part a bare list of atoms would leave out.
## [0.3.18] - 2026-09-12

### Fixed

- **`mix.lock` moved to `dp_exchange_core` 0.3.10.** It carries two conformance-suite
  consolidations and two test-isolation fixes in Core's own suite; for this package the
  effect is that every fake call the contract suite makes now builds its arguments through
  one builder, so this venue's `endpoint_opts` and `endpoint_symbols` reach all of them
  rather than only the call sites that happened to be wired. `mix.lock` is committed and CI
  honours it, so the pin allowing the newer Core was never the same thing as running it.

## [0.3.17] - 2026-09-12

### Fixed

- **Two conformance assertions were inert here, and are not any more.** Core's assertions 14
  (`get_top_of_book/2` returns a `TopOfBook` with a `DateTime` `observed_at` and no `price`
  field) and 23 (`Quote`/`OrderBook` carry the venue's own time or `nil`, never an unparsed
  stand-in) both called this package's fake with no credential — those endpoints are
  public-SHAPED, so a credential can only travel in `opts`, and nothing put one there. This
  package answered `{:error, {:missing_credentials, _}}` and the assertions' skip-on-refusal
  clause took that for an answer.

  Measured: with a fake deliberately returning `observed_at: nil` — the exact defect
  assertion 14 exists to catch — this package's contract suite passed clean against Core
  0.3.8. Against 0.3.9 it fails, on exactly the endpoints `capabilities/0` declares active.
  Locked forward accordingly; `mix.lock` is committed and CI honours it, so the pin allowing
  the newer Core was never the same thing as running it.

## [0.3.16] - 2026-09-12

### Fixed

- **`mix.lock` moved to `dp_exchange_core` 0.3.8, so assertion 24's refusal check runs
  here.** 0.3.8 stops that assertion accepting a refusal from an endpoint `capabilities/0`
  declares active — the clause that let three packages pass an assertion which never
  executed on them. The pin already allowed the new Core, but `mix.lock` is committed and CI
  runs `mix deps.get`, which honours it: "the pin allows it" and "CI resolves it" are
  different statements and only the second one decides what actually runs.

## [0.3.15] - 2026-09-12

### Fixed

- **This package was passing fake-driven conformance assertions that never ran.** Several
  assertions in `Core.AdapterContract` call an active endpoint through this venue's fake,
  and every account-scoped one was refused for the missing account before it reached the
  behaviour under test. The suite took that refusal as a legitimate answer and skipped —
  green, and proving nothing.

  Caught by deliberately breaking this package's fake against Core's new assertion 24
  (a `Balance` must name the asset it is a balance of): the suite stayed green. It was never
  confined to 24 — **assertion 17, the credential gate, had been passing for the wrong
  reason**, getting its expected failure from the absent account rather than from the
  stripped credential it exists to test.

  The contract test now declares `endpoint_opts:`, Core 0.3.7's new option, naming the
  option each of this venue's own endpoints needs. Verified the way the gap was found: with
  the fake broken on purpose, the suite now fails.

## [0.3.14] - 2026-09-11

### Fixed

- **A balance the venue did not attribute to an asset was returned as success.**
  `Core.Types.Balance`'s `new/1` refuses a `nil` in `:currency`, and this decoder never
  called `new/1` — it builds the struct literally, as all five venue packages do, 85 call
  sites between them — so the check never ran and the field came straight out of the venue's
  JSON by key. A renamed or absent key produced `%Balance{currency: nil}`: an amount
  attributable to no asset, inside `{:ok, balances}`, which a consumer cannot size, book or
  reconcile against. It is precisely the renamed-field scenario `Core.Types.Validate`'s
  moduledoc was written for, arriving through the one path that bypassed the constructor
  written to catch it.

  Such a row now refuses the whole reply rather than being emitted or silently dropped —
  dropping it would read as "you hold none of that asset", a different and more dangerous
  claim than "this response could not be read".

  **`:balance` is deliberately not guarded the same way.** `Core.Types.Balance` now states
  that it may honestly be `nil` while `:currency` may not, and the two are not the same kind
  of required: an unknown quantity is still a balance, an unattributable one is not.

## [0.3.13] - 2026-09-11

### Fixed

- **`subscribe_notices/2` could kill the caller for asking during trouble.** It was the one
  public call in `Feed` left on `GenServer.call/2`'s five-second default timeout. Every
  sibling call — `subscribe/3`, `unsubscribe/2`, `update_symbols/2`, `coverage/1` — is given
  `@call_timeout`, which is this package's own statement of how long the feed may
  legitimately take to answer on a busy mailbox.

  A consumer registers for notices at start-up, which is precisely when that mailbox is
  deepest: the transport is coming up, symbols are being resolved, and the handler itself may
  replay a notice to the newly-registered subscriber. A `GenServer.call/3` timeout exits in
  the **caller**, not in the feed — so the channel a host uses to hear that something is
  wrong was the one call that could take the host's calling process down for asking under
  exactly the conditions it exists to report.

  Now uses `@call_timeout` like every other call. The test blocks the feed's own process for
  six seconds — past the old default, nowhere near the new timeout — and asserts both that
  the call succeeds and that it genuinely queued behind the block, so it fails on the
  unfixed code rather than passing for free.

## [0.3.11] - 2026-09-11

### Fixed

- **A response that was not an order came back as an empty order, reported as success.**
  `to_order/1`'s fallback clause built a `%Types.Order{}` with `id`, `symbol`, `side`,
  `order_type`, `quantity` and `status` all `nil` and handed it back as `{:ok, order}` from
  `get_order/3`, `place_order/3` and `cancel_order/3`. Nothing about that value said the
  venue had not sent an order: `Types.Order` deliberately permits `nil` in each of those
  fields — this venue's own cancel acknowledgement, which carries an id and nothing else, is
  the case the type was widened for — so the struct could not carry the distinction. Only the
  decoder could, and it was discarding it.

  `place_order/3` is where that cost the most, because it moves funds: a caller was told the
  call succeeded and told nothing about whether an order exists, which is the one thing it
  asked. `get_orders/2` had the list form of the same defect, where one malformed element
  became one blank order among real ones.

  Now `{:error, :unexpected_response_shape}`, the same refusal
  `DpExchange.Gemini.Private.to_order/1` returns for the identical condition, and one bad row
  refuses the whole list rather than seeding it with a blank order.

- **A `200` this package could not decode became an empty object, and then an empty
  everything.** `decode/1` collapsed any unparseable body to `%{}`. `%{}` is a map, so it
  passed straight through the order, balance and top-of-book readers and came out as a
  well-formed struct with every field `nil`, returned as `{:ok, value}` — two substitutions in
  sequence, where catching either one alone would have been enough.

  The realistic source is not malformed JSON from Robinhood. It is a `200` that never reached
  Robinhood: an interstitial, a captive portal or a CDN maintenance page, each of which
  answers `200 text/html`. A caller polling balances through one of those was told,
  truthfully-looking, that it held nothing.

  Success bodies now refuse with `{:error, {:undecodable_response, :robinhood}}`. Refusal
  bodies keep the lenient decode on purpose — a `4xx` is read for a human-readable reason,
  the status code has already established the refusal, and `{:venue_error, status}` stays
  true whether or not there was a reason in the body.

- **`"NaN"` and `"Inf"` from a venue became real `Decimal` prices and flowed through
  untouched.** Every numeric field in this package funnels through a `decimal/1` helper whose
  binary clause uses `Decimal.parse/1` and requires the whole string be consumed — the
  family's established idiom, and the fix for a venue sending the literal `"null"` in a price
  field. **That guard is not sufficient on its own.** `"NaN"`, `"Inf"` and `"-Inf"` all parse
  *fully*, and case-insensitively: `"-nan"`, `"inf"` and `"Infinity"` too. Each one arrived as
  a well-formed `Decimal` and was admitted as a price.

  That is worse than the raise the parse replaced, because it fails a long way from the
  cause. Measured:

  - `Decimal.add(nan, 1)` is `NaN` — it poisons a consumer's arithmetic **silently**.
  - `Decimal.compare(nan, _)` **raises** `invalid_operation: operation on NaN` — in the
    consumer's own process, with a message naming `Decimal` rather than the venue that sent
    it, and a stacktrace pointing nowhere near this package.
  - An `Infinity` is quieter still: it never raises and compares greater than everything, so
    it silently wins every "is this the best price" test a consumer makes.

  **Found where it was fixed, not where it applied.** `dp_exchange_webull` hit this and
  guarded both of its own copies; the other four venues guarded **none at all — this one had 1**. Every
  copy in the family now rejects a non-finite value the same way it rejects an unparsable
  one — as absent, which is what a price that is not a number actually is.

  Tested per venue at the decode seam, and the tests were verified against the *unguarded*
  helper first: eight of ten fail without the check. They cover the lowercase and mixed
  spellings too, since a guard matching only the canonical `"NaN"` would let `"inf"` straight
  through.

## [0.3.10] - 2026-09-11

### Added

- **`script/check_doc_sources.sh` now reports the age and provenance of this package's own
  capability claims.** `capabilities/0` carries `measured_at` and `measured_against` because
  CLAUDE.md is explicit — *"Declare what you measured, not what you assume. If it was
  measured, say when and against what."* Both were populated and **nothing read them**: not
  the weekly checker, not a test, not a line of consumer documentation.

  That is the same shape as the `MANUAL` documentation rows before they were aged — a claim
  that quietly gets old while still reading as current. The check reports the age against the
  same `STALE_DAYS` threshold, and reports a missing `measured_against` as its own finding,
  because half the rule is not the rule.

  Reported, never enforced. A stale measurement is not a build failure; it is a venue nobody
  has re-checked, and only a person re-measuring can fix it.

- **`usage-rules.md` tells consumers those fields exist and what to do with them.** They ship
  inside the Hex tarball and are what a consuming agent reads, and none of the five mentioned
  provenance at all. The distinction worth acting on is not the date but
  `measured_against`: a figure measured live against the venue's API and one read off a
  documentation page and never probed are different kinds of claim, and this package's
  declarations contain both.

### Fixed

- **The first version of that check would have reported `MISSING` on every venue, forever.**
  It grepped for `measured_against: "…"` on one line. Every venue in this family states the
  field as a multi-line `<>` concatenation, because the honest answer is a paragraph — which
  documents, which endpoints, measured live or read from a page. A single-line grep matches
  none of them.

  Recorded rather than quietly corrected, because the same mistake was made twice in the same
  hour: the reading that produced the check also concluded `measured_against` was unset
  across the whole family, and came within one commit of replacing five accurate provenance
  statements — including this one's — with a flat "not probed against the live API". For
  `dp_exchange_gemini` that would have been **false**: its statement records timeframes and
  candle windows measured *live* against `api.gemini.com`. A checker that cannot see a value
  is not evidence the value is absent.

  The field is now detected by presence and reported as a `file:line` pointer rather than
  quoted. These statements run to a paragraph each and the clause that matters is rarely the
  first one, so an excerpt in a weekly notice would mislead more than it informs.

## [0.3.9] - 2026-09-11

### Fixed

- **A dead subscriber's pid was never removed, and the fan-out walked it on every message
  for the life of the feed.** `Core.Fanout.resolve/1` skipped a dead subscriber at send
  time, so no *events* accumulated for one — which is what the contract asks for, and it was
  true. What accumulated was the **pid**. Nothing monitored a subscriber or pruned one, so a
  supervised consumer that restarts left its old pid behind on every restart.

  That is linear cost on the hot path: `deliver/4` walks the whole set and calls
  `Process.alive?/1` per entry, per message. Measured in `dp_exchange_core` 0.3.3 —

  | dead pids in set | µs per fan-out |
  |---|---|
  | 0 | 0.095 |
  | 200 | 4.301 |
  | 1000 | 22.842 |

  — roughly **240×** at a thousand accumulated pids, inside the one process every
  subscriber's data flows through.

  Subscribers are now monitored, and a `:DOWN` drops the pid from every set it was in.

  **A registered name is deliberately not pruned.** A pid that has died is gone permanently,
  so removing it is always right. A name is not a process: `subscribe/2` accepts one
  precisely so a consumer can restart under it, and a monitor fires when the *current holder*
  dies. Pruning on that would silently unsubscribe a consumer whose supervisor is about to
  bring it straight back under the same name — data loss with nothing to notice it by, which
  is worse than the leak. A name cannot leak anyway: the set holds one atom however many
  restarts happen.

  **This venue prunes `notice_subscribers` only.** `state.subscriber` — the data consumer —
  is configuration rather than a subscription: it arrives in `start_link/1`'s opts and no
  call can change it. Dropping it when its holder dies would leave a feed that can never
  deliver again with nothing able to repair it short of restarting the tree, and it cannot
  leak either, being one pid rather than a set that accumulates.
## [0.3.8] - 2026-09-11

### Added

- **`check_doc_sources.sh` now checks whether its own manifest is COMPLETE.** Everything it
  did before verified the sources that were listed; nothing verified that the list covered
  what this package's `docs/reference/` actually cites. A checker whose coverage nobody
  audits reports "all sources resolve" while saying nothing about the sources it was never
  told about.

  The gap was real: `dp_exchange_gemini` cited 22 distinct URLs and listed 12, leaving two
  genuine vendor documentation pages — the WebSocket streams introduction that
  `websocket-api-replacement.md` names as its source, and one of the four API specifications
  `endpoint-inventory.md` diffs — unchecked by anything.

  Two classes, reported separately, because only one can be judged mechanically:

  **UNLISTED** — cited on a host the manifest already names as documentation. Same vendor,
  same docs site, different page: near-certainly a source that belongs in the manifest.

  **UNKNOWN** — cited on a host the manifest does not name at all. Deliberately **not**
  assumed to be documentation, because most are not: `api.gemini.com`,
  `api.sandbox.webull.com` and `api.schwabapi.com` are venue APIs, and adding one here would
  put a live venue into a **weekly scheduled fetch**. D7 is explicit that a venue seeing a
  package poll it on a timer will rate-limit or block. These are listed for a person to
  classify and never auto-added.

  Non-blocking, like the rest of the script: it prints and does not change the exit code. An
  unlisted page is a gap in evidence, not a broken build.

- **A re-capture command in `endpoint-inventory.md` broke when followed literally.** It
  wrote its placeholder in angle brackets — the docs host followed by `<that bundle>`. In
  prose that reads fine; pasted into a shell, `<` is an input redirect, so the command
  silently fetched the bare host with its stdin pointed at a file called `that` and never
  touched the bundle it was supposed to read. It now uses shell variables and runs end to
  end.

  Found by the coverage check above, which reported the mangled string as a cited URL on an
  unrecognised host — it was looking for unverified documentation sources and turned up a
  broken command instead. The first fix replaced the placeholder with `BUNDLE_PATH`, and the
  same check immediately reported **that** as a cited-but-unlisted documentation URL. It was
  right to: a URL-shaped placeholder is still an unfollowable URL, and the fix had moved the
  defect rather than removed it.

- **The documentation root is now a checked source.** This venue publishes exactly one
  documentation page, so its manifest listed exactly one URL — the thinnest evidence base in
  the family. `https://docs.robinhood.com` 307s to that page, and if that redirect ever

- **Both of this package's scheduled checkers were run by hand for the first time, and they
  pass.** Neither had ever executed: they are scheduled weekly for Monday and landed on a
  Tuesday, so no cron had come around. A checker nobody has watched run is a checker nobody
  has proved works — and running these found the manifest-coverage gap above, which is not
  the defect either of them was written to catch.

  No vendor drift: every cited documentation source resolves exactly as recorded.
## [0.3.7] - 2026-09-11

### Changed

- **CI runs `mix test --cover --warnings-as-errors`.** `mix compile --warnings-as-errors`
  already covered `lib/`, but test files are compiled by `mix test`, which had no such flag
  — so a compile warning in a test file was permanent and green. Together the two now mean
  no warning survives anywhere in the build.

  The argument is not tidiness. A handful of permanent warnings is exactly the noise a
  genuinely wrong one hides behind. The gap was found by running
  `script/check_dependency_floor.sh` by hand — a checker scheduled weekly that had never
  once executed, because it landed on a Tuesday and its cron is Monday — and reading what
  scrolled past. `dp_exchange_core` 0.3.2 fixes five such warnings in the shared conformance
  suite, two of which were real defects that made every venue package noisy.

  Verified by injecting an unused function into a test file and confirming the run aborts: a
  gate nobody has watched fail is a gate nobody has proved.

## [0.3.6] - 2026-09-11

### Changed

- **`dp_exchange_core` floor raised to `~> 0.3.1`.** Core 0.3.0 deleted
  `Core.DataProvider` and `Core.FeedBehaviour` — two contracts with zero implementers, one
  of which was a **second, competing definition of the venue interface** carrying every
  shape this family has since fixed (prices as strings, providers as strings, balances with
  no timestamp, a single quote timestamp, `{:error, String.t()}` flattening the
  refusal/error distinction). A venue author who found it first would have built all of
  those, plausibly, and every one would have compiled.

  **No code changes here**: this package referenced neither module. The floor moves because
  a pin of `~> 0.2.8` would not resolve 0.3.x — the pin doing its job, not a problem to
  route around — and because staying behind would leave this package on a Core that still
  ships the contradicting contract.

  Resolved and compiled against before the pin was written, per the rule this file's own
  dependency comment already records: a floor is only correct once it has been *resolved*,
  never once it has been reasoned about.

## [0.3.5] - 2026-09-11

### Added

- **This package now reports a link on the telemetry channel, where before it would have
  read as permanently disconnected.** `Core.Telemetry` said `[:dp_exchange, :link, …]` are
  the events "every venue package emits"; there was not one `:telemetry.execute/3` call
  anywhere in the family for as long as the spec existed. `:telemetry.attach/4` against a
  name nobody emits **succeeds** — so a consumer wired a dashboard to it, got no error, and
  saw an empty panel, which reads as a venue with no traffic rather than as an unimplemented
  spec.

  **This venue holds no socket — its link is the poller** — so the events come from
  `Core.PollingFeed` 0.2.8 rather than from anything here: `:link, :event` per delivered
  payload, and `:link, :up` / `:link, :down` mapped onto the delivering-nothing latch that
  already existed, so they inherit its once-per-crossing property and cannot storm on a long
  outage. What carries the route is package-internal; a consumer should not have to know
  which venues in the family hold a socket.

  `:bytes` is **absent** from this venue's `:link, :event`, not zero. A poll has no frame, so
  there is no point at which a byte count means what it does on a socket — and a consumer
  summing `:bytes` across a mixed fleet must get the streaming venues' throughput, not a
  total silently depressed by every poller reporting a confident zero.

  The request and rate-limit events come free with the same Core release, since this
  package's REST goes through `Core.HttpClient` and its metered calls through
  `Core.DefaultRateLimiter`.

  **The metrics channel is alongside the notice channel, never instead of it.** A
  `Core.Notice` is a condition a consumer must ACT on; telemetry is aggregate and lossy by
  design.

### Changed

- **`dp_exchange_core` floor raised to `~> 0.2.8`**, the release that both emits these events
  from the shared modules and adds `Core.Telemetry.link_event/2` for a route with no wire
  size to report.

## [0.3.4] - 2026-09-11

### Added

- **Back-pressure: a slow subscriber no longer gets an unbounded mailbox.** `Core.Venue`'s
  `subscribe/2` doc promised this from the day the contract was written, and no venue in
  this family implemented any of it — every one fanned out with a bare `send/2` and had
  never looked at a subscriber's mailbox. A consumer that stalled accumulated a mailbox
  until the node died, with no notice, no log line, and `coverage/1` reporting perfect
  health throughout, because the feed genuinely was delivering.

  Past a bound (default 10,000 queued messages, `:max_queue_len` at start) this feed stops
  sending to that subscriber and emits a `:degraded` notice naming it, the queue length and
  the bound — and a second `severity: :info` notice when it catches up. The pair brackets
  exactly the window a consumer has to reconcile from the pull endpoints.

  Implemented in `dp_exchange_core` 0.2.6 as `Core.Fanout`, shared rather than written five
  times. Three properties worth stating, because they are what make dropping acceptable at
  all: another subscriber that is keeping up is unaffected; `coverage/1` does not change,
  because it reports what the *venue* delivered to this package and not what this package
  forwarded; and **notices are never subject to the bound**, since the notice saying a
  subscriber is being dropped must not be the first casualty of that same subscriber being
  dropped.

  See `usage-rules.md`, "A slow subscriber gets dropped, and told".

### Changed

- **`dp_exchange_core` floor raised to `~> 0.2.6`, and this one is hard.** `Feed` calls
  `Core.Fanout.max_queue_len!/2` at `init/1` and `Core.Fanout.deliver/4` on every payload.
  Against a lower Core this package does not misbehave, it fails to compile — which is the
  good outcome.

- **The pid-or-registered-name subscriber resolution moved to `Core.Fanout.resolve/1`.** All
  five venues had written it identically since DpCryptoManagement's issue #15; the data path
  and the notice path now share one definition, so they cannot drift into disagreeing about
  what counts as a reachable subscriber.

## [0.3.3] - 2026-09-10

### Fixed

- **No published version was attributable to a changelog entry (dp-exchange-core issue
  #32).** Every entry in this repository's `CHANGELOG.md` sat under `## [Unreleased]` — in
  the **published tarball**, since `CHANGELOG.md` ships inside it — so a consumer could not
  tell which version introduced a breaking change, or whether they had already taken one.

  That mapping is load-bearing here rather than cosmetic. This family signals a breaking
  change with a **minor bump**, and those changes are repeatedly a refusal tuple or struct
  gaining a field: invisible to the compiler, and invisible to a test that pins the old
  shape. The reporting consumer's written upgrade procedure is *"read `CHANGELOG.md` for a
  `### Changed — BREAKING` section, then grep for every clause matching the old shape"* —
  which needs version → change. Without it, `### Changed — BREAKING` says *that* the shape
  changed and never whether they already have it.

  They gave two incidents from the same three days, and the difference between them is the
  whole argument: `dp_exchange_gemini` 0.1.42's refusal-shape change was found **after
  shipping**, by reading a fix comment, while `dp_exchange_webull` 0.4.0's was caught
  **before** — because that entry happened to name the version in its prose.

  **Two halves, because fixing only one would have let it recur immediately:**

  - **Going forward**, the release pipeline cuts a `## [x.y.z] - YYYY-MM-DD` heading itself,
    in the publish job and **before `mix hex.publish`** — a heading added after the upload
    would describe a tarball nobody can read.
  - **Retroactively**, the accumulated block now sits under a `## [<version>] and earlier`
    heading. Attributing each of ~1,600 lines to the exact release that carried it is
    archaeology; this restores the one fact a consumer needs from it — that none of it is
    pending — which is what the reporter suggested.

  The issue measured five packages, from their `deps/`. `dp_exchange_schwab` has the same
  defect and is not one of their dependencies, so it could not appear in their table: six
  instances, all fixed here.


## [0.3.2] and earlier - 2026-09-10

**Everything below this line is published.** Entries were accumulated under
`[Unreleased]` from the first release to `0.3.2`, so no reader could tell shipped work
from pending — dp-exchange-core issue #32. Attributing each entry to the exact version
that carried it would be archaeology across hundreds of releases; this heading restores
the one fact a consumer actually needs from it, which is that none of it is pending.

Releases from here on cut their own `## [x.y.z]` heading at publish time, so this is
the last block that will ever need a range.

### Changed — BREAKING

- **`Core.Types.Quote` and `Core.Types.OrderBook` no longer carry `:timestamp`.** They carry
  **`:venue_time`** (the venue's own, `nil` where the venue publishes none) and
  **`:observed_at`** (when this package read it, always present). Requires
  `dp_exchange_core ~> 0.2.1`; this package's own version takes a minor bump to signal it.

  `:timestamp` was documented as the venue's own and "never invented", and two packages in
  this family could not keep that promise, because the frames they decode carry no venue time
  at all. With one field their only options were to lie or drop real data, and they lied.

  **This package constructs neither type** — it delivers `Core.Types.TopOfBook`, which has
  had this shape from the start. Nothing here changed but the `dp_exchange_core` floor, and
  it moves in the same batch for a reason worth stating: a consumer pairing a `~> 0.1` venue
  with a `~> 0.2` one could not resolve them together, so the family moves as one or not at
  all.

  The full reasoning, the three options weighed and the consumer's own argument for this one
  are in `dp_exchange_core`'s
  `docs/design/closed/2026-09-09_venue-time-and-observed-time.md`, announced and answered as
  dp-exchange-core issue #31. `Trade`, `Fill`, `Balance` and `OrderBookDelta` are unchanged.

### Fixed

- **The `trading_pairs` pagination walk had no page bound, and the cycle guard could not
  substitute for one.** `walk/5` refused a `next` pointing at a path it had already
  fetched, which catches a venue that loops back — and cannot catch one that hands back a
  **new** path every time (`?cursor=1`, `?cursor=2`, …), because no path ever repeats. A
  venue-side defect of that shape would have walked forever, holding the caller and
  spending a signed request per page until something else broke. This was the only venue
  in the family walking a cursor with no bound; `dp_exchange_coinbase` and
  `dp_exchange_webull` both already had one.

  Bounded at 50 pages, failing closed with `{:error, :too_many_trading_pair_pages}` rather
  than returning what it had — a truncated catalogue answered as `{:ok, rows}` is a partial
  list presented as complete, which is the "nearby substitute where an error belongs"
  failure this family keeps paying for, and it is how every other venue's bound already
  behaves. Robinhood Crypto lists on the order of a hundred pairs, so 50 pages is roughly
  two orders of magnitude of headroom.

### Changed

- **The same walk is now linear rather than quadratic.** It accumulated with
  `acc ++ results` per page, copying the whole accumulator every time. Pages are now
  collected as a list of pages and concatenated once. Measured on the shapes that matter:
  50 pages × 250 rows is 1.1 ms quadratic against 63 µs linear.
  **At the bound that is ~0.02% of a walk dominated by 50 HTTP round trips** — this came
  along with the bound above rather than standing on its own, and the same pattern is
  deliberately left alone elsewhere in the family, where it is bounded and the
  measurement says it does not matter.

  The cycle guard's `seen` stays a plain list. A `MapSet` was tried and reverted: with
  the page bound in place the scan is over at most 50 entries, so it buys nothing
  measurable, and it cost a dialyzer opacity warning — a worse trade than the scan it
  removed.

### Fixed

- **Reads now carry `@call_timeout` explicitly, exactly as writes already did.**
  `coverage/1`, `coverage_by_kind/1`, `status/1` and `wanted/1` took `GenServer.call/2`'s
  implicit **five seconds** while every write named a generous one, and that asymmetry is
  what turned a bounded delay into a dead caller in dp-exchange-core issue #28: `coverage/1`
  is the call a consumer's health check makes, so any moment the Feed was legitimately busy
  for longer than five seconds turned a health check into an **exit** — and into a dead
  consumer process, when the read happened inside the consumer's own `handle_call/3`. The
  blocking is fixed at its sources rather than papered over here; this is the second line of
  defence. A read that has to queue behind something should wait for it, not die of it.

### Documentation

- **`Credentials`' moduledoc now says that the redaction wrap lives in `child_spec/1`, and
  that bypassing `child_spec/1` bypasses it.** Requested by the consumer who verified the
  dp-exchange-core #29 fix and then went looking for their canary in their own supervisor's
  state — and found it. Their supervision code builds the child spec itself
  (`start: {__MODULE__, :start_feed, [module, opts, pairs]}`) for a legitimate reason: a
  `Core.PollingFeed`-shaped facade defaults `subscriber` to `self()`, which resolves to the
  *supervisor* when `start_link/1` is called from `init/1`, so a different delivery target
  can only be set at `start_link` time. On that path `child_spec/1` never runs, their
  supervisor stores the raw map, and OTP renders the live key on the next crash exactly as
  before. **Upgrading does not fix it, because nothing from this package is on that path.**

  No code change: `wrap/1` and `wrap_opt/1` were already public, which was all that path
  needed. What was missing was anyone saying so — the natural assumption, "upgraded,
  therefore redacted", is wrong there, and assertion 22 cannot see it because it asks about
  `child_spec/1`'s own rendering. `dp_exchange_core`'s `usage-rules/auth.md` carries the
  full version, including the reshaping case that bit them: a host mapping its own key
  names into a venue's and returning a bare map re-introduces the leak in its own code,
  downstream of anything a package can reach.

### Fixed

- **A read-only coverage call could kill the feed — dp-exchange-core issue #28.**
  `handle_call` delegated straight into `Core.PollingFeed` with `GenServer.call/2`'s
  five-second default, into a process that could not answer while a fetch was in flight —
  `:fetch_timeout_ms` floors at **30 seconds**, so a coverage read landing during an
  ordinary poll was not unlucky, it was a guaranteed timeout. The exit propagated out of
  `handle_call/3` and killed `Feed`, which restarts from the static opts its supervisor
  holds and never carries a consumer's later subscriptions. The reporting consumer watched
  a live venue go **61 pairs to 0 and stay there**, with the process alive, idle, and
  passing every liveness check. Asking whether the venue was healthy is what made it
  unhealthy.

  `Core.PollingFeed` no longer blocks on its fetch, which removes the cause. These reads
  are guarded here regardless, and it is not belt-and-braces: a poller mid-restart, wedged
  by something else, or simply gone is a condition this `Feed` has to survive, and no fix
  inside `PollingFeed` can promise it always answers.

  The fallback says the least that is true. `c:DpExchange.Core.Venue.coverage/1` returns a
  map, so an error tuple is not sayable, and an absent symbol already means
  `:not_covered` — while replying with a **remembered** coverage would assert arrivals
  nobody confirmed, the "nearby substitute where an error belongs" this family keeps paying
  for. A `:link_down` notice carries what an empty map cannot: **"we could not ask" is not
  "nothing arrived"**, and only the notice distinguishes them.

- **Credentials were written to the log in cleartext by any crash — dp-exchange-core issue
  #29.** A supervisor stores the `{module, :start_link, [opts]}` MFA its child spec names,
  and OTP writes that argument list through `inspect/1` into the `Start Call:` line of the
  report it logs on **any** child termination. `:credentials` arrived as a plain map, so
  every crash printed the live secret in full. It needs no unusual conditions, it lands in
  ordinary application logs — the artifact most likely to be shipped to an aggregator or
  attached to a bug report — and it defeats credential hygiene upstream of it: a consumer
  can hold the key encrypted at rest and still have it written out in the clear. The
  reporting consumer found live keys this way and nearly pasted them into a GitHub issue
  while reporting a different bug.

  `child_spec/1` now wraps `:credentials` with `DpExchange.Robinhood.Credentials.wrap_opt/1`, and
  **the placement is the fix**: wrapping in `start_link/1` or `init/1` does nothing,
  because by then the supervisor above has already captured the raw list. `Feed.child_spec/1` does the same, for a consumer supervising the feed directly. Redacting the
  value rather than setting the `:sensitive` process flag is deliberate — that flag
  suppresses the whole report, including the stack trace that made the unrelated bug
  diagnosable. This keeps the report and removes only the secret. `dp_exchange_core`'s
  conformance suite gains **assertion 22** for exactly this, so it cannot come back here or
  arrive in a new venue.

### Added

- **`script/check_doc_sources.sh` and `docs/reference/robinhood/doc-sources.tsv`** — a weekly,
  non-blocking check that every vendor documentation page this package cites still resolves
  the way it did when a person read it. It records status and redirect destination and does
  **not** follow redirects or diff content: a permanent redirect is itself the change notice
  (this family lost a streaming API to one, announced by nothing else), while content
  diffing a rendered docs site would be red every week for reasons that are never the reason
  we care about. Built after auditing what would have caught each way five vendors'
  documentation turned out to be wrong — across that whole sample a *changelog* diff caught
  nothing, and an *index* diff was the only mechanism that ever fired. It earned itself
  immediately: on its first run in `dp_exchange_webull` it caught a cited page that 404s, and
  pulling that thread found a rate ceiling five times too permissive against that venue's own
  per-endpoint table. Scheduled Mondays 09:20 UTC via
  `.github/workflows/doc-sources-check.yml`, never on push, never in the publish chain.
  Documentation sites only — never a venue API, which tier 2's never-on-a-schedule rule
  still forbids.

  One page is tracked here, and that is the finding: `docs.robinhood.com/crypto/trading/`
  is the entire published surface for this venue. Every claim this package makes about
  Robinhood traces to it, so losing it silently would matter more here than anywhere else
  in the family.

### Changed

- **The feed polls `best_bid_ask` in bulk now — one signed request a cycle, not one per
  symbol.** At the ~86-pair catalogue this package inherited, that is roughly 86 signed
  requests a cycle before this change, 1 after — a consumer watching their rate limiter
  will see the drop. `Rest.get_top_of_book_bulk/3` uses the endpoint's own repeatable
  `symbol` query parameter (`?symbol=BTC-USD&symbol=ETH-USD`, confirmed against the
  vendor's OpenAPI document, 2026-09-06) to ask for every symbol in one request, and
  `Feed` now runs `Core.PollingFeed` in its bulk `:fetch_all` mode instead of per-symbol
  `:fetch`. Recorded as `docs/design/ideas/bulk-best-bid-ask-fetch.md` and deferred at the
  time because the vendor's document does not say what a batched call does when one
  symbol in it is bad, and `PollingFeed`'s `:fetch_all` path had no refusal handling —
  `dp_exchange_core` has since closed the second gap, and this change closes the first by
  not needing to guess: see the idea doc and `Feed`'s own moduledoc ("This does not
  guess") for the full reasoning.

  A `results` array shorter than what was asked for is published as-is — the venue not
  answering for a symbol on one request is silence, not a statement that the symbol does
  not exist, and turning it into a permanent refusal is the exact defect
  DpCryptoManagement issue #25 already fixed on the single-symbol path. A batch that is
  refused outright (400/401/403/404) falls back to one signed request per symbol, for
  that cycle only: the offending symbol is identified and reported through `on_refusal`
  (once, the correct refusal contract), and every symbol that answers fine still
  publishes in the SAME cycle rather than waiting behind the bad one. No single bad
  symbol can deny the feed permanently; the worst case is one degraded cycle — back to
  86 requests — for as long as the refused symbol stays in scope.

### Documentation

- **`capabilities/0`'s `measured_against` now says what would settle its unprobed rate
  ceilings, not just that they are unprobed.** Family-wide sweep for the constant class
  behind `dp_exchange_coinbase`'s `@pairs_per_socket` incident: a venue fact carried
  unverified into a place a verified one belongs. `public_ceiling`/`authenticated_ceiling`
  (`limit: 10, per_ms: 1_000`) were already honestly flagged "ceilings NOT probed" and no
  number changed — Robinhood's documentation (`docs/reference/robinhood/endpoint-
  inventory.md`) publishes no rate-limit figures and every endpoint is signed, so nothing
  here can be ramped anonymously from this repository. Added the probe that would settle
  it: a credentialed consumer deliberately ramping request rate against one read endpoint
  and recording the first `429`, by hand. Price/quantity increments are read per-pair
  from the venue rather than hardcoded.

- **`Feed.@interval_ms` (30s) gained a comment distinguishing "matches the platform's
  cadence" from "derived from the venue's rate ceiling" — no behaviour change.** A closer
  read of the sweep above found this one worth a second pass: the prior comment justified
  the interval by the host platform's own convention, without saying whether that
  happened to respect `public_ceiling`/`authenticated_ceiling` above or was chosen
  independently of them. It is the latter — `PollingFeed` spreads each tick's fetches
  evenly across `interval_ms`, so at the ~86-symbol catalogue this package inherited this
  cadence produces roughly 2.9 req/s, comfortably under the declared (and itself
  unverified) 10 req/s ceiling, but that headroom was never stated and is a coincidence
  of the two numbers rather than one derived from the other. Said so in place.

- **`market_status/1` gained a stated reason for its `{:ok, :open}` answer — no behaviour
  change.** `dp_exchange_core` 0.1.66's widened assertion 17 flagged this callback for
  answering `{:ok, _}` with no credential on a `credential_benefit: :required` venue,
  identically to `dp_exchange_webull`'s. Unlike Webull's, this venue's answer was already
  correct: `asset_classes/0` is `[:crypto]`, this package's only asset class here, and
  crypto has no exchange-mandated trading session for the literal to lie about. It was an
  undocumented bare literal rather than an evidenced decision, though, and "defensible"
  is not "recorded".

  Now documented in `DpExchange.Robinhood.market_status/1`'s own doc: why the answer is
  correct without a venue call (checked against the vendor's own documentation —
  `docs/reference/robinhood/endpoint-inventory.md` records that all 9 of Robinhood's
  documented operations are implemented here and none is a market-status or
  trading-calendar call, so there is nothing to fetch even if this answer needed one),
  and what would make it wrong: this package ever serving a second asset class here, or
  a genuine trading suspension this package has no endpoint to observe (a different
  question from the one this callback answers, and one it does not claim to cover).
  `docs/reference/robinhood/negative-claims.md` records the same check.

  Resolved in `dp_exchange_core` by a narrow addition to assertion 17's credential gate
  rather than here: the gate now also skips `market_status/1` when a venue's own
  `asset_classes/0` is exactly `[:crypto]`, grounded in the callback's own contract doc
  ("crypto venues answer `:open`") — not a blanket exemption, since `dp_exchange_schwab`
  (not crypto-only) stays gated on the identical callback. Regression tests added in
  `robinhood_test.exs` (`describe "market_status/1"`) pin both the answer and the
  crypto-only condition the exemption relies on.

### Fixed

- **A crash of `Feed` printed the Ed25519 `private_key` seed — and the `api_key` — in
  cleartext, in OTP's own crash report.** `Auth.headers/5`'s own moduledoc says this
  package "signs one request, and keeps nothing", which is true of the signing call
  itself, but `Feed` keeps a copy of `state.credentials` for its whole lifetime anyway:
  `start_poller/1` closes over it to build the `fetch` callback `Core.PollingFeed` calls
  on every tick, and a crash-restart needs the original value to rebuild that closure.
  OTP's default crash report prints a `GenServer`'s state in full on termination, and a
  plain map field prints every key including the raw key material — verified by
  crashing an equivalent process holding `%{api_key: "...", private_key: "..."}` as a
  bare state field and reading the resulting log line back.
  `Process.flag(:sensitive, true)` was tried as an alternative and does not help: the
  same crash, with the flag set, printed the same cleartext state. Now `Feed` wraps the
  pair in `DpExchange.Robinhood.Credentials`, a struct whose `Inspect` is derived with
  `except:` naming both fields, at the point credentials enter state. Nothing
  downstream changes: a struct is a map, so `Auth.headers/5`'s
  `%{api_key: k, private_key: p}` pattern still binds the real values inside the one
  function that has to sign with them. Re-verified against a real crash of the new
  shape: the log line now reads `credentials: #DpExchange.Robinhood.Credentials<...>`.

- **A crashed poller took the whole `Feed` down with it, silently discarding every
  symbol added after boot.** `PollingFeed.start_link/1` runs inside `Feed`'s own
  `init/1`, which links the poller to `Feed` the way `start_link` always does. `Feed`
  never called `Process.flag(:trap_exit, true)`, so an abnormal poller exit sent an
  untrappable `EXIT` signal along that link and crashed `Feed` too — restarted by
  `DpExchange.Robinhood.Supervisor` from the *static* `opts` it was given at
  tree-start, which never carry a consumer's later `update_symbols/2` calls or
  `subscribe_notices/1` registrations. Found by a 2026-09-07 supervision audit —
  proven by linking a real process into a running `Feed` and killing it with
  `Process.exit(pid, :kill)` (not `:normal`, which a non-trapping process ignores).

  `Feed` now traps exits and tracks its own `symbols` set (updated on every
  `update_symbols/2` call, since the static start `opts` alone are not enough to
  rebuild from), so a crashed poller restarts with the symbols this feed actually had
  rather than the ones it started with. `coverage/1` and `coverage_by_kind/1`
  correctly read empty immediately after the crash (the fresh poller starts with
  nothing delivered) rather than a stale `:internal_poll`, and a `:link_down`
  `Core.Notice` reports the crash — previously silent.

- **BREAKING: `supported_order_types` was `[]` while `place_order/3` was `:experimental`
  and `Rest.order_config/2` built four real order types** — market, limit, stop and
  stop-limit, from `AddOrderV2`'s own `market_order_config`, `limit_order_config`,
  `stop_loss_order_config` and `stop_limit_order_config`. `Capabilities.new/1` validates
  the *contents* of this list but never that a venue with an active `place_order/3`
  declared anything, so the empty list passed every check. Now
  `[:market, :limit, :stop, :stop_limit]`. Found by a cross-package audit;
  `dp_exchange_coinbase` defaulted the same field the same way for the same reason.

  Declaring `:stop` — the shared contract's atom, not this venue's own `:stop_loss` —
  surfaced two bugs in the code that had to accept it:

  - `Rest.order_config/2` only matched `:stop_loss`/`"stop_loss"`, so a caller passing the
    atom this package's own new declaration names was refused with
    `{:unsupported_order_type, :stop}` on a venue that serves the type. Now accepts `:stop`
    too, alongside the venue's own spelling — `dp_exchange_webull` already maps `:stop ->
    "STOP_LOSS"` the same way.
  - **The wire's `"type"` field and the `"#{type}_order_config"` key were built by
    interpolating the caller's raw atom**, not the venue's own spelling. A caller passing
    `:stop` therefore produced `"stop_order_config"`, a key the venue does not recognise —
    the order shipped with `type: "stop"` and no config object the venue could read at all,
    rather than being refused where the mistake could be seen. `wire_order_type/1` now maps
    `:stop -> "stop_loss"` explicitly for both the `type` field and the config key; every
    other type's wire spelling is unchanged.

- **`child_spec/1` did not declare `type: :supervisor`, so OTP defaulted it to `:worker`**
  — which also defaults `:shutdown` to `5_000`ms instead of `:infinity`. A consumer
  terminating this child gave the whole nested tree (feed, rate limiter, and everything
  under them) only five seconds to shut down gracefully before `:kill`, rather than
  letting it unwind on its own terms. Invisible to any single-package review — nothing
  crashes, no test fails — and found only by diffing `child_spec/1` across all five venue
  packages against each other; `dp_exchange_schwab` was the only one that already declared
  it.

- **`authenticated_streamable` was `[]` on a venue where every call is signed, including
  the quotes.** It reads as "no credential is needed to stream `:top_of_book`", which is
  false here — there is no anonymous surface at all. `Capabilities.new/1` enforces
  `authenticated_streamable` as a **subset** of `streamable` (which of the streamed kinds
  needs a credential), not a superset naming extra kinds a credential unlocks —
  `usage-rules/feeds.md` in `dp_exchange_core` currently states the direction the wrong
  way round, worth flagging upstream. Now `[:top_of_book]`, matching the one kind this
  venue streams. Found by a cross-package audit; `dp_exchange_webull` carried the
  identical `[]` for the identical reason.

### Removed

- **`SymbolFormat.mapping/0` — dead code, and a breaking change if anything outside this
  package called it.** Found by Core's new "16. internal wiring" conformance assertion
  (`DpExchange.Core.UnwiredCheck`), which reads the real `:xref` call graph restricted to
  this package's own `lib/` — a test calling a function does not count as wiring it, which
  is deliberate: it is the same shape as `rate_limit_blocking` never being set by its
  caller (issue #16), the defect the assertion exists to catch family-wide. `mapping/0`
  had no caller anywhere in `lib/`: `to_canonical_symbol/1` and `to_exchange_symbol/1`
  read the `@mapping` module attribute directly, `quotes/0` reads `@mapping.quotes`
  directly, and `Core.AdapterContract`'s conformance suite — despite this function's own
  doc claiming it exists "so the conformance suite can drive `CanonicalPair` with it" —
  never calls `.mapping()` on a venue's `SymbolFormat` module; it only ever calls
  `to_canonical_symbol/1` and `to_exchange_symbol/1`. Core's own reference pattern in
  `usage-rules/symbols.md` does not expose a `mapping/0` either. A vestigial `def`-exposed
  getter over a module attribute the real code never reads through it.

### Fixed

- **`FeedTest`'s notice-registry tests raced under load and failed intermittently on
  certain random seeds** — five `assert_receive` calls waited only 500ms for a
  `%Notice{kind: :coverage_change, severity: :warning}` that a 40ms-interval
  `Core.PollingFeed` normally delivers well inside that window, but the margin was too
  tight once this suite ran alongside its siblings under `async: true` with `max_cases:
  20`. Widened to 2,000ms — the assertions still return as soon as the message arrives, so
  this costs nothing on the passing path. Found by a cross-package audit running the full
  suite on multiple explicit seeds, which this family's CI does not do by default.

- **`Auth.headers/5` recomputed the signed payload with its own second copy of the
  concatenation `payload/5` already implements, rather than calling `payload/5`.** Also
  found by the "16. internal wiring" assertion: `payload/5` had no caller in `lib/`, only
  in `auth_test.exs`. The two copies agreed byte-for-byte — confirmed both against each
  other (the test at `auth_test.exs:52` already verified a signature produced by
  `headers/5` against a payload reconstructed by `payload/5`) and against the vendor's own
  documentation, `docs.robinhood.com/crypto/trading/` → Authentication → Headers and
  Signature, fetched live 2026-09-06: `message = f"{api_key}{current_timestamp}{path}
  {method}{body}"`, method uppercase, path including the query string, and the reference
  implementation Robinhood links from that page passes `body=""` for a bodyless request —
  the same empty-string-in-the-concatenation this package always did, not the literal
  omission the page's own prose says in passing (concatenating `""` and omitting it
  produce the identical string, so there was never a behavioural difference either way).
  So this was **not** the "two implementations disagree" defect the internal-wiring check
  exists to catch on a signing path — a signature-correctness bug — but the hand-kept
  duplicate was still a landmine waiting for the day the two drifted. `headers/5` now
  builds its signed string by calling `payload/5`, so there is exactly one implementation
  of the venue's signature ordering, and it is the one both the header path and the test
  suite exercise. No change to any wire behaviour — every existing signature-shape test
  passes unchanged.

- **`get_top_of_book/2` decoded v1's field names against the v2 endpoint this package
  actually calls, and every real poll silently returned `bid: nil, ask: nil` — the venue's
  entire quoted-price surface, and the whole data path behind `subscribe/2`.** Found during
  a bug audit, 2026-09-06, and confirmed against the vendor's own OpenAPI document at
  `docs.robinhood.com/crypto/trading/`, fetched live the same day: v1's `best_bid_ask`
  (schema `BidAskPrice`) publishes `bid_inclusive_of_sell_spread` and
  `ask_inclusive_of_buy_spread`; **v2's `best_bid_ask` (schema `V2BestBidAsk`, what
  `Rest.get_top_of_book/3` has always called) is a different, three-field schema:
  `symbol`, `bid`, `ask`.** `row["bid_inclusive_of_sell_spread"]` is never present on a v2
  row, so `decimal/1` correctly returned `nil` for it, every time — a `200 OK` with a
  well-formed, plausible-looking `TopOfBook` struct on every poll, which is exactly why
  nothing caught it: `Core.PollingFeed` counts any `{:ok, event}` as a delivery regardless
  of which fields are `nil`, so this never tripped the "delivering nothing" escalation, and
  every existing test matched the delivered struct only by `symbol`, never by `bid`/`ask`.

  Now reads `row["bid"]` / `row["ask"]`. `venue_time` stays `nil` for this endpoint — not a
  parse failure, but the honest answer to a `timestamp` field v2 never sends at all (v1's
  did). Every test fixture across `rest_test.exs`, `feed_test.exs` and `trading_test.exs`
  that built a v1-shaped `best_bid_ask` body against the v2 path is rewritten to the real
  v2 shape, and the delivery tests now assert actual `bid`/`ask` values rather than only the
  struct's `symbol` — the exact gap that let this ship. This is the same defect class as
  the wrong `time_in_force` field fixed earlier (a venue-schema mismatch invisible to tests
  because the fixtures encoded the same wrong assumption as the code), on the venue's most
  load-bearing endpoint.

  **Affected published versions: `0.1.11` through `0.1.17` inclusive.** The v1→v2 URL
  switch landed in `ea25ffb`, the commit immediately before the `0.1.11` release, and the
  decoder was never moved with it. A consumer that polled `top_of_book` on any of those
  versions received a `TopOfBook` whose `bid`, `ask` and `venue_time` were all `nil` — so
  **any stored history written from this venue over that range holds no prices and cannot
  be repaired from the package side.** It is stated here rather than only in the fix
  description because a consumer streaming this into a time-series store has bad rows
  already written, and nothing in an upgrade tells them which ones.


- **`cancel_order/3` discarded the venue's real response and always returned a fabricated
  `status: :open`, regardless of what the venue actually said.** Confirmed against the
  vendor's own OpenAPI document, 2026-09-06: v1's cancel endpoint
  (`POST /api/v1/.../cancel/`) really does answer with a bare `text/plain` acknowledgement
  and no order data, which is what the discarded-body behaviour was originally correct for.
  **v2's cancel endpoint — the one this module calls — is different: `200` returns
  `application/json` against `$ref: V2CryptoOrder`, the identical schema `get_order/3`
  reads.** A cancel that lands returns `state: "canceled"`; one that loses a race to a fill
  returns the fill's own state. Hardcoding `:open` was silently wrong for either outcome
  the moment the v1→v2 migration happened. `cancel_order/3` now decodes the response with
  `to_order/1`, exactly like `get_order/3` and `place_order/3`. `Fake.cancel_order/3` moves
  from `:open` to `:cancelled` to match — the real venue's ordinary case for a call that
  succeeds — and both facade tests and the fake-injection suite are updated.

- **`Fake.quantization/1` could not be called the way the real facade's
  `quantization/2` is, and never checked credentials at all.** Every other real,
  successful-path function on this venue's `Fake` (`get_top_of_book/2`, `get_symbols/1`,
  `list_instruments/1`) gates on `authenticated/1`, matching the real venue signing every
  call. `quantization` did not: it took no `opts` parameter at all, so a caller reaching
  it the way production code reaches `DpExchange.Robinhood.quantization/2` — with
  `credentials:` in `opts` — got `UndefinedFunctionError`, and a caller invoking arity 1
  got an unconditional success no credentials could have produced against the real venue.
  Both are the "differently capable" defect `usage-rules/testing.md` warns about. Now
  `quantization/2` (opts defaulting to `[]`, so the old arity-1 call still works),
  authenticated the same way its siblings are.

- **`Fake` was differently capable than the real facade in six more ways, found by a
  documentation-accuracy sweep on 2026-09-06 that deliberately touched no code first.**
  All six are the same class as `quantization/1` above — a fake more, or differently,
  capable than the venue it stands in for — and **each is a breaking change to a
  consumer's existing test if that test pinned the old, wrong behaviour.**

  - **`Fake.get_balances/2`, `get_accounts/2`, `place_order/3`, `cancel_order/3`,
    `get_order/3` and `get_orders/2` never checked their `credentials` argument at all** —
    `%{}`, `nil`, or any other value answered success as long as the account number
    (where one is required) was present. This venue signs every request with no anonymous
    endpoint, including these; only `get_top_of_book/2`, `get_symbols/1`,
    `list_instruments/1` and `quantization/2` gated on it. All six now call the same
    `authenticated/1`/`authenticated_credentials/1` check the market-data functions
    already did, refusing with `{:error, {:missing_credentials, :robinhood}}` first
    (after the account-number check, for the four calls that need one — matching
    `Rest`'s own order of checks). **A consumer's existing test calling any of these six
    with placeholder or absent credentials, expecting success, now gets a refusal.**

  - **The credential refusal itself was the wrong shape: `{:refused, :missing_credentials}`
    where the real facade answers `{:error, {:missing_credentials, :robinhood}}`.** Both
    were tested side by side in `robinhood_test.exs` and never compared: the real venue's
    test asserted the `:error` tuple three lines above the fake's test asserting the
    `:refused` one, for the identical call. The two tags mean different things family-wide
    — `DpExchange.Core.Venue`'s own moduledoc: `:refused` is the venue's permanent word
    about a request it received; `:error` may be transient and is worth retrying. A missing
    local credential never reaches the venue, so it was never the venue's word about
    anything, and `Auth.headers/5` has always returned the `:error` shape. Now
    `authenticated/1` and the new `authenticated_credentials/1` both do too, on every
    function that checks either. **Breaking for a consumer's test matching the old
    `{:refused, :missing_credentials}` tuple literally.**

  - **`Fake.get_top_of_book/2` stamped `venue_time` with a fixed, non-`nil` datetime.**
    The real `Rest.get_top_of_book/3` always decodes `venue_time: nil` on this venue — v2's
    `best_bid_ask` schema has no `timestamp` property at all — so the fake was handing a
    consumer's freshness check a value the real venue can never produce: the exact
    "plausible value, wrong meaning" substitution this family exists to refuse. Now `nil`,
    always, matching the real path. `observed_at` keeps its fixed value; that one is a
    deliberate, documented testing convenience (freshness against a fixed clock is
    testable at all only because it does not move), not a claim about what the venue
    sends.

  - **`Fake.subscribe/2` honoured `opts[:to]`, which the real
    `c:DpExchange.Core.Venue.subscribe/2` has no notion of at all** — the real facade's
    `subscribe/2` delivers to whichever process
    this venue's feed was supervised with, fixed at boot, and silently ignores any `:to`
    passed to it (only `subscribe_notices/2`'s own registry reads that key). A consumer's
    tier-1 test redirecting delivery with `to:` passed tests behaviour the real venue does
    not have. Now always delivers to the calling process, `opts[:to]` or not.

  - **`Fake.subscribe_notices/1` answered a bare `:ok` unconditionally and was never wired
    through `FakeInjection`, unlike every other real-success-path function** — this
    module's own moduledoc already claimed the wiring ("every function below that has a
    real success path... checks `FakeInjection.next_outcome/1` or `/2` first"), so the
    code contradicted its own documentation. The real facade answers
    `{:error, :feed_not_started}` when its feed is not running, and nothing on the fake
    side could ever produce that shape for a consumer to test against. Routed through
    `with_injection/2` now — `FakeInjection.fail_always(:robinhood, {:error,
    :feed_not_started})` or `queue_failures/2,3` reaches it exactly as they reach
    `get_symbols/1` or `market_status/1`; with nothing queued it still answers `:ok`.

  Fixed in `lib/dp_exchange/robinhood/fake.ex`. Regression tests pinning all six live in
  `robinhood_test.exs` and `fake_injection_test.exs`.

### Documentation

- **A documentation-only sweep for claims the code contradicts, 2026-09-06.** Nine false
  claims, none of which changes behaviour:
  - **`README.md`'s usage example did not work.** `get_top_of_book("BTCUSD", …)` and
    `subscribe(["BTCUSD"])` used a separatorless symbol, and canonical form here is
    `BASE-QUOTE`. `CanonicalPair.to_exchange/2` on a `sep: "-"` mapping splits the
    canonical string on `-` and finds none, so `"BTCUSD"` goes to the venue as `"BTCUSD-"`
    — a malformed symbol, not a working call. Both examples now read `"BTC-USD"`.
  - **`README.md` claimed the conformance suite passes "against Robinhood's live public
    endpoints."** There are none: every endpoint on this venue requires a credential, which
    is exactly why `docs/reference/robinhood/endpoint-inventory.md` records that *"no
    tier-2 test exists here."* `CLAUDE.md`, `test_helper.exs` and `.env.sample` carried
    the same claim in three more shapes, including a `mix test --include tier2` command
    for a tag nothing in `test/` sets.
  - **`.env.sample` described a different venue.** It named Gemini's OAuth flow, a "WEBULL
    App Key", and a `DpExchange.Gemini.get_price(…, environment: :sandbox)` example — and
    said "every endpoint that would need [a credential] is declared `:unsupported`", which
    is the opposite of this venue, where every implemented endpoint needs one.
  - **`usage-rules.md` listed `volume` on a quote as "always `nil`."** This package never
    returns a `Core.Types.Quote` at all since `get_price/2` became `:unsupported`. The row
    now names what a caller does receive: `bid_size` / `ask_size` on a `TopOfBook`, always
    `nil` because `best_bid_ask` publishes no size.
  - **`usage-rules.md` said `venue_time` is `nil` "when the venue's row has no readable
    timestamp,"** implying it is sometimes present. `V2BestBidAsk` has no `timestamp`
    property at all, so it is `nil` on every book.
  - **`Feed`'s moduledoc said a "direct one-off `get_price/2` call" goes through `Rest`'s
    forwarded-options allowlist.** `get_price/2` returns `{:error, :not_supported}` at the
    facade and never reaches `Rest`; the one-off call that does is `get_top_of_book/2`.
  - **`Rest.get_estimated_price/5`'s doc called it "a different number from `get_price/3`'s
    last trade."** There is no last trade on this venue and no `get_price/3` anywhere —
    `usage-rules.md` already said "two prices … there is no third," and the facade's own
    `get_estimated_price/5` doc still said "third." Both corrected.
  - **Wrong arities on six real cross-references.** `Rest`'s docs called its own
    `get_symbols/2` and `list_instruments/2` "`/1`" (the facade's arity), the facade called
    its own `get_symbols/1` "`/2`" (`Rest`'s arity), and the `{:get_price, 2}` entry in
    `@venue_does_not_serve` said `get_price/3`.
  - **`config/*.exs` and `docs/design/README.md` named the wrong package** —
    `:dp_exchange_gemini` and `dp_exchange_core` — and `runtime.exs` called this a
    "contract library" that "opens no sockets" whose seam `:rate_limit_module` it reads;
    that key is read by `dp_exchange_core` under its own app name.
  - **`README.md` told a consumer to pin `~> 0.1.0`** while `mix.exs` is at `0.2.1` — a
    constraint that cannot resolve the current package. Now `~> 0.2.0`, in both the
    banner and the `deps` snippet.
  - **`.gitignore` ignored `dp_exchange_coinbase-*.tar`** in this repo, so a built Hex
    tarball here was not ignored at all. Corrected to this package's own name.

- **`time_in_force` is not symmetric between placing an order and reading it back, and
  several comments and tests claimed it was.** Confirmed against the vendor's own OpenAPI
  document, 2026-09-06: on the REQUEST side, `AddOrderV2.limit_order_config`,
  `.stop_loss_order_config` and `.stop_limit_order_config` all carry `time_in_force` — true,
  and what the request-building code already did correctly. On the RESPONSE side,
  `OrderResponse.limit_order_config` has no `time_in_force` property at all; only
  `.stop_loss_order_config` and `.stop_limit_order_config` echo it back. A limit order's
  `time_in_force` is therefore knowable from the `place_order/3` call that set it, never
  from re-reading the order — `get_order/3` and `cancel_order/3` honestly decode `nil` for
  it, always, on a limit order, which the decoder already did correctly; only the comments
  and `usage-rules.md` claimed otherwise, and several tests exercised the decoder against a
  `limit_order_config` fixture carrying `time_in_force`, a shape the real venue never
  sends. Rewritten to use `stop_loss_order_config` / `stop_limit_order_config` for the
  decode-side tests, with a new test asserting the limit-order `nil` case directly.

- **This feed's own moduledoc said the venue "publishes no bulk-stats endpoint." That
  is not what the vendor's document says.** `best_bid_ask`'s `symbol` query parameter is
  documented as repeatable (`?symbol=BTC-USD&symbol=ETH-USD`, one signed request, one
  `results` array covering every symbol asked for) — confirmed 2026-09-06.
  `Core.PollingFeed`'s own moduledoc names Robinhood as the intended user of its
  `:fetch_all` mode for exactly this shape. Not adopted here yet: `:fetch_all` has no
  refusal path in `Core.PollingFeed` today, and the vendor's document does not say what a
  batched call does when one symbol in it is invalid — guessing wrong would turn one bad
  symbol into a feed-wide crash loop, worse than today's per-symbol design. Recorded as
  `docs/design/ideas/bulk-best-bid-ask-fetch.md` rather than implemented as a guess.

### Added

- **This feed now says out loud when it has delivered nothing, not only to a log a human
  has to go grepping for — DpCryptoManagement's issue #21, closed at the source.** Issue
  #21 was itself a wrong credential (ciphertext where a key belonged) making every fetch
  fail, every cycle, for a whole deployment, with the only trace `Core.PollingFeed`'s own
  `Logger.warning` — "has delivered NOTHING in 154 consecutive attempts" — a sentence
  nobody was watching for at the time. That earlier fix (below, `get_price/2` →
  `:unsupported`) closed the specific cause; it did nothing about the reporting gap, which
  is a defect on its own: any future outage of this feed, for any reason at all, would have
  been exactly as invisible.

  `dp_exchange_core` 0.1.50 closes the reporting gap in the contract itself:
  `PollingFeed.start_link/1` gained an `:on_notice` option, called with a
  `%Core.Notice{kind: :coverage_change}` the instant the feed crosses INTO
  delivering-nothing (`severity: :warning`) and a second time the instant it crosses back
  OUT (`severity: :info`, message naming how many consecutive failures preceded recovery).
  It fires **once per transition**, never once per failed tick and never once per sweep
  while an outage continues — an 86-symbol feed retrying every symbol every cycle does not
  turn one outage into a notice storm. `:on_notice` defaults to a no-op, so the option
  existing upstream was not itself a fix; a venue has to wire it.

  This package now does: `Feed.start_link/1` passes
  `on_notice: fn notice -> send(parent, {:dp_exchange, :robinhood, notice}) end`,
  the same shape and the same destination as the existing `on_refusal` wiring right next to
  it. The dependency floor moves to `~> 0.1.50` so this cannot compile against a Core that
  lacks the option. **Correction, below:** this entry originally said the fixed
  `subscriber:` was the whole integration and that `subscribe_notices/1` was staying a
  documented no-op "for exactly that reason" — that reasoning did not survive a closer
  look at what a caller of `subscribe_notices/1` actually got, which was nothing, ever,
  from a different pid than the one named at boot. See the entry below, same day.

  Three new tests in `feed_test.exs` prove the wiring end to end against a real `Feed`
  process and a forced-failing `plug:`, not against `PollingFeed` in isolation (its own
  latching logic is `dp_exchange_core`'s to cover): a single failed fetch on this venue's
  one-symbol-per-request feed already crosses the threshold, so the warning notice is
  deterministic on the very first tick; repeated failures across several more ticks do not
  produce a second notice; and a plug that fails twice then succeeds produces exactly one
  `severity: :info` "has resumed delivering after 2 consecutive failures" notice afterward.
  `retry_attempts: 0` is set in these tests specifically — `HttpClient`'s default retry
  backoff (up to ~3s per failed attempt) would otherwise make the notice arrive well after
  a bounded `assert_receive`, for a reason having nothing to do with the behaviour under
  test.

- **`subscribe_notices/1` registered a caller and threw the registration away — a
  same-day defect in the `on_notice` wiring above, not a separate incident.** The facade
  answered `:ok` unconditionally and never touched the feed at all: a consumer calling
  `DpExchange.Robinhood.subscribe_notices(to: monitoring_pid)` got `:ok` back and then
  nothing, ever, because the only pid the feed ever sent a `Core.Notice` to was the fixed
  `:subscriber` named at `start_link/1`. That distinction matters more now that a real
  notice — the coverage-outage pair above — actually travels this path: a monitoring
  process kept separate from the data-consuming one, which is an ordinary shape for a
  consumer to choose, silently received none of it.

  `DpExchange.Robinhood.Feed` gained a genuine `notice_subscribers` registry — the same
  shape `dp_exchange_schwab`'s own `Feed` already uses for its Streamer and
  fallback-poll notices — rather than declaring the single-fixed-subscriber design
  permanent. `Core.PollingFeed` was not changed and was not fought: it still injects
  exactly one `sink`, one `on_refusal` and one `on_notice` function, by design (see its
  own moduledoc on why that shape is deliberate); the fan-out that turns "one recipient"
  into "a set of recipients" lives one layer up, in this module, which is the layer that
  actually knows who is registered. Doing that required turning `Feed` into a `GenServer`
  in its own right — it used to simply *be* the `PollingFeed` process, registered under
  this module's name, with nowhere of its own to keep a set. `PollingFeed` now runs as an
  unnamed child that `Feed` holds a reference to, the same relationship Schwab's own
  `Feed` already has with its Streamer and fallback poll.

  `DpExchange.Robinhood.subscribe_notices/1` now calls through to that registry and
  answers `{:error, :feed_not_started}` when the feed is not running, matching
  `subscribe/2` and `update_symbols/2` rather than the blanket `:ok` it answered before
  regardless of whether anything was listening. Registration is additive: the fixed
  `:subscriber` from `start_link/1` keeps receiving notices exactly as before, so an
  existing consumer that never calls `subscribe_notices/1` sees no change.

  A second, smaller fix rode along: `send/2` to an unregistered atom raises, so a
  `to:` given as a registered name that later died would have crashed this feed on its
  next notice. `fan_out/2` resolves every recipient — the fixed subscriber included —
  before sending, and skips one that no longer resolves, the same fix already shipped in
  `dp_exchange_schwab` and `dp_exchange_coinbase` for the identical shape
  (DpCryptoManagement issue #15).

  A new test in `robinhood_test.exs` registers a subscriber through the facade call
  itself, not by passing `:subscriber` to `Feed.start_link/1` directly, drives the feed
  into the same delivering-nothing state the `on_notice` tests above use, and asserts the
  notice actually reaches that facade-registered pid — the exact call the false `:ok`
  used to accept and discard.

- **`coverage_by_kind/1` implemented — `dp_exchange_core` 0.1.48's optional callback,
  wired for family-wide consumer tooling even though this venue cannot reproduce the
  defect the callback exists to catch.** `coverage/1` reports what is observed arriving,
  truthfully, but collapses every kind of payload into one boolean — on a venue streaming
  several kinds behind one subscription, that hid a dark channel behind a healthy one for
  days (Coinbase's `level2`-vs-`ticker` incident, `dp_exchange_core`'s
  `Venue.coverage_by_kind/1` moduledoc has the full writeup). Robinhood streams exactly one
  kind, `:top_of_book`, delivered by poll — `Feed`'s fetcher is `Rest.get_top_of_book/3`,
  which returns exclusively `Core.Types.TopOfBook.t()`, never `Core.Types.Quote.t()`,
  because this venue has no last-trade endpoint at all. So the honest, structurally-derived
  answer is a single-key map, `%{top_of_book: coverage(opts)}` — not detecting a
  discrepancy that cannot occur here, but giving the family's tooling the same shape every
  venue answers. Wired on `Feed`, the facade and `Fake`; the dependency floor moves to
  `~> 0.1.48` so this cannot compile against a Core that lacks the callback. New tests
  assert a delivering symbol appears under `:top_of_book`, the union invariant against
  `coverage/1` holds, the reported kind is declared in `capabilities().streamable`, and the
  map carries exactly one key — and the conformance suite's assertion group 15 ("coverage
  by kind"), previously skipped for every venue that had not adopted the callback, now runs
  against this package and passes.

- **`list_instruments/1` is implemented — it was one query away, not a new endpoint.**
  `get_symbols/1` already walked every page of `trading_pairs` and discarded everything but
  `symbol`; `quantization/3` already read the richer fields off the same rows. This reuses
  the same walk and maps `asset_code`/`quote_code` straight to `Core.Instrument`'s `base`
  and `quote` — never parsed back out of the canonical symbol string, matching how
  `dp_exchange_coinbase` builds the same struct. Every row is `:spot`, the only instrument
  type this venue's trading-pairs endpoint lists. Moved out of `@not_ported`, whose comment
  had called this "reads only the symbols" — true of `get_symbols/1`, never a reason the
  richer fields couldn't be read too. `capabilities/0` now declares it `:experimental`
  instead of `:unsupported`.

### Fixed

- **An empty `trading_pairs`/`best_bid_ask` page was read as the venue stating a symbol
  does not exist, and it is not that — DpCryptoManagement's issue #25, measured on the
  reporting consumer's own production node.** `first_result/1` turned any 200 response
  whose `results` array happened to be empty into `{:refused, :not_listed}`, and
  `Core.PollingFeed`'s own contract reports a refusal exactly once and never retries it —
  so a transient empty page, indistinguishable at the HTTP layer from "genuinely not
  listed," became a permanent catalog verdict. Measured: 83 refusals held on one
  deployment, 56 of them `{:refused, :not_listed}` for pairs that answer normally on the
  very next call — `BTC-USD`, `ETH-USD`, `LTC-USD`, `LINK-USD` and `DOGE-USD` among them.
  Clearing only those 56 took that consumer's collection scope from 5 pairs to 63, 62 of
  them fresh within 60 seconds. **92% of this venue's collection was suppressed by an
  inference the venue never made.**

  `first_result/1` now returns `{:error, :empty_result}` for an empty page — retryable,
  the same shape a 500 already produces — while `{:refused, :not_listed}` stays exactly
  where the venue actually says so: a 400/401/403/404 carrying a body, handled by
  `refusal/2` on the HTTP status rather than on the shape of a 200. The other 27 of the 83
  held refusals were genuine venue statements this way (`{:venue_error, 400, "Invalid
  symbol: ALGO-USD"}`) and are unaffected. `get_top_of_book/3` and `quantization/3`, the
  two callers, both change; `get_symbols/1`'s pagination walk never went through
  `first_result/1` and was never affected. New tests in `rest_test.exs`,
  `defensive_branches_test.exs` and `robinhood_test.exs` fail against the prior code and
  pass against this one, including one that runs `Feed` end to end against a
  perpetually-empty page and asserts no `{:refused, ...}` message ever reaches the
  subscriber.

### Documentation

- **`usage-rules.md`'s `time_in_force` section still taught the pre-C7 vocabulary after the
  code moved past it.** The `gfw`/`gfm` fix below extended `capabilities().supported_time_in_force`
  to all four of the vendor's documented values and updated `Rest`'s own moduledoc, but
  `usage-rules.md` — the file that actually ships inside the Hex tarball and is what a
  consuming agent reads — still said "this package supports `:gtc` and `:day`" and described
  `gfw`/`gfm` as decoding to `nil` for "a value this package has no atom for yet," which
  stopped being true the moment Core `0.1.45` landed. A consuming agent reading only this
  file would have believed two of the four vendor values it could actually place were
  unsupported. Rewritten to name all four and to carry the one-release `nil` history forward
  as what it now is — closed, not current.

  Audited `README.md` and `usage-rules.md` end to end against live execution rather than by
  eye: `capabilities().endpoints` confirms `get_price/2 => :unsupported` and every other
  maturity the docs claim; `subscribe/2`'s delivered struct was confirmed against
  `Feed`'s poll (`Rest.get_top_of_book/3` constructs `%Core.Types.TopOfBook{}`) and against
  `feed_test.exs`'s own `assert_receive`; and all four `time_in_force` values were round-tripped
  live through `place_order/3` and a decoding response, none dropped. The `get_price/2` /
  ask-fallback docs this audit was chartered to re-check (R1 in `dp_exchange_core`'s
  `2026-09-05_family-wide-defect-sweep.md`) were already correct — no stale `Quote`-delivery
  or ask-fallback text remained.

  Also found and fixed, unrelated to `time_in_force`: `README.md`'s own usage example called
  `subscribe(["BTCUSD"], to: self())`, but the real facade's `subscribe/2` reads no `:to`
  option at all — only `Fake.subscribe/2` (a test double) honours one. On the real venue the
  subscriber is fixed once, at supervision start, via `subscriber:` in the child spec
  (`usage-rules.md`'s own example already did this correctly). The README example ran
  without error but silently did not do what it implied — a `to:` a reader would reasonably
  expect to redirect delivery per call had no effect. Rewritten to match `usage-rules.md`'s
  pattern: `subscriber: self()` on the child spec, plain `subscribe(["BTCUSD"])` on the call.

### Fixed

- **`gfw` and `gfm` now round-trip too, closing the one gap left open by the entry below.**
  Those two of the vendor's four documented `time_in_force` values decoded to `nil` for a
  single release, because Core's vocabulary had no atom for "good for week" or "good for
  month". They were deliberately left as `nil` rather than invented locally or mapped to a
  nearest-match value — a wrong atom on a real order is worse than an absent one, and
  declaring support this package could not honour would have been the same untrue claim as
  the empty list it replaced, pointing the other way.

  `dp_exchange_core` 0.1.45 added `:gfw`/`:gfm`, so the gap is closed: all four values the
  vendor's enum documents now decode, and `capabilities/0` declares all four. The dependency
  floor moves to `~> 0.1.45` so this cannot compile against a Core that lacks them. A new
  test walks the vendor's whole enum and asserts each value both decodes to a real atom and
  appears in the declaration — so a future vendor addition with no Core atom fails a test
  rather than quietly becoming `nil` on a live order.

- **`time_in_force` is wired, both directions — it is a real vendor field this package
  wrongly claimed absent.** Confirmed against Robinhood's own OpenAPI schema:
  `AddOrderV2.limit_order_config`, `.stop_loss_order_config` and `.stop_limit_order_config`
  (the request side) and the matching `OrderResponse` config objects (the response side —
  what `GET`/`POST /api/v2/crypto/trading/orders/` actually return) all carry
  `time_in_force`, enum `["gtc", "gfd", "gfw", "gfm"]`. `to_order/1` hardcoded `nil` with a
  comment asserting the venue publishes none; `order_config/2` never built the key; and
  `capabilities/0` left `supported_time_in_force` at its empty default, hiding the gap a
  second time.

  `order_config/2` now accepts `opts[:time_in_force]` of `:gtc` or `:day` (Core's existing
  atom for the venue's `gfd`, "good for day") on `limit`, `stop_loss` and `stop_limit`
  orders — the three the vendor's schema carries the field on; `market_order_config` has no
  such field, so a market order never sends one. Anything this package cannot send is
  refused locally as `{:error, {:unsupported_time_in_force, tif}}` rather than silently
  dropped, which would have placed an order under an instruction the venue never received.
  `to_order/1` decodes the venue's `gtc`/`gfd` back to the same atoms; `gfw`/`gfm` decode to
  `nil` because Core's `time_in_force` vocabulary has no atom for either yet — Core is
  being extended with both in the same defect-sweep batch this fix belongs to, but this
  package cannot use them until that version reaches Hex (tracked in
  `dp_exchange_core`'s `docs/design/2026-09-05_family-wide-defect-sweep.md` §3).
  `capabilities/0` now declares `supported_time_in_force: [:gtc, :day]`.

  The `trading_test.exs` fixture that asserted `time_in_force == nil` under a comment
  encoding the same wrong assumption as the code was rewritten to the vendor's real
  response shape, and five regression tests were added against it.

- **v2's own fee fields were discarded — `to_order/1` hardcoded `fee: nil` on the exact
  endpoint this package calls v2 *in order to get fee data from*.** `V2CryptoOrder`
  (Robinhood's own schema for what the v2 order endpoints return) carries `fee_charged` and
  `estimated_fee_remaining`, both real numeric fields. `to_order/1` now decodes
  `fee: decimal(row["fee_charged"])`. `fee_currency` stays `nil` — the vendor's schema
  states no currency for the figure, and assuming the pair's quote asset would be this
  package's own convention standing in for the venue's word, which this family's
  fail-closed rule refuses. `estimated_fee_remaining` has no slot on `Types.Order` and is
  not decoded, with a comment saying why rather than inventing one.

  Also recorded, not fixed: `get_accounts/2` reads only the first page of
  `V2AccountsResponse`, which carries the same `next`/`previous` cursors `get_symbols/2`
  deliberately walks. Left un-walked as a documented decision in `Rest.get_accounts/2`'s
  own doc — one account per credential is this venue's common case, and walking would be
  complexity against a case never observed — rather than an undocumented inconsistency.

### Documentation

- **`usage-rules.md` and `README.md` no longer teach the exact behaviour that caused
  DpCryptoManagement's issue #21.** `usage-rules.md` said `subscribe/2` delivered
  `Core.Types.Quote` (it delivers `TopOfBook` and always has, since the `get_price/2`
  fix below), carried a `get_price/2` usage example that crashes against the current
  `{:error, :not_supported}` return, and had a whole "The price is the ask" section
  describing the ask-fallback that *caused* issue #21 as if it were current behaviour.
  `README.md` carried the same broken `get_price/2` example. Both are rewritten: `get_price/2`
  is documented as unsupported with the incident named directly — so a reader hits the
  explanation before re-filing #21 — `get_top_of_book/2` is documented as the real
  market-data call, and `subscribe/2` is documented as delivering `TopOfBook` over the
  internal REST poll. This file ships inside the Hex tarball and is what a consuming agent
  reads; per `dp_exchange_core`'s own `CLAUDE.md`, "it is not optional and it is not the
  README."

- **`usage-rules.md`'s "Timestamps come from the venue, or the call fails" section was
  wrong — a missing venue timestamp does not fail `get_top_of_book/2`, and per
  `Core.Types.TopOfBook`'s own contract it should not.** `Rest.top_of_book_time/1` already
  swallowed a missing or unparseable timestamp into `venue_time: nil`, which
  `rest_test.exs` already asserted; the doc was stale prose from before the `Quote` →
  `TopOfBook` migration, where `:timestamp` was a required field. No code changed; the
  section is rewritten to say what the code actually does and why that is correct.

### Added

- **`Fake` wired to `Core.FakeInjection` — DpCryptoManagement's issue #14, reference
  implementation for the family.** Every function with a real success path (not an
  unconditional `Venue.not_supported()`) now checks a queued or always-set outcome first:
  `get_price/2`, `get_top_of_book/2` and `quantization/1` support per-symbol targeting,
  and `get_symbols/1`, `get_balances/2`, `get_accounts/2`, `place_order/3`,
  `cancel_order/3`, `get_order/3`, `get_orders/2` and `market_status/1` support
  whole-call injection. `authenticated/1` also honours
  `FakeInjection.credentials_bypassed?/1`, letting a wiring-only test skip the
  venue-faithful `{:refused, :missing_credentials}` default without changing it for
  anyone who doesn't call `bypass_credentials/1`. `subscribe/2`, `unsubscribe/2` and
  `update_symbols/2` are deliberately not wired — each takes a symbol list in one call,
  which whole-call injection cannot express partial failure for.

- **`quantization/1` is implemented.** It had sat in `@not_ported` with a comment already
  half-answering the question DpCryptoManagement filed (issue #5 against
  `dp_exchange_core`): "`trading_pairs` publishes min/max order size and increments per
  pair" — true, and nothing read them. `get_symbols/1` extracts only `symbol` from each
  row and discards the rest.

  Verified against Robinhood's own OpenAPI schema before wiring anything: `V2TradingPair`
  carries `asset_increment`, `quote_increment`, `max_order_size` and `min_order_amount`.
  **`min_order_size` is absent from the schema**, despite different prose — beside
  `estimated_price` — naming it as if it existed. `quantization/1`'s `min_quantity` is
  `nil` rather than a guess built from `min_order_amount`, which is a cash minimum, not a
  units one.

### Fixed

- **`get_price/2` is now `:unsupported` — the ask-fallback removal earlier in this file
  left it permanently non-functional, and DpCryptoManagement's issue #21 is the live
  consequence: 154 consecutive failures, 0 successes, every poll cycle since boot.**
  `best_bid_ask` — the only quote-adjacent endpoint this venue serves — carries only
  `bid_inclusive_of_sell_spread` / `ask_inclusive_of_buy_spread`, never a trade price.
  Confirmed no last-trade endpoint exists anywhere on the venue's documented nine-operation
  surface (`docs/reference/robinhood/negative-claims.md`: "No public trade tape"), and
  that `estimated_price` is not a substitute — its own doc already said so ("Not a quote
  and not a fill"), and it needs a side and quantity picked for it, which is fabrication
  with extra steps. `quoted_price/1` required `row["price"]`, a field this response shape
  never carries, so removing the ask fallback (the correct call — see `Core.Types.Quote`'s
  own moduledoc, which now names this exact incident as why `Quote` carries no bid or ask
  at all) left nothing honest for it to ever return.

  `get_price/2` now returns `{:error, :not_supported}` unconditionally, moved into
  `venue_does_not_serve/0`. `Rest.get_price/3`, `quoted_price/1` and the now-unused
  `required_decimal/2` are removed rather than left dead. `capabilities().streamable`
  changes from `[:quotes]` to `[:top_of_book]` — `:top_of_book` was always a real,
  precedented `data_kind` (Gemini already declares it) and this venue's whole "streaming"
  was already a REST poll internally, so `Feed`'s poll now calls `get_top_of_book/3`
  instead of the broken `get_price/3` and delivers `Core.Types.TopOfBook` instead of
  `Core.Types.Quote` — live bid/ask keeps flowing, honestly labelled, rather than the
  venue's whole quote stream going dark to avoid re-fabricating a trade price. `Fake`
  updated to match on both counts.

- **`Feed` never actually reached blocking (`acquire/3`) rate limiting, despite its own
  moduledoc documenting exactly why it needs it — DpCryptoManagement's issue #16.**
  `:rate_limit_blocking` — the option `Core.HttpClient.check_rate_limits/1` reads to
  choose `acquire/3` over fail-fast `check/3` — was missing from both `Feed.start_link/1`'s
  and `Rest.request_opts/1`'s own forwarded-options allowlists, so no caller could ever
  turn it on: every poll fell through to `check/3` regardless, and the exact failure the
  moduledoc describes (87 of 87 symbols delivering dropping to 8 of 87 in one cycle)
  reproduced live. Both allowlists now include it; `Feed.start_link/1` also defaults it
  to `true` — a poll's whole reason to exist is this venue's rate limit, so a slower
  cycle rather than a missing price is the only correct default for it. `Rest`'s own
  allowlist does not default it, since a direct one-off `get_price/2` call goes through
  the same code and fail-fast may be exactly what that caller wants.

- **`Decimal.new/1` raised on a non-numeric price string — the same defect class filed
  against `dp_exchange_webull` as DpCryptoManagement's issue #3.** Auditing every copy of
  the raising pattern in this package found it here too, in `rest.ex`'s `decimal/1`. Fixed
  with `Decimal.parse/1`, requiring the whole string be consumed — the idiom already
  established elsewhere in this family (`chain_strike/1`, `ws_decode.ex`).

  The lenient fix alone would have introduced a second, quieter defect: a malformed
  required field silently becoming `nil` instead of raising, which `@enforce_keys` does
  not catch. `get_price/3` now refuses the quote instead
  (`{:error, {:invalid_decimal, :price, value}}`), rather than delivering a `Quote` with a
  fabricated-looking `nil` in the field this venue's own usage-rules call the whole point
  of the endpoint.

### Documentation

- **Every negative this package makes is audited** —
  `docs/reference/robinhood/negative-claims.md`, fifteen claims with the source and date
  behind each. Robinhood publishes five documentation pages in total and all five were read,
  which is what makes these negatives stronger than most: the corpus is small enough to
  exhaust.

  Fourteen hold. **One was wrong, and it is the interesting one**: `get_fees/2`,
  `get_transfers/2`, `get_trade_history/2` and `get_rate_limit_status/2` sat in the
  "not ported" list — the one that means *the venue serves this and we have not got to it.*
  The venue serves none of them. That mislabel points the opposite way to a false
  `:unsupported`: it invents work that cannot be done, and quietly implies an endpoint the
  vendor does not publish. They now sit in `venue_does_not_serve/0`.

- **`docs/reference/robinhood/endpoint-inventory.md` marks every operation implemented.**
  It had recorded the family's sharpest coverage gap — "this package cannot trade a venue
  that can be traded" — and that gap is closed: all nine documented operations ship, on v2.

- **`usage-rules.md` covers the v2 surface**: the account number v1 did not need, the three
  prices and which one accounts for size, the order-config key named after the order type,
  `client_order_id` as an idempotency key, why a cancellation returns an open order, and why
  `hold` is `nil`.

### Changed

- **Core dependency moves to `~> 0.1.36`**, and `place_orders/3` is declared **absent with
  the reason**: this venue places one order per request. A batch is one request the venue
  accepts or rejects as a unit, and a caller placing several here calls `place_order/3`
  several times and reconciles the outcomes itself.

### Changed

- **`convert/4` and `get_trade_volume/2` (Core 0.1.22) are declared unsupported.** The venue
  publishes neither a one-step conversion nor the two-step quote/commit pair, and no
  account-volume report. Summing fills here would be this package's arithmetic rather than
  the venue's ledger, which is the number its fee tiers actually come from.


- **Core 0.1.21's three new callbacks are declared, and none of them exists here.** Read
  from the venue's v2 reference, 2026-09-01: the crypto order surface is four calls —
  list, place, get, and cancel-one. There is no preview, no amend, no bulk cancel and no
  position-closing endpoint. `preview_replace/4`, `cancel_all_orders/2` and
  `close_position/3` return `not_supported`, and the enumeration behind that is in
  `docs/reference/robinhood/`.


### Fixed
- **An ask is no longer used as a trade price.** `get_price/3` read
  `price || ask_inclusive_of_buy_spread`, so a response carrying no traded price produced a
  quote whose `price` was the **ask** — a resting order, not an execution. Every value was
  real, so nothing looked wrong; only the meaning was. A response with no traded price now
  returns `{:error, :no_trade_price_in_response}`.

  **This is a behaviour change for any consumer that was receiving those quotes**: where a
  quote previously arrived carrying an ask, an error now arrives instead. That is the
  intended direction — a stop or a position value computed from an ask is wrong by the width
  of the spread, and worst exactly when the book is thin.

  The test suite had asserted the old behaviour as intended, including a test named *"the
  price is the ASK when the venue sends no separate price"*. It now asserts the opposite, and
  fixtures carry a traded price deliberately inside the spread and equal to neither side.

### Changed
- `get_symbols/1` calls **`/api/v2/crypto/trading/trading_pairs/`**. v2's response is the
  same `results` + `next` shape, so this is a path change only.
- `get_price/3` **stays on v1** deliberately. v2's `best_bid_ask` documents its response as
  `{"results": [{"symbol", "bid", "ask"}]}` — top of book and nothing more. It carries no
  traded price and no timestamp, both of which `Core.Types.Quote` enforces. Representing
  top-of-book is a contract question for Core, not a path swap, and v1 remains documented and
  current in the meantime.

### Added

- **The whole v2 surface** — accounts, holdings, estimated price, the four order calls, and
  the market-data pair migrated from v1.

  **This package could not trade a venue that can be traded.** `place_order/3` was declared
  `:unsupported` on a broker whose documentation publishes it — the sharpest single
  consequence of the coverage gap anywhere in this family, and it is closed.

  **`account_number` is a required query parameter in v2** on holdings, on the order list,
  on one order and on placing one, where v1 took none and answered for the credential's own
  account. A call without it is not a smaller answer, it is a rejection, so each refuses
  with `{:error, {:account_number_required, :robinhood}}` before a request is made —
  `get_accounts/2` is where the number comes from.

  **`estimated_price` moved from `marketdata` to `trading` between the versions**, and a
  package pointed at the old path gets a 404 that reads like an outage. It is the third
  price on this venue and the only one that accounts for size: not `get_price/2`'s last
  trade and not `get_top_of_book/2`'s top of book. Several quantities can go in one request,
  which is how a caller sees the slope rather than three points taken at three times.

  **`client_order_id` is generated when the caller does not supply one, and it is an
  idempotency key.** Re-sending the same one returns the original order rather than placing
  a second, so a retry of a request whose response was never seen should pass the same id —
  which is why `opts[:client_order_id]` exists.

  **An order's configuration goes under a key named after its own type** —
  `market_order_config`, `limit_order_config` and so on — and this package builds that key
  from the type rather than taking it from the caller: a config under the wrong key is
  silently ignored and the order is placed with none. A limit without a price, or a
  stop-limit without a stop, is refused **by field name** before the request.

  **`cancel_order/3` returns an order whose status is `:open`.** The venue acknowledges the
  request and reports no outcome, and telling a caller the order is gone invites a second
  order for the same exposure. `get_order/3` says whether the cancel took.

  **Holdings keep the total and the tradable amount apart** — the difference is a balance
  sitting in an open order — and `hold` is `nil` because the venue publishes no such figure.
  Subtracting would state a number it never did.

  A state this package does not recognise maps to `nil`, never the nearest: a caller
  branching on `:filled` must not be handed it for a word that merely looked close.

### Changed

- **`best_bid_ask` and `trading_pairs` moved to v2**, which is what D5 makes the surface.
  Both functions already existed and both were on v1, which is why their coverage boxes
  stayed open. A test now asserts that no `/api/v1/` path remains in the code: a path is the
  one thing in an HTTP call that cannot be verified by reading the response, and the v1 paths
  still work.

- **Core dependency moves to `~> 0.1.35`**, and twelve further callbacks are declared absent
  with the reason. **This is a crypto brokerage with no funding API**: the vendor's crypto
  trading documentation publishes nine endpoints and none of them is a payment method, a
  transfer, an allowlist, a network list or a transaction ledger — money reaches the account
  through the Robinhood application, which needs a person. Checked against all five of the
  vendor's documentation pages on 2026-09-01.


- **`get_trades/2`, `get_auction_imbalance/2` and `get_volume_profile/3` are declared
  unsupported.** Read from the venue's v2 reference, 2026-09-01: the crypto surface is best
  bid/ask, estimated price, accounts, holdings, orders and trading pairs — no tape. A crypto
  book trades continuously, so there is no opening or closing auction to have an imbalance
  in, and the venue publishes no volume-at-price split. Not "unimplemented": there is
  nothing to implement.

- First release. Quotes and the catalogue behind `DpExchange.Core.Venue`, with a feed.
  108 tests including Core's 28 conformance assertions, passing first run.
- First release. Quotes and the catalogue behind `DpExchange.Core.Venue`, with a feed.
  108 tests including Core's 28 conformance assertions, passing first run.
- **Ed25519 request signing**, verified by checking that a signature this package produces
  verifies under the key the venue's own seed format derives. The signed payload is
  `api_key <> timestamp <> path <> method <> body`, where `path` **includes the query
  string** — the easiest thing to get wrong, and it fails as an unhelpful 401.
- A private key that is not the base64 32-byte seed the venue issues is refused with
  `{:invalid_private_key, …}` rather than producing a signature the venue rejects silently.

### This venue has no streaming API, and that is the point
- `subscribe/2` is served by a REST poll through `Core.PollingFeed`. What a consumer
  receives is identical to a socket venue's; `coverage/1` reports `:internal_poll` so the
  difference is visible as **what is arriving**, never as **how**.
- Before the facade, that absence travelled upward: the collection layer kept a poll set
  and decided which venues were exempt, and an operations page described these pairs in
  terms of a socket the venue does not have — sending readers hunting a streaming fault
  that cannot exist.

### Declared honestly rather than left to be discovered
- **`credential_benefit: :required`** — every call is signed, quotes included.
- **`historical_timeframes: []`** — the venue publishes no candle endpoint at all. An empty
  list is the honest answer; a populated one with an `:unsupported` endpoint behind it
  would be a declaration disagreeing with itself.
- **No order book, no volume.** `volume` is `nil`, never `0`.
- `venue_does_not_serve/0` separates what the **venue** does not offer from what this
  package has not ported. Both answer `{:error, :not_supported}`, but only one of them
  might ever change.

### Fixed, relative to the adapter this replaces
- **A bar or quote with no venue timestamp now fails** rather than being stamped with the
  local clock. The prior decoder ended with `|| DateTime.utc_now()`, which is the **fourth**
  venue in this family found carrying that same substitution.
- **The catalogue walk cannot loop.** A cursor walk trusts the venue to stop saying "next";
  if it ever points at a page already fetched, the caller hung forever with no error while
  the venue took a signed request every few milliseconds. Now
  `{:error, {:pagination_loop, path}}`. Found because a test hung.
