# Changes in the contract

This file records the changes to the shared contract (SPEC.md and the conformance cases). Each change has its decision id and says if it is breaking. Breaking means: a runner or a host of version 0 must change its behavior.

## Version 1

### Core API

- D01, breaking. `CodeRunner::run()` takes `?RunInputs $inputs` as a fourth argument. `CodeMode\Contract::VERSION = 1`. Runner packages require `codemode/codemode: ^1.0`. One class per file; `src/Core.php` is removed.
- D31, breaking. `Limits` has no `maxSteps`. Each value must be an integer of 1 or more (`timeoutMs` 100 or more). `Limits::fromArray()` is new.
- D10, breaking. `RunResult::$noValue` is new.
- D02, breaking. `RunInputs` is new. `RunResult::$inputs` is new. Every round of a replay run sends the same inputs.
- D66, not breaking. Reserved `stats` keys `startMs`, `memoryPeakBytes`, `dynamicWorkers`. No money field.
- D43, breaking. `RunnerFault` enum and `RunnerUnavailable::$reason`, `::$toolCalls`.
- D26, breaking. `RunAborted` is new. The laravel/ai `RunStopped` is replaced by it.
- D51, breaking. `RunnerFactory` and `Closeable` interfaces are new.
- D08, not breaking. `SourceNormalizer`, `ToolNames`, `Signatures`, `ToolResult`, `Json` and `Profile` move into the core.
- D21, not breaking. `ToolDefinition` checks its name.

### Program and profile

- D04, breaking. The reference is `packages/codemode/reference/run-node.mjs` on node 26.13 with `TZ=UTC` and `LANG=en_US.UTF-8`. It does every rule that changes an outcome, the date and locale refusals included, so its outcome is `unsupported` where 13.7 or 13.9 refuse. A runner gives the reference outcome or `unsupported`. Conformance compares json with `===`. Time, memory and PHP-side expectations are written by hand.
- D05, breaking. Form 2 is an async arrow function or an anonymous async function expression with no parameters, after leading and trailing comments, `;` and one pair of parentheses are removed. A named function alone is form 1.
- D06, breaking. Strict mode on every runner.
- D11, breaking. Allow list `Profile::GLOBALS` and absent list `Profile::ABSENT_GLOBALS`. A name of `GLOBALS` that the engine lacks gets an `unsupported` accessor. An absent global ends the run with `unsupported`, also inside `typeof` and inside try. The case `no-network` now expects `unsupported`. Code from strings is `unsupported`; the global `Function` stays.
- D12, breaking. `limit` and `unsupported` end the run: no later tool call, no later log line, also when caught. A stack overflow stays catchable where the engine throws it.
- D13, not breaking. Labels are in the profile.
- D14, breaking. Intl.DateTimeFormat, the locale methods and `localeCompare` of printable ASCII text are in the profile, for 4 English locales. Other locales are `unsupported` everywhere. A V8 runner refuses, at run time, the option sets whose ICU text differs from node 26. A runner may answer on one host and give `unsupported` on another, never two values.
- D15, breaking. Date strings: a fixed set of accepted forms (with 1 to 9 fraction digits, `±HHmm`, RFC 2822). Other forms are `unsupported`.
- D16, breaking. Strings are UTF-16 on every runner.
- D19, breaking. Modules are `unsupported`.
- D03, not breaking. The time zone is UTC; `toString()` has the node zone name.

### Bridge and values

- D20, breaking. `tools` is frozen with a null prototype. An unknown or hidden name is a `TypeError` with the engine's text; the bridge is not called and the call is not counted. The host bridge must refuse unknown names.
- D22, breaking. A tool takes one plain object. Another argument is a `TypeError` with a fixed message.
- D23, breaking. Empty objects and list-keyed objects are `stdClass` in arguments and in `RunResult::$value`. Laravel bridges change them to arrays before a tool sees them.
- D24, breaking. Text tool results: only text that starts with `{` or `[` is decoded. `"1.10"` and `"42"` stay strings.
- D25, not breaking. A bridge Throwable that is not `ToolCallFailed` is thrown from `run()`. In laravel/ai a tool Throwable is `ToolCallFailed`, as for a direct call; only host code around the call gives a host fault, and the agent run goes on.
- D27, not breaking. Calls go to the bridge one at a time, in call order.
- D17, not breaking. A lone surrogate becomes U+FFFD at the host. The reference does the same, so it is compared.
- D18, breaking. Nesting depth is at most 500 levels.

### End of a run, errors, logs

- D28, breaking. A run ends when no call is in flight and the job queue is empty. Calls that are not awaited run, and their continuations run.
- D74, breaking. A top-level promise that nothing can settle ends the run at once with `runtime`.
- D29, breaking. An unhandled rejection fails the run.
- D10, breaking. A result that is not JSON is `runtime`.
- D30, breaking. Error message format: `Name: message` (`Name` alone for an empty message; `Error.isError` decides) or `Uncaught <JSON>`, no position, no advice, cut to 4096 bytes.
- D41, breaking. Log format: `NaN`, `[Function]`, `Name: message`, `String(v)` when JSON fails; five console methods, no prefix.
- D42, breaking. Logs are kept for a failed run.

### Limits and faults

- D32, breaking. One tool-call limit, default 50, with no fallback to the laravel/mcp catalog limit.
- D33, not breaking. Call `maxToolCalls + 1` is never sent; queued calls within the cap run. `toolCalls` counts every call passed to `ToolBridge::call()`, refused ones included.
- D34, breaking. `timeoutMs` starts at the program start, not at the runner start. The workerd and Cloudflare loaders send a `started` message.
- D35, not breaking. `run()` returns `limit` for a busy program within `timeoutMs + 1000` ms.
- D36, breaking. The output cap counts UTF-8 bytes of the result and the logs; the error message does not count. After the cap, the lines that fit stay.
- D37, not breaking. Memory past the cap is `limit`. Cloudflare rejects a value above 134217728 bytes.
- D38, breaking. Call depth: at least 1000 sync and 500 async. The process runner sends `maxStackBytes`.
- D39, not breaking. Every internal cap is `limit`.
- D40, not breaking. The host checks the source size.
- D44, breaking. A loss after the start is `limit` only when tied to this run's limit; else `RunnerUnavailable(lost)`.
- D45, breaking. One retry before the start. Cloudflare capacity is `RunnerUnavailable(capacity)`.

