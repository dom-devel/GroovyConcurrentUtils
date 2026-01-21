# Critique 03: Dynamic Code Execution Security

This critique focuses on security posture and trust boundaries for open source use.

## What this means
- The project supports dynamic script execution.
- That is inherently high-risk without strong sandboxing or isolation.

## Evidence in this repo
- Script execution via `ScriptTask` and `SecureScriptBase`.
- Script engines include Groovy and other JSR-223 languages.

## Why it matters for open source
- Users may mistakenly run untrusted scripts in production.
- A weak sandbox gives a false sense of safety.
- Security incidents disproportionately damage open source credibility.

## Options (presented for decision)
1) Remove from core and publish as experimental
   - Keep ScriptTask out of default distribution.
   - Pros: safer defaults.
   - Cons: less convenient for some use cases.
2) Harden with a real sandbox
   - Use Groovy's AST sandboxing or a proven security framework.
   - Pros: safer; still convenient.
   - Cons: more complex; may break scripts.
3) Isolate in a separate process
   - Run scripts in a separate JVM/container with restricted permissions.
   - Pros: strong boundary.
   - Cons: complexity and performance cost.
4) Keep but warn loudly
   - Explicit "trusted code only" warnings in docs and runtime.
   - Pros: minimal change.
   - Cons: relies on user discipline; still risky.

## Possible solution path
- Default to safe mode with strict limitations.
- Require explicit opt-in to any unsandboxed execution.
- Provide documented security tradeoffs and clear production guidance.

## Decision questions
- Is script execution a core feature or a convenience?
- What level of risk is acceptable for public users?
