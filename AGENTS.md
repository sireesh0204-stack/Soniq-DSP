# AGENTS.md - Buds2Pro-HyperOS-Optimizer

> **Recommended model:** Single `Gemini 4 Neon (High)` for interactive DSP/reflection + ADB work; escalate to `Carbon (High)` if reflection loops.

Follow `D:\PortfolioHub\AGENTS.md`, `D:\PortfolioHub\AI_WORKING_AGREEMENT.md`, and `D:\PortfolioHub\DEPLOYER.md` (plus `D:\PortfolioHub\WORKFLOW.md` for risky changes, reviews, or deploys).

## Project rules
- Stack: Kotlin/Android DSP + hidden-API reflection (`Soniq DSP`).
- Read `BUGS.md`, `LOOPS.md`, `ARCHITECTURE.md`, and `DESIGN.md` before touching code; preserve every "Must-not-break" invariant on shared audio state.
- Keep visual UI components strictly stateless (data in, callbacks out); never mix audio DSP, lifecycle, or system reflection into UI components.
- Ask before installing or testing on the shared phone.

## Project commands
- Build / Test / Verify: check `hub.registry.json` (`scripts\verify.ps1` on device).