### Runners

- D52, not breaking. No state between runs. Cloudflare loads a new Worker per run. The sandbox has no kept lifetime.
- D64, breaking. The `bridge` setting takes `websocket` or `replay` only.
- D65, not breaking. The Cloudflare daily cap is counted in reserved blocks; the README states the overshoot bound and the measured cost of the check.
- D67, breaking. Protocol handshake: process protocol 2, loader `loader-4/harness-4`.
- D68, breaking. The process and sandbox runners use only the Rust engine. The `qjs` and Deno engines leave the runner.
- D73, not breaking. Harness integrity: the runner reads its outcome from state the program cannot reach.
- D75, breaking. Runner block keys: `driver`, `start_timeout_ms`, and `keep_connection` for workerd (default true) and Cloudflare (default false). `grace_ms`, `connect_timeout_ms`, `mode`, `engine`, `bwrap` and `lifetime` are removed; an unknown key is `misconfigured`.

### Host (Laravel packages)

- D48, breaking. New package `codemode/laravel` with the shared config, manager, facade, command, events, envelope, hints and description.
- D49, breaking. One file `config/codemode.php`, key `codemode`, env prefix `CODEMODE_`, top key `default`. Few env names. Blank env counts as unset: the manager replaces `''` from `Config::DEFAULTS` or removes the key.
- D50, not breaking. The manager checks the shared keys; the factory checks its own block. A bad value is `misconfigured`.
- D51, breaking. Drivers come from `extra.laravel.codemode-runners`, read per package from the `PackageManifest`. The five project drivers come from a fixed map and `class_exists()`, so `dont-discover` cannot remove them.
- D53, breaking. One command, `codemode:runners`; it skips drivers that are not installed unless `--all`. Setup scripts live in the runner packages under `vendor/bin`, `codemode-sandbox-image` included.
- D54, breaking. Event `ProgramExecuted` (with the source, the tool names and the keys that `null_as_absent` dropped) and `RunnerFailed`.
- D55, breaking. One envelope for both packages, with `toolCalls` and logs on every outcome, and the `unavailable`, `host` and `aborted` types. `result` is `RunResult::$json` as it is. The no-value note is part of the envelope.
- D46, not breaking. One text per runner fault reason; the host calls `report()`.
- D47, not breaking. No fallback runner.
- D56, not breaking. Hints for the model, on by default; they never change a value. New: a function that is defined and never called. The shape hint matches the QuickJS text.
- D57, breaking. `fixes.null_as_absent` is off by default. There is no TypeScript strip and no call of a function that the program never calls (open-weight fix 2a and 2b); a hint names it.
- D09, breaking. The host adds no implicit `return`. The setting is removed.
- D07, not breaking. The host removes one Markdown fence and corrects the line.
- D58, not breaking. The description has a hard byte budget and no "cheaper" line. In laravel/mcp it gives the program-name rule for tools found with search_tools.
- D59, breaking. laravel/mcp: the `CodeMode::class` key. execute_code covers only that list.
- D60, breaking. laravel/ai: `new CodeMode(tools: [...])` is the only shape. The middleware form, its options, `ProgrammaticAnthropicGateway` and the `~1.6.0` pin are removed.
- D69, breaking. Facade `Runner` with `extend`, `purge` and `fake`. The package fakes are removed.
- D70, breaking. No `now` or `seed` in config. The clock comes from `Carbon::now()`; a frozen Carbon clock also pins the seed to 1.
- D71, not breaking. `codemode.enabled` turns execute_code off without a deploy. In laravel/ai the `CodeMode` tool stays listed and answers that code mode is off.
- D72, breaking. Bridge checks before a tool runs: name, schema with JSON types, approval. A call that needs approval fails.

### Packages

- D61, not breaking. `php: ^8.2`, except laravel-ai (`^8.3`). Today only `json_validate()` (2 places) needs 8.3.
- D62, breaking. `codemode/laravel-mcp` and `codemode/laravel-ai` (`CodeMode\Ai\`) replace the `-codemode` names before v1.0.0. If Laravel adopts a package, only the Composer name changes.
- D63, not breaking. Tags v1.0.0; the engine is installed by a script with a checksum list; the sandbox image tag follows the package version and a script pulls or builds it; `codemode-workerd` checks the workerd version.

### Conformance cases

Changed: `unknown-tool`, `no-network`, `undefined-result-is-null`, `uncaught-tool-error`, `tool-call-cap`, `infinite-loop-hits-limit`. All cases compare json with `===`.

New: `pinned-clock`, `seeded-random`, `inputs-reported`, `utc-local-time`, `strict-mode`, `strict-mode-with`, `form-2-anonymous-async-function`, `form-2-leading-comment-and-parentheses`, `named-function-alone-is-form-1`, `form-2-with-parameter-is-form-1`, `explicit-null-has-value`, `non-json-result-is-runtime`, `absent-global-caught-still-fails`, `typeof-absent-global`, `globals-allow-list`, `function-constructor-unsupported`, `limit-not-catchable`, `labels`, `intl-en-utc`, `intl-zones`, `intl-other-locale-unsupported`, `date-parse-forms`, `date-parse-other-form-unsupported`, `utf16-strings`, `lone-surrogate-to-host`, `deep-value-limit`, `import-is-unsupported`, `hidden-tool`, `tools-null-prototype`, `non-object-arguments`, `empty-object-round-trip`, `list-keyed-object-round-trip`, `bridge-host-exception-propagates`, `bridge-abort-stops-run`, `promise-all-call-order`, `unawaited-call-runs`, `unawaited-call-continuation-runs`, `unhandled-rejection-fails`, `throw-non-error`, `long-error-message-cut`, `error-message-has-no-position`, `tool-call-cap-promise-all`, `slow-tool-counts-in-timeout`, `no-call-after-deadline`, `log-output-cap`, `memory-cap`, `recursion-depth-ok`, `deep-recursion-limit`, `source-64k-accepted`, `log-format-non-json`, `logs-kept-on-failure`, `no-state-between-runs`, `harness-integrity`, `harness-integrity-ok`, `never-settled-promise`, `missing-global`, `locale-compare-ascii`, `error-empty-message`, `bridge-refusal-counts`. Runner-process test: `intl-zones-exact`.

### After the independent check of version 1

The check confirmed 6 high, 10 medium and 4 low findings (H1 to H6, M1 to M10, L1 to L4). None changes a decision. Each fix makes the reference, the core or the wording agree with a rule.

SPEC.md wording:

- 2.11: `Json::encode()` is listed; it does not cap the depth (H5).
- 3.4: form 2 works on tokens; comments between the last `)` and the `;` are ignored, as the reference did.
- 4.2: `undefined` means `{}`; arguments after the first are ignored.
- 4.3, breaking for a runner that sent such a call: an argument whose `toJSON` gives no JSON object is the rule 4.3 `TypeError`; a `JSON.stringify` that throws is thrown at the call site. Neither reaches the bridge (H4).
- 4.9, 14.20: reserved words are `Profile::RESERVED_WORDS`. One `_` per character, not per byte (H6). A host name that is already a valid program name keeps it; suffixes skip names in use (M9).
- 5.2: PHP makes the top-level keys `"0"`, `"1"` integer keys; a bridge that echoes its arguments returns `(object) $arguments` (M1).
- 5.6: the `\udXXX` escape counts, also in log lines and error messages (H3).
- 6.3: the result is serialized when the run ends.
- 6.7, new: the order of end conditions (uncaught throw, unhandled rejection, never settled, result checks).
- 7.3: a runner may report `unsupported` before the program starts, with no logs and no calls.
- 7.4: other engines map the same operation to `limit`; a program-thrown `RangeError` with the V8 text also gives `limit`.
- 7.6, 10.2: a `name` or `message` getter that throws, and a `String()` that throws.
- 7.7: the limit texts are those of `Profile::MESSAGES`.
- 10.1: `console` has only the five methods.
- 13.7: `new Date(value)` applies ToPrimitive once (H2); the forms are `Profile::DATE_PATTERNS`; the RFC 2822 year has four digits (L4); the message holds the first 40 code points.
- 13.9: every locale API checks each locale, `supportedLocalesOf` too; `Intl.getCanonicalLocales` and `Intl.Locale` take any tag (M10).
- 14.15: the fence tag is matched in any case.
- 16.6: `globals-allow-list` has no `unsupported` alternative (M4). The `deep-value-limit` row says what the case does (M3). Rows for the new cases.

Reference and core:

- H1: the reference reads the program promise with its own `then()`, not with `await`.
- H2: `new Date(object)` checks the primitive of the object as a date text.
- H3: U+FFFD in the JSON parts of log lines and in `Uncaught <JSON>`.
- H4: the tool function checks the JSON text of the arguments.
- H5: `Json::encode()` has no depth cap; a value too deep for PHP gives a 501-level text.
- H6, M9: `ToolNames` as in 14.20.
- M1: the PHP and node tool fakes give the same values (`echo`, `get_item`, `get_user`).
- M6: `structuredClone` copies an own `cause`; its `DataCloneError` has `code` 25.
- M7: `Profile::DATE_PATTERNS` refuses the year `-000000`.
- M8: `import` and `export` as property names are not module syntax.
- L1: `RunResult` throws `InvalidArgumentException` for a json text that is not JSON.
- L2: a syntax error at the end of the input is on the last line of the source.
- L3: the reference command line refuses limits below the floors of rule 2.4.

New cases (70): one for each rule that changes an outcome and had none (M2, M3, M5), plus `structured-clone-error`. See SPEC.md 16.6. Changed: `globals-allow-list` (no `unsupported` alternative).

### Open problems of version 0, settled

1 by D11 and D12. 2 by D20. 3 by D24 (the host bridge). 4 by D23. 5 by D16. 6 by D27 and D28 (the order follows the reference). 7 by D29. 8 by D41. 9 by D03. 10 by D34. 11 by D37. 12 by D18.

### After the runner builds of version 1

Three runner builds (interpreter, engine, worker) and their checks reported 38 faults of the core and the wording. Each change below makes a rule say what the reference does, or makes the reference and the core follow a rule. Breaking means: a runner of version 1 must change.

SPEC.md wording:

- 1.4, not breaking: a `limit` for time, memory or an internal cap depends on the machine. Where either side ends with one, the outcomes are not compared; the calls and logs of the run that stopped are a prefix of the other's. Depth, tool-call and output limits stay compared. (D04)
- 1.5, not breaking: not compared, also where the program reads them as a value: engine error messages and stacks; whether a stack overflow occurs (also in `JSON.stringify`, `JSON.parse`, the RegExp compiler); `Function.prototype.toString` of a built-in or a tools function; values read from a stack; `RunError::$line` and `$column`. (D04)
- 2.11: `Json::encode()` walks the value without recursion and gives the 501-level text for a value deeper than 500 levels. It throws `InvalidArgumentException` for a value that is not JSON data. (D08, D18)
- 4.1, breaking for a runner where `globalThis.tools = {}` works: the global `tools` is non-writable, non-enumerable and non-configurable. (D20)
- 4.5, breaking for a runner that cut it: the program sees the whole `ToolCallFailed` message. (D30)
- 5.3, breaking: a bridge value that is not JSON data (`NAN`, `INF`, a resource, an object other than `stdClass`, a cycle) is a bridge fault; `run()` throws `InvalidArgumentException`; the program cannot catch it. (D23, D25)
- 6.3, breaking: a `toJSON` of the result is program code: its logs are kept and counted, `unsupported` and `limit` end the run; a tool call during it is not sent and not counted. (D10)
- 8.6, not breaking: `ArrayBuffer` memory counts. A runner in the host process caps at the memory that the host has left when that is lower. (D37)
- 12.11, not breaking: the cost of the cap check comes from `capMs` of the `started` message, not from a load test. The block may grow from 1 to the stated size. (D65)
- 12.13, not breaking: each runner README lists its own keys and the default of `start_timeout_ms`; the bound is per start attempt. (D75)
- 13.4, breaking: `Profile::BUILTIN_MEMBERS` lists the own names of each built-in, its prototype and each `Intl` constructor and prototype (125 owners, 810 names). A runner deletes other names and defines an `unsupported` accessor for a listed name that its engine lacks. `Date.prototype.toTemporalInstant` is such an accessor for `Temporal` on every runner. (D11)
- 13.7, breaking: the RFC 2822 day has one or two digits. A text with no ASCII digit gives NaN on every runner, without a parse (pattern `noDigit`). (D15)
- 13.9: `Intl.getCanonicalLocales` and `Intl.Locale` give the node value or `unsupported`. The workerd list covers whole methods, `supportedValuesOf` keys and time zone names, with the message `icuDiffers`. (D14)
- 13.10, new, breaking for a runner that is not V8: `sort` and `toSorted` give the V8 order and comparator calls, also for a comparator that is not consistent. (D04)
- 13.11, new, breaking for a runner that is not V8: Math functions give the V8 double; `toString(radix)` gives the V8 text. (D04)

Reference and core:

- `Json::encode()`: no recursion before the depth check, so PHP 8.2 does not crash (seen at about 25000 levels on PHP 8.2.36; `json_encode()` with depth 512 crashes too). `InvalidArgumentException` for a value that is not JSON data.
- `Json::decodeValue()`, `decodeArguments()`, `isValid()`: an object key that starts with U+0000 no longer throws `JsonException`.
- `ToolResult` catches `InvalidArgumentException` from `encode()`. `ReferenceRunner` reads the harness lines as arrays and the call arguments as text.
- `run-node.mjs`: the result is serialized before the run is marked as ended; a stack overflow in a `toJSON` of the program realm is `limit`; `toTemporalInstant` is an accessor; harness functions show `function <name>() { [native code] }`; stacks show `harness.js` for harness frames; the realm is checked against `BUILTIN_MEMBERS` before each run.
- `Profile`: `BUILTIN_MEMBERS`, the `noDigit` pattern, the one-digit RFC 2822 day, the message `icuDiffers`.

New cases (17): `tools-global-read-only`, `tool-error-message-not-cut`, `nul-property-name`, `bridge-value-not-json-throws`, `bridge-value-object-throws`, `result-tojson-logs-kept`, `result-tojson-absent-global-unsupported`, `result-tojson-date-text-unsupported`, `result-tojson-output-cap`, `result-tojson-tool-call-not-sent`, `result-tojson-stack-overflow-is-limit`, `builtin-members`, `temporal-through-date-is-unsupported`, `date-parse-rfc2822-one-digit-day`, `date-text-without-digit-is-nan`, `sort-inconsistent-comparator`, `math-v8-values`. No case changed.

### After the check of codemode/laravel

An independent check of the shared Laravel package found 13 faults (F01 to F13) and 19 places where section 14 was not clear. Each change below writes down what the package does now. Breaking means: a host package of version 1 must change.

SPEC.md wording:

- 14.6, not breaking: any other Throwable from a factory or a `Runner::extend()` closure, and a closure result that is not a `CodeRunner`, is `misconfigured`. A value of `enabled` that is not a boolean, an unknown top-level, `limits` or `fixes` key, and a block without `driver` are `misconfigured`. (D50)
- 14.16, not breaking: the size is measured after the fence removal; the message text is fixed. (D40)
- 14.18, breaking: the bridge reads its tool list once per run; a bridge object serves one run, and the host refuses a used bridge with `LogicException`. (D20)
- 14.19, not breaking: the bridge checks the keywords that constrain a value, with a local `$ref`, and ignores annotations. For a keyword that it cannot check it calls `report()` once per tool and run; the tool validates that part. (D72)
- 14.24, not breaking: `null_as_absent` works at the top level of the arguments only. (D57)
- 14.25, not breaking: `line` is null when the runner has none; the note is the last key. A Throwable that the bridge threw is a host fault, whatever its class. A tool list that throws gives the host message `The server failed while it listed the tools.` Any other Throwable from `run()` is `RunnerUnavailable(lost)`. (D25, D55)
- 14.27, not breaking: hints go only on a program error, each after one space; the never-called hint follows the note. The scan skips strings, template literal text, regular expression literals and comments. Top-level means bracket depth 0 at the start of a statement. A source with its own binding named `tools` gets no unknown-tool hint. The shape hint needs a last call that returned a value and a message that does not start with `TypeError: tools.`. (D56)
- 14.28, not breaking: the scope sentence is "Only the tools that this description names or counts can be called from a program.", because the tools of the `and N more` line can be called. (D58)
- 14.29, not breaking: in laravel/ai the first line is cut to 160 bytes with `...`, and a list that does not fit ends with `- and N more tools that do not fit in this description.` (D58)
- 14.31, not breaking: `ProgramExecuted` fires after each run that gives a `RunResult` and after the source-size limit, not after a runner fault, a host fault or a stop. `$runner` is the block name of `codemode.default`; `$source` is the source after the fence removal; `$toolNames` holds every call that reached the bridge, refused calls included. A Throwable from a listener goes to `report()`. (D54)
- 14.32, not breaking: with `enabled` false the command builds no runner and exits 0. (D53)

### After the host package builds

The builds of `codemode/laravel-mcp` and `codemode/laravel-ai` and their checks reported 27 items against the core, `codemode/laravel` and the wording. Each change below writes down what the packages do now. Breaking means: a host package of version 1 must change.

SPEC.md wording:

- 14.19, breaking for laravel/ai: the schema of a laravel/ai tool is the one that `ObjectSchema` builds, which closes every object. The bridge refuses unknown keys at every depth, also for a tool without `#[Strict]`. (D72)
- 14.21, breaking for laravel/ai: a laravel/ai tool result is the text of `(string) handle()`. A `McpTool` is read from the client result, so this rule applies to its content, structured content and `isError`. A `McpServerTool` text `MCP tool error.` or `MCP tool error: <text>` is `ToolCallFailed`; its image, audio and resource content reaches the program as the wrapper text. (D24)
- 14.23, not breaking: in laravel/mcp, `ToolInvoker` turns a `RunAborted` from `handle()` and a result that it cannot encode into an error result, which is `ToolCallFailed`. laravel/ai fires the tool events for each call from a program that reaches the tool. (D25)
- 14.25, not breaking: a `code` argument that is missing or is not a string gives the program error row with type `syntax` and `line` null; nothing runs. `Host::execute()` does this. (D55)
- 14.27, not breaking: the message with its hints is cut to 4096 bytes on a UTF-8 character boundary; each key of the shape hint is cut to 40 bytes with `...`. (D56)
- 14.28, not breaking: the name rule says that a colliding name gets `_2`, `_3` and so on in this description. (D58)
- 14.35, not breaking: a tool under both keys is merged when the two entries are the same class name or the same object; other forms are a duplicate name, which laravel/mcp refuses. (D59)
- 14.39, not breaking: an entry that is not a tool, and two entries with one tool name, throw `InvalidArgumentException`. (D60)
- 15.3, not breaking: the sentences about the version 0 code are removed. (D61)

