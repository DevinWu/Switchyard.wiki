Welcome to the Switchyard wiki!


#1217 — fix(router): match cmd_not_found at end-of-line
  Small fix, 1 file, +56/-1, low risk.
  The stage router's error classifier required "not found\n" to be followed immediately by a newline. Some tool harnesses strip the trailing newline before handing text to the classifier, so a real shell error like git: not found went unmatched and was scored as if
  nothing failed — no escalation signal to the stage router. Changed to match ": not found" anchored at end-of-line regardless of a trailing newline, while still rejecting mid-sentence mentions ("key not found in config") and normal output ("HTTP/1.1 404 Not
  Found"). 3 new tests added; cargo test -p switchyard-libsy 454/454 passing. No public API change — can land directly on main.

  ---

  #1218 — feat(router): add unified model pool, capability router, and composite migration
  Large change, 38 files, +3087/-240, medium risk.
  Changes Score from naming a concrete model to declaring capability needs, and adds a shared model pool that resolves those needs to a model — so routing algorithms no longer each hold their own model list. Adds capability_router: deterministic three-level routing
  (efficient/balanced/capable) that needs no LLM judge call by default. Also restores the composite algorithm, which this fork had accidentally deleted, migrated to the new Score shape.

  Linked to the design proposal issue NVIDIA-NeMo/Switchyard#601. Includes a CVDP benchmark (20 tasks, 65% pass rate @ $0.71) and a working deployment config example. Already through 2 review rounds, both addressed — one caught a real correctness bug (model pin and
  capability tag sharing the same Category shape, causing mis-resolution). cargo test --workspace --exclude switchyard-py: 1185/1185 passing, clippy/fmt clean. Recommend reviewers start with the Score type change and pool.rs's select function.