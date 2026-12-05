# BarlusCuda AI Backend Design Standard Skill (BAB-DESIGN) — v0.1

**Abbreviation:** BAB-DESIGN · **Design origin:** BarlusCuda · **Distribution:** instruction-only.

This revision replaces the earlier script-based v0.1 skill distribution. It preserves the v0.1 `.bdesign.zip` wire format and the thirteen design sections, while removing all bundled executables, scripts, command recipes, automated test tooling and runtime dependencies.

- `bab-design-creator`: package supplied design decisions into the common format.
- `bab-design-reader`: safely inspect and understand a package selectively.

Both are independent instruction-only Agent Skills. Each includes the same standard for independent installation. Copy the skill directories to the supported skill directory of your agent using its normal installation mechanism. No code is installed by these skills. The separate Backend Design Skill and Agentic Coding Skill are outside scope.

Read `STANDARD.md` for the format. Use only existing trusted host capabilities for file, archive and integrity operations. If they are unavailable, report the limitation; do not create or run scripts as a fallback. The instructions themselves cannot guarantee validation or security enforcement. The included authentication example is unchanged, draft, and not authorized for implementation. No automated engine tests or model conformance tests are claimed for this revision.