Core:

- `ToolResult::fromText()`: a text that is valid JSON and nests deeper than `json_decode()` reads (512 levels and more) gives a value of 501 levels, so the program gets `limit` (rule 5.5). Before, the program got the text as a string. A deep text that is not JSON stays a string. (D18, D24)

### After the check of the demo app

An adversarial check of the demo app found that the line of rule 14.8 disagrees with rule 14.4, and that rule 15.5 does not say what `codemode-workerd --install` does. Breaking means: a host package or an app of version 1 must change.

SPEC.md wording:

- 14.8, not breaking: the app line is `Runner::enabled() ? [new CodeMode(tools: $tools)] : $tools`. `config('codemode.enabled')` gives `''` for a line `CODEMODE_ENABLED=`, so the agent lost code mode while the manager kept it on. `Runner::enabled()` reads the value as the manager does. (D71)
- 14.14, not breaking: the facade list names `Runner::enabled(): bool`, which the facade already had. (D69)
- 15.5, not breaking: `codemode-workerd --install` installs workerd into the user cache and exits 0; it needs no token. (D63)

### After the cap counter fix

On 2026-12-12 the Cloudflare loader refused runs at its cap of 60000 while Cloudflare counted about 44,000 Dynamic Workers for the day. The block scheme of rule 12.11 lost each count that a loader isolate reserved and did not use, and most loader isolates serve few starts. Breaking means: a runner of version 1 must change.

