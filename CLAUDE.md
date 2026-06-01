# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install for development (includes optional MCP, PDF, and watch extras)
pip install -e ".[mcp,pdf,watch]"
pip install pytest

# Run all tests
python -m pytest tests/ -q --tb=short

# Run a single test file
python -m pytest tests/test_extract.py -q

# Run a single test by name
python -m pytest tests/test_extract.py::test_extract_python_finds_class -q

# CLI
graphify --help
graphify install          # installs skill to ~/.claude/skills/
graphify claude install   # writes graphify section to local CLAUDE.md
graphify hook install     # installs post-commit git hook
graphify benchmark [graphify-out/graph.json]
```

No linter or formatter is configured in `pyproject.toml`.

## Architecture

graphify is two things in one repo: a **Python library** and a **Claude Code skill** (`graphify/skill.md`). The skill is a long prompt that orchestrates the library by running Python snippets via Bash. The library is usable standalone.

### Pipeline

```
detect()  →  extract()  →  build_from_json()  →  cluster()  →  analyze()  →  report()  →  export()
```

Each stage lives in its own module and communicates through plain Python dicts and NetworkX graphs — no shared state, no side effects outside `graphify-out/`.

| Module | Key function(s) | Role |
|--------|-----------------|------|
| `detect.py` | `detect(root)`, `detect_incremental(root)` | File discovery, type classification, corpus health checks |
| `extract.py` | `extract(files)`, `extract_python(path)`, ... | Deterministic AST extraction via tree-sitter; one `extract_<lang>()` per language |
| `build.py` | `build_from_json(extraction)` | Assembles NetworkX graph; prunes isolated code nodes; stores `_src`/`_tgt` attrs to preserve edge direction in undirected graph |
| `cluster.py` | `cluster(G)`, `score_all(G, communities)` | Leiden community detection via graspologic; cohesion scoring |
| `analyze.py` | `god_nodes(G)`, `surprising_connections(G, ...)`, `suggest_questions(G, ...)` | Graph analysis; excludes synthetic file-hub and method-stub nodes from results |
| `report.py` | `generate(...)` | Renders `GRAPH_REPORT.md` |
| `export.py` | `to_json`, `to_html`, `to_obsidian`, `to_canvas`, `to_svg`, `to_graphml`, `to_cypher`, `push_to_neo4j` | All output formats |
| `cache.py` | `load_cached`, `save_cached`, `check_semantic_cache`, `save_semantic_cache` | SHA256-keyed file cache in `graphify-out/cache/` |
| `validate.py` | `validate_extraction(data)` | Schema enforcement before `build_from_json` consumes extraction output |
| `security.py` | `validate_url`, `sanitize_label`, `validate_graph_path`, `safe_fetch` | All external input must pass through here before use |
| `ingest.py` | `ingest(url, ...)` | Fetch URL → save to corpus dir (tweets, arXiv, PDF, pages) |
| `detect.py` | `save_manifest`, `detect_incremental` | Mtime manifest for `--update` incremental mode |
| `serve.py` | `start_server(graph_path)` | MCP stdio server over `graphify-out/graph.json` |
| `watch.py` | `watch(root, flag_path)` | `watchdog`-based file watcher; code changes trigger instant AST rebuild, doc/image changes write a flag for manual `--update` |
| `hooks.py` | `install`, `uninstall`, `status` | Post-commit git hook management |
| `benchmark.py` | `run_benchmark`, `print_benchmark` | Token reduction measurement: corpus words vs subgraph tokens |
| `__main__.py` | `main()`, `install()`, `claude_install()`, `vscode_install()` | CLI entry point; also writes CLAUDE.md / copilot-instructions.md snippets |

### Extraction output schema

Every extractor (AST or semantic) must return this exact shape, validated by `validate.py`:

```json
{
  "nodes": [{"id": "unique_string", "label": "Human Name", "file_type": "code|document|paper|image", "source_file": "path", "source_location": "L42"}],
  "edges": [{"source": "id_a", "target": "id_b", "relation": "calls|imports|uses|...", "confidence": "EXTRACTED|INFERRED|AMBIGUOUS", "confidence_score": 1.0, "weight": 1.0}],
  "hyperedges": [],
  "input_tokens": 0,
  "output_tokens": 0
}
```

Confidence rules: `EXTRACTED` = score 1.0, `INFERRED` = 0.4–0.9, `AMBIGUOUS` = 0.1–0.3.

### Two extraction paths

The skill runs both in parallel for every invocation:
- **Part A (AST)** — deterministic, no LLM, tree-sitter, handles all code file types
- **Part B (semantic)** — LLM subagents (one per chunk of ~20 files), handles docs/papers/images; results are cached so re-runs only pay for changed files

Intermediate state is passed through temp files (`.graphify_detect.json`, `.graphify_ast.json`, `.graphify_semantic.json`, `.graphify_extract.json`, `.graphify_analysis.json`, `.graphify_labels.json`) which are deleted in Step 9. The `__init__.py` uses lazy imports so `graphify install` works before heavy dependencies are available.

### Adding a new language extractor

1. Add `extract_<lang>(path: Path) -> dict` to `extract.py` following the existing pattern (tree-sitter parse → walk → collect nodes/edges → call-graph second pass for INFERRED `calls` edges).
2. Register the file suffix in `extract()` dispatch and `collect_files()`.
3. Add the suffix to `CODE_EXTENSIONS` in `detect.py` and `_WATCHED_EXTENSIONS` in `watch.py`.
4. Add the tree-sitter package to `pyproject.toml` dependencies.
5. Add a fixture file to `tests/fixtures/` and tests to `tests/test_languages.py`.

## Testing conventions

One test file per module under `tests/`. All tests are pure unit tests — no network calls, no filesystem side effects outside `tmp_path`. Fixtures live in `tests/fixtures/` (one sample source file per supported language). The end-to-end pipeline test is `tests/test_pipeline.py`.

## Security

All external input routes through `graphify/security.py` before use: URLs through `validate_url()` (blocks non-http/https and file:// redirects), graph file paths through `validate_graph_path()` (must resolve inside `graphify-out/`), node labels through `sanitize_label()` (strips control chars, caps at 256 chars, HTML-escapes).
