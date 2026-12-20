# Survey agent boundaries

Use only environments the operator owns or is authorized to test. Keep configured domain allowlists; stop at CAPTCHA or authentication failures without bypass or evasion. In autonomous Swagbucks mode, resolve supported uncertain answers or wait for a phone answer; do not invent personal information or automatically skip unresolved surveys. Keep unapproved destinations blocked.

Keep API keys, credentials, profile data, SQLite files, screenshots and logs out of commits. Redact sensitive logs and retain screenshots only for stops or review. Keep prior answers separate from question mappings; do not reintroduce local personal-fact storage. ChatGPT sign-in supplies no account history or memory.

Preserve browser, extraction, normalization, storage, provider, decision, validation, execution, configuration and logging boundaries. Browser execution accepts structured actions only, never LLM reasoning. Prefer cached mappings. Send personal questions to the configured provider without requiring local personal facts, using only actually available context. Provider inputs contain the active normalized question, language hint, options and matrix rows; operational selection/classification may include bounded visible offer, reward/duration and completion/consent text. Exclude URLs, selectors, credentials and unrelated page content.

Test against local mock surveys only. Run `corepack pnpm check` for source/configuration changes and add focused coverage for changed behavior. Report actual results and blockers without weakening checks.