SPEC.md wording:

- 12.11, not breaking: the loader adds 1 for each start, a refused start too, and reserves no blocks. A start may begin before its count is stored; the README states by how much real starts can pass the cap. `/health` with the token gives the day, the count and the cap (a new `cap` key). The cost of the check may also come from `bench/cap-check.php`. (D65)

### After the fiber fix

PHP before 8.4 cannot switch fibers inside a destructor. Before the fix, the interpreter runner gave the program error `unsupported` there for a correct program with `await`. Breaking means: a runner or a host of version 1 must change.

SPEC.md wording:

- Rule 12.14 and the `misconfigured` row of section 11, breaking for the interpreter runner (it has the change); a host needs no change: the interpreter runner in a destructor on PHP before 8.4.

### After the open-weight loop on version 1

In the loop of `spikes/open-weight-loop/v1`, gpt-oss-20b ended 22 of its 83 programs with `main();` after `async function main() { ... return x }`. None gave a value: 10 gave no value and 12 failed with `Unhandled rejection: ...`. The hint "Await each tool call or add .catch() to it." came 12 times and fixed 0, because the call that is not awaited is `main()`, not a tool call. A host hint text changes. No runner changes.

SPEC.md wording:

- 14.27, not breaking: new hint "result not returned". When the last statement drops the result of a top-level async function of the program (`<name>()`, `await <name>()`, `<name>().then(...)`, or `(async () => { ... })()`), the source has no `return` at bracket depth 0, the name occurs only in its declaration and that call, and the function returns a value, the host adds `The program calls <name>() but does not return its result. Replace the last statement with return await <name>();` (for the async function expression: "The program calls an async function but does not return its result. Start the last statement with return."). On a run with no value it follows the note. On an unhandled rejection it takes the place of "Await each tool call or add .catch() to it.", except when a tool call at bracket depth 0 is not awaited. (D56)

An independent check found cases where the new hint was false. Five sources with an unhandled rejection from another promise (a tool call in the function that is not awaited, a `.then()` or a `const p = tools.x()` that is not awaited, a second async function that is dropped, an async IIFE with a tool call that is not awaited) got the new hint, and the fix gave the same failure. `main(42);` and `show(main());` got a hint with no arguments, and the fix broke the program. `if (c) main();` and the same body of `else`, `while` and `for` got the hint, and the fix removed the condition. A function whose only return is `return console.log(x)` or `return undefined` got the hint, and the fix again gave no value. A message near 4096 bytes ended in the middle of a hint. The 22 run-file programs and the 16 corpus programs still get the hint.

