# OMNIX

OMNIX is a sketch of a programming language for distributed programs with consensus operators, for people exploring language design: a syntax, a VS Code grammar, and a small JavaScript interpreter that runs functions, variables, conditionals, and loops.

## Status

`experimental`. What does not work today: the Rust compiler crate (`compiler/`) does not compile (43 errors, starting with a `logos` API change), so the `omnix` binary, the Rust runtime, and the Rust test suite cannot be built or run; the Rust runtime also needs `protoc` on the machine. The JavaScript interpreter rejects eight of the ten example programs in `examples/`. Its consensus operators do not talk to any other node; they log the operation and return "accepted" every time. The Node CLI's `run` command does not run programs; it finds `println("...")` strings with a regular expression and prints them. The Python package installs but its lexer and parser return empty placeholders and its two console scripts point at modules that do not exist. The last CI run on `master` (2026-07-25) failed.

## Install and first run

We ran this on 2026-09-10 on macOS with Node v26.5.0, Python 3.13.14, and cargo 1.92.0.

The JavaScript interpreter needs nothing installed beyond Node:

```bash
git clone https://github.com/MichaelCrowe11/omnix-lang.git
cd omnix-lang
node compiler/src/omnix.js compiler/test.omx
```

Output:

```
[Lexer] Tokenizing source...
[Parser] Building AST...
[Interpreter] Executing program...
──────────────────────────────────────────────────
Hello from OMNIX Compiler!
Testing basic features...
Variables initialized
x is greater than 40
Counter value:
0
Counter value:
1
Counter value:
2
Testing consensus simulation...
──────────────────────────────────────────────────
[Interpreter] Execution completed
```

The one example under `examples/` that the interpreter accepts:

```bash
node compiler/src/omnix.js examples/test_distributed.omx
```

```
[Lexer] Tokenizing source...
[Parser] Building AST...
[Interpreter] Executing program...
──────────────────────────────────────────────────
Testing distributed OMNIX features...
[Consensus] Operation: PROPOSE
  Value: 42
  Options: {"validators":3,"timeout":2000}
Consensus result: ConsensusResult { value: 42, _accepted: true }
[Consensus] Operation: QUERY
  Value: "ethereum"
  Options: {"chain":"ethereum","timeout":1000}
Chain verification: ConsensusResult { value: 'ethereum', _accepted: true }
──────────────────────────────────────────────────
[Interpreter] Execution completed

[Consensus Log]
  1. PROPOSE at 2026-09-11T04:10:27.740Z
     Value: 42
  2. QUERY at 2026-09-11T04:10:27.740Z
     Value: "ethereum"
```

The "consensus" lines above come from `evaluateConsensusExpression` in `compiler/src/interpreter.js`, which carries the comment "Simulate consensus result (always succeeds for now)". Nothing is proposed to any other process.

The other examples, run the same way, stop at the parser:

```
examples/blockchain_consensus.omx:  Compilation Error: Unexpected token TYPE at line 18
examples/counter_cluster.omx:       Compilation Error: Expected LBRACE but got IDENTIFIER at line 18
examples/counter_cluster_mvp.omx:   Compilation Error: Expected LBRACE but got IDENTIFIER at line 18
examples/cross_chain_dex.omx:       Compilation Error: Expected IDENTIFIER but got KEYWORD at line 4
examples/distributed_kv_store.omx:  Compilation Error: Expected LBRACE but got KEYWORD at line 14
examples/distributed_pipeline.omx:  Compilation Error: Unexpected token RPAREN at top level
examples/simple_cross_chain.omx:    Compilation Error: Unexpected token KEYWORD at line 13
examples/simple_pipeline.omx:       Compilation Error: Unexpected token KEYWORD at line 12
```

Python package, from a fresh virtual environment:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e .
omnix --help
```

```
Successfully installed omnix-lang-0.1.0
ModuleNotFoundError: No module named 'omnix.cli'
```

`python -c "from omnix import OmnixLexer; print(OmnixLexer().tokenize(open('examples/counter_cluster_mvp.omx').read()))"` prints `[]`. Both `python/omnix/lexer.py` and `python/omnix/parser.py` say "Basic implementation placeholder" in the body.

Rust:

```bash
cargo build -p omnix-compiler
cargo build --workspace
```

```
error: could not compile `omnix-compiler` (lib) due to 43 previous errors; 1 warning emitted
error: failed to run custom build command for `raft-proto v0.7.0`
  No suitable `protoc` (>= 3.1.0) found in PATH
```

The first of the 43 errors is `Since 0.13 Logos no longer requires the #[error] variant.` The two stub crates, `omnix-consensus` and `omnix-networking`, do build; each contains one function that prints a line.

Steps we did not run: the VS Code extension (`out/extension.js`), the Rust tests (they cannot compile), `tests/integration_test.rs` (three-node Raft; needs the runtime), the Docker three-node demo (`docker-compose.yml`, `demo.sh`, `test_demo.sh`), the `omnix-orchestrator/` Node project (needs `npm install`), the Node CLI `init`, `repl`, `compile`, `deploy`, `test`, `fmt`, and `doc` commands, and the mdBook under `docs/book/`.

## What runs today

- `compiler/src/lexer.js`, `parser.js`, `interpreter.js`, `omnix.js`: a tree-walking interpreter. From the two programs it accepts: `function` definitions and calls, `let`, assignment, integer and float and string literals, arithmetic and comparison, `if` / `else`, `while`, `return`, `println`, and the consensus expressions `value <!> { ... }` and `value <@> { ... }`, which are logged and always return an accepted result. `omnix.js` also has a `repl()` method we did not exercise. There are no automated tests for the JavaScript code.
- `cli/omnix-cli.js`: `help` and `version` print (version 0.2.0). `run` prints the string arguments of `println` calls it finds by regular expression; it does not invoke the interpreter.
- `syntaxes/omnix.tmLanguage.json`, `snippets/omnix.json`, `language-configuration.json`, `out/extension.js`: the VS Code extension. The Marketplace gallery API reports an extension `omnix-lang.omnix-lang` named "OMNIX Language Support", last updated 2025-09-10. We did not install it.
- `python/omnix/`: installs as `omnix-lang` 0.1.0 and imports. `OmnixLexer.tokenize` returns `[]`, `OmnixParser.parse` returns `{"type": "program", "body": []}`, and `OmnixCompiler` shells out to an `omnix` executable that this repository cannot currently build.
- `consensus/` and `networking/`: Rust crates whose `lib.rs` each hold one `init()` that prints a line. Their own doc comments call them stubs.
- Rust sources that exist but cannot be built today: `compiler/` (lexer, Pratt parser, AST, 12 tests across `lexer.rs`, `pratt.rs`, and `tests/parse_tests.rs`), `runtime/` (a Raft state machine labelled "Simplified Raft consensus for OMNIX MVP", CRDT helpers with 2 tests, an `axum` HTTP API with `/value`, `/increment`, `/decrement`, `/set`, `/health`, `/metrics`, and a `libp2p` network layer), and `src/main.rs` (the `omnix` binary with `compile`, `run`, `init`, `check`).

## Roadmap

Not built. `ROADMAP.md` lists a Pratt parser, a type checker, error recovery, and later phases. Anything there that is not in the list above does not exist. Before any of it, the Rust compiler crate has to compile again and the JavaScript parser has to accept the language the examples are written in.

## Limits

This is not a distributed system and no consensus takes place anywhere in the code that runs. The words "Byzantine fault tolerant", "blockchain", "cross-chain", and "planet-scale" appear in the examples and in older documents in this repository; none of them names something implemented here. The Rust Raft is a simplified single-process state machine by its own description and has not been run, let alone tested against partitions or faulty nodes. No security review has been done; do not expose the HTTP API or the orchestrator on a network. `omnix-orchestrator/licensing/license-manager.js` defines paid tiers (0, 299, and 999 per month, listed in code) and validates a license key by reading one letter out of it, with the comment "In production, would validate against license server"; it is a placeholder and nothing is for sale from this repository. `server/node_modules/` (393 files) is committed. The older README's links to `docs/getting-started.md`, `docs/consensus.md`, `docs/blockchain.md`, `docs/deployment.md`, `docs/api/README.md`, and `CONTRIBUTING.md` point at files that do not exist. `omnixlang.org` and `get.omnixlang.org` did not answer on 2026-09-10. `cargo install omnix-lang` cannot work because there is no such crate on crates.io. `npm view @omnix-lang/cli` reports 0.1.1 on the npm registry while this repository holds 0.2.0; we did not install it. The various summary and publishing documents in the repository root (`OMNIX_COMPLETE_SUMMARY.md`, `DISTRIBUTED_FEATURES_SUMMARY.md`, `PUBLISHING_GUIDE.md`, and others) describe intent and should not be read as state.

## License and contact

No `LICENSE` file is present. `package.json`, `cli/package.json`, `Cargo.toml`, and `setup.py` declare Apache-2.0; `omnix-orchestrator/package.json` declares MIT. Until a license file is added, no license is granted. Contact the maker before reusing the code.

Contact: michael@crowelogic.com