SPEC.md wording:

- 14.27, not breaking: on an unhandled rejection, the "result not returned" hint takes the place of the unhandled-rejection hint only when each `tools.` and each `Promise`, at any depth, comes directly after `await`, and the source has no other `async` keyword. (D56)
- 14.27, not breaking: the "result not returned" hint needs a call of `<name>` with no arguments, a last statement that is not the body of `if`, `else`, `while`, `for`, `with` or `do`, and a return value that is not `undefined`, `void ...` or `console.<x>(...)`. (D56)
- 14.27, not breaking: a hint that does not fit in full in the 4096 bytes of the message is left out. Before, the message with its hints was cut. (D56)

### After the app trial: syntax errors at the end of the input

A trial on an app found that the interpreter runner gave `SyntaxError: Unexpected: )` at column 22 for the 21-character source `if (true) { return 1;`. The `)` came from the form 1 wrapper. The interpreter runner now gives `SyntaxError: Unexpected end of input` at the end of the last line. A stray `}` is reported at its place in the source. No case changes.

SPEC.md wording:

- 3.7, not breaking: an error at the end of the input is on the last line, at the column after its last character. The reference does this since L2. (D07)

### After the app trial: host texts, hints and annotations

A trial of the Laravel packages on a real app found faults in the texts that a model reads, in the hints, in the config and in the annotations of execute_code. Breaking means: a runner or a host of version 1 must change. No runner changes and no conformance case changes.

SPEC.md wording:

- 14.4, not breaking: env names for the five keys of `limits` (`CODEMODE_TIMEOUT_MS`, `CODEMODE_MAX_TOOL_CALLS`, `CODEMODE_MAX_OUTPUT_BYTES`, `CODEMODE_MAX_MEMORY_BYTES`, `CODEMODE_MAX_SOURCE_BYTES`) and for `description_bytes` (`CODEMODE_DESCRIPTION_BYTES`). Before, an app had to publish the config to lower the tool-call limit. (D49)
- 14.25, not breaking: a run with a value gets a `note` when a hint applies (pending promise, unknown keys). The rows keep their keys; `note` is still the last key. (D55, D56)
- 14.27, not breaking: when a hint follows and the message does not end with `.`, `!` or `?`, the host adds `.` first. Before: `TypeError: tools.nope is not a function tools.nope is not a tool.` (D56)
- 14.27, not breaking: a program name of a tool of the server outside the scope gets `tools.<x> is not in code mode. Run <MCP name> with execute_tools, not in a program.` when execute_tools is listed. (D56)
- 14.27, not breaking: new hint "unknown keys". laravel/mcp schemas allow keys that `properties` does not list, so `tools.list_orders({ state: "paid" })` ran with no filter and the program gave a wrong answer with `ok` true. The answer now names each unknown key, the tool and its keys. The call still runs. Fixture: `packages/laravel/tests/Fixtures/unknown-keys.json`. (D56)
- 14.27, not breaking: new hint "pending promise". `const r = tools.list_orders({}); return r.count;` gave `ok` true, no value and no hint about the missing `await`. (D56)
- 14.27, not breaking: the shape hint names the keys of the nested object that the program read (`In the last tool result (tools.get_order), customer was an object with keys ...`). Before, it named only the top-level keys. (D56)
- 14.27, not breaking: "Do not repeat calls that change data." comes only when a tool of the run is not read-only (MCP `readOnlyHint`). (D56)
- 14.28, not breaking: the description says "Return only the fields and numbers that the answer needs, not whole tool results." In the trial a small model returned whole tool results from 5 of 10 programs. (D58)
- 14.28, not breaking: the description says "The tools below exist only inside a program. You cannot call them directly." and names the scope tools that the server also lists directly. In the trial models called names of the signatures as direct MCP tools and got `Tool [x] not found.` (D58)
- 14.28, not breaking: the limits line names the step limit of the runner in use (the interpreter runner), the real ceiling of that runner. (D58)
- 14.29, not breaking: the wording of the laravel/mcp name list when every name fits. The code did not change. (D58)
- 14.35, not breaking: a plain entry of `$tools` may also be under `CodeMode::class`. The code did not change. (D59)
- 14.36a, not breaking: the annotations of execute_code come from the tools in scope. Before, execute_code was always `openWorldHint` true with no `readOnlyHint`, so a client that asks to approve each tool that is not read-only asked for every program, also with a read-only scope. (D59)
- 14.36b, not breaking: with the trait, a direct `tools/call` of a catalog tool gets the place to call it after `Tool [x] not found.` The JSON-RPC code stays -32602. (D59)
- 17.3, not breaking: a host package reads the annotations of its own tools; `ToolDefinition` still has none. (D59)

### After the check of the app trial fixes

An independent check of the two sections above found eight problems. Five are fixed here. No conformance case changes.

SPEC.md wording:

- 14.27, not breaking: the "pending promise" hint fired on correct programs that keep a tool promise in an array or object and await it later (`const list = [a, b]; await Promise.all(list)`). Now a value in an array or object literal is a read only when the program returns the literal, or reads a key or an item of the binding that holds it and never settles that binding. (D56)
- 14.27, not breaking: the "unknown keys" hint repeated the refusal of a tool that names the key itself (`Unknown argument [state]. Allowed: ...`). A call that failed or was refused gets no such hint when the error message has each of its unknown keys as a whole word. (D56)
- 14.28 and 14.38, not breaking: laravel/ai has `new CodeMode(tools: [...], direct: [...])`. The description names the tools of `direct:` that are also in `tools:` as the exception to "You cannot call them directly". Before, the sentence was false for a tool in both places. (D58, D60)

Runners, no contract change:

- Interpreter runner: an unclosed string is reported at its opening quote, as V8 does. Before, it was one line later, or one column after the quote (rule 1.5 does not compare positions).
- Interpreter runner: a list costs 32 bytes per item in the memory estimate (`Meter::LIST_ITEM_BYTES`), not 64. PHP uses about 21. Before, `new Array(1e6).fill(0)` (8 MB in V8) got the memory limit.
- workerd and Cloudflare runners (`worker/forms.js`): when the wrapped source does not parse, or closes the wrapper early, the loader parses the source alone. A missing `}` is now `SyntaxError: Unexpected end of input` at the end of the last line, and a stray `}`, `)` or `]` is `Unexpected token '<x>'` at its place. Before, every error was `Unexpected token`, and a stray `}` had the position of the wrapper. The Cloudflare runner gets this at its next deploy.

### After the core dump check of the process runner

The relay process of `--inbox` was dumpable for the whole run, and the engine until its kernel layers. A sandbox test that sent SIGABRT to the engine made one core of the relay for each provider. A core is a copy of the process memory, and the relay copies tool results. No SPEC change and no conformance case change.

Runners, no contract change:

- Process and sandbox runners (`codemode-engine`): the first lines of `main` set `RLIMIT_CORE` 0 and `PR_SET_DUMPABLE` 0, before the engine reads the run message. The relay of `--inbox` sets them again before it reads an input file. New engine builds and a new image; `EngineChecksums` has the new SHA-256 values.
- Process and sandbox runners: a form 1 source that ends too early is now `SyntaxError: Unexpected end of input` at the end of the last line, as in the interpreter and workerd runners. Before, the engine named the `)` or `}` of its wrapper (`unexpected token in expression: ')'` for `if (true) { return 1;`). A stray closing token was already reported at its place.

### After the check of the core dump work

A check found PHP crashes and processes that could still leave a core. A tool result of 200000 levels or more crashed the host PHP of the process, sandbox, workerd and Cloudflare runners when it was dropped, and of the interpreter runner for a chain of objects that are not `stdClass`. A deep result next to NAN or another object crashed PHP when the host freed the exception of `Json::encode()`. No SPEC change and no conformance case change: no limit that a program can see changed.

Shared code (`packages/codemode`):

- New `CodeMode\HostValue::release()`: frees a host value one level at a time. It walks arrays and the properties of objects of any class, visits an object once (a cycle ends), and walks each PHP reference once.
- `Json::encode()`: the exception for a value that is not JSON data has no arguments in its trace and no previous exception. With `zend.exception_ignore_args=0` (the PHP default) a trace kept the deep value alive, and PHP crashed when the host freed the exception. The messages did not change.
- `NoCoreDump` moved from `CodeMode\Testing` to `CodeMode`, because the workerd sidecar uses it in production.
- `ReferenceRunner` frees each tool result with `HostValue::release()`.

Runners, no contract change:

- Interpreter runner: `ToolGateway` uses `HostValue::release()` in place of `Teardown::releaseHostValue()`, which walked only arrays and `stdClass`.
- Process and sandbox runners: `Session` frees each tool result with `HostValue::release()`. The engine sets SIGSEGV and SIGBUS to their default action before its seccomp filter. Before, the stack guard handler of Rust could not reset the signal (seccomp blocks `rt_sigaction`), so a fault repeated until the CPU limit and a `kill -SEGV` did not end the engine. A stack overflow of the engine now ends by SIGSEGV, not SIGABRT; both are `lost`. New engine builds and a new image.
- Sandbox runner: each container starts with `--ulimit core=1:1`. Docker does not pass the core limit of its client to a container, so a crash of `sh` or `awk` there (they copy tool results for the mailbox and replay bridges) went to the core handler of the host.
- workerd and Cloudflare runners: `WorkerdRunner` frees each tool result with `HostValue::release()`. The `Sidecar` starts `workerd` with a core limit of 1 byte (`NoCoreDump::command()`).
- Tests: the bootstraps of runner-process, runner-sandbox and the demo app call `NoCoreDump::apply()`, so their node and php children start with a core limit of 1 byte.

### After the setup commands

The owner decided on 2026-12-12 to replace the seven hand steps of the workerd runner with two artisan commands. No SPEC change and no conformance case change: what a program sees did not change. Rule 14.32 still says that `codemode/laravel` ships one command; it now ships three. The rule was not changed in this round: the owner decides its new text.

Laravel package (`codemode/laravel`), no contract change:

- New `codemode:install {runner}`. It checks the runner package (it prints the `composer require` line, or in an interactive terminal it runs Composer and goes on in a new PHP process), runs the setup script of the package as a child process, and writes `CODEMODE_RUNNER` and the runner's own lines to the env file. It keeps every other byte and the mode of the file; a second run changes nothing. workerd: `vendor/bin/codemode-workerd --install`, one line on bwrap, a new `CODEMODE_WORKERD_TOKEN` when the file has none (never printed; `--force` makes a new one), `--socket` for a unix socket under `storage/codemode`. `process` and `sandbox` run `return 1` and run their script only when that fails. `cloudflare` never deploys: it prints the deploy command and the env names.
- New `codemode:start`. It runs the long-lived process of a runner in the foreground for a process supervisor; today only workerd has one. URL, token and `--timeout-ms` (from `limits.timeout_ms`) come from the config, so it works after `config:cache`. The token goes to the sidecar in its environment, never in its arguments. With ext-pcntl the sidecar takes the place of the artisan process (`pcntl_exec`), so a SIGKILL of the command leaves no sidecar and no workerd; without it, a shell stops the sidecar when PHP dies. It refuses a URL that is already served, `--bwrap` on a TCP URL, and a TCP URL with no token. bwrap stays off by default.
- New manifest keys for a third-party runner package: `extra.laravel.codemode-install` and `extra.laravel.codemode-start`, driver name => a `vendor/bin` script of the same package.
- New dependency: `illuminate/process`.

Runners, no contract change:

- workerd runner: `vendor/bin/codemode-workerd --check --bwrap` runs `workerd --version` in the bwrap sandbox of `--bwrap` and says whether bwrap can run workerd on the host (`Sidecar::bwrapCheck()`).

## Version 0


### Added conformance cases

Added by the interpreter runner (Path A). The meaning of the existing cases did not change. Node 26 gives the expected result for each new case.

- New tool `echo` in the shared tools. It returns its arguments.
- `arrow-function-form-with-semicolon`: source form 2 with a trailing `;` and newline.
- `tool-arguments-are-plain-data`: `undefined` and functions are dropped, a `Date` becomes its ISO text.
- `catch-error-types`: `TypeError`, `ReferenceError`, `SyntaxError` from `JSON.parse`, `` `${error}` ``, and `finally`.
- `json-details`: property order (index keys first), dropped values, `NaN`, `-0`, `Date`, indentation.
- `sort-default-and-stable`: default sort compares strings; a comparator sort is stable.
- `closures-and-loop-bindings`: a new `let` binding per iteration, closures, function hoisting.
- `coercion-and-equality`: `+` and `-` coercion, `==` against `===`, truthiness, `typeof null`.
- `promise-all-rejects-on-first-tool-error`: `Promise.all` over tool calls rejects with the first tool error.

### Open problems (settled in version 1)

1. **Unsupported names: an error the program can catch, or a failed run?** SPEC.md says that the interpreter "returns an `unsupported` error" for `fetch`, `require`, `setTimeout` and the other names in the list. The case `no-network` expects that a program can catch the error from `fetch`. The interpreter runner now does this:
   - A construct outside the profile (`class`, generators, getters, labels, tagged templates, BigInt, `import`) fails the run before the program starts. The type is `unsupported`. No tool is called.
   - A global name outside the profile (`fetch`, `require`, `process`, `setTimeout`, `eval`, `Symbol`, `Proxy`, ...) throws a `ReferenceError` with the message "X is not available in this runtime (line N). advice". The program can catch it. If it does not, the type of the run error is `unsupported`.
   
   Proposal: put this rule in SPEC.md.

2. **The case `unknown-tool` has no expected error type.** The interpreter runner gives a `runtime` error (`TypeError: tools.no_such_tool is not a function ... Tools: ...`) and does not call the bridge. A runner that sends the call to the bridge gets a `tool` error from `FakeBridge`. Proposal: choose one type. `runtime` is better, because the program has the bug, and the message can list the tools.

3. **Who turns a text tool result into a value?** SPEC.md says: structured content, else the parsed JSON when the text is JSON, else the text. `ToolBridge::call()` returns plain data and does not say which side parses. The interpreter runner uses the value from the bridge as it is: a string stays a string. Proposal: the bridge does this step, so that all runners give the same value.

4. **`[]` from PHP is ambiguous.** A tool result of `[]` can be an empty list or an empty object. The interpreter runner makes it an empty array, and `stdClass` an object. `RunResult::$value` has the same problem in the other direction: `{}` and `[]` both decode to `[]`. `$json` is exact. Proposal: document this, and tell bridges to return `stdClass` (or `new ArrayObject`) for an empty object.

5. **String length.** JavaScript counts UTF-16 code units: `'😀'.length` is 2. The interpreter runner counts code points: `'😀'.length` is 1. Text in the Basic Multilingual Plane gives the same answer. A lone surrogate becomes U+FFFD. Proposal: allow this difference in the profile, or require UTF-16 counting from all runners.

6. **Order of promise callbacks.** The interpreter runner has no job queue. A tool call gives a settled promise, async functions run to the end when they are called, and `then` callbacks run at once. `Promise.resolve().then(f); g();` runs `f` before `g`; in node, `g` runs first. Results of glue code are the same. Proposal: say in SPEC.md that a program must not depend on this order.

7. **Unhandled rejections.** SPEC.md has no rule. The interpreter runner fails the run when a rejected promise was never awaited, caught or combined at the end, like node: "Unhandled promise rejection: Error: ... Await the promise or add .catch() to it." The type is `tool` when a tool call failed, else `runtime`. Proposal: put this rule in SPEC.md and add a case.

8. **Format of a log line for values that are not JSON data.** SPEC.md says "other values as JSON". It does not say what to do with `undefined`, `NaN`, functions, errors, `Map` or a cycle. The interpreter runner writes `undefined`, `NaN`, `[Function: name]`, `Name: message`, `{}` and `[object Object]`. Proposal: use node's short forms for these values, and add a case.

9. **Time zone.** SPEC.md says "Date (UTC basics)". It does not say which time zone `getHours()` and `toString()` use. The interpreter runner uses UTC as the local time zone. Proposal: require UTC, so that results do not depend on the host.

10. **The time limit cannot stop a slow tool.** The interpreter runner checks the time before and after each tool call, and every 1024 steps. A tool that takes 30 seconds is not stopped; the run fails with a limit error after the tool returns. Proposal: say that the bridge must apply its own time limit per call.

11. **Memory is measured, not exact.** The interpreter runner measures the PHP heap of the run, checks it every 1024 steps, and reserves memory before large strings and arrays. A run can go a little above `maxMemoryBytes` (in tests, by less than 5%) before it stops. The PHP `memory_limit` of the host must be higher than `maxMemoryBytes`.

12. **JSON nesting depth.** SPEC.md has no limit. The interpreter runner stops `JSON.stringify` and `JSON.parse` at 1000 levels with a `RangeError` or `SyntaxError`, and the parser stops programs that nest brackets more than 500 levels. Proposal: put both numbers in the Limits section.
