# Geeklog runtime support policy (October 2026)

## Active baseline
- Geeklog **2.2.2** is the minimum supported Core release for new development and maintained plugins/themes. Do not require Geeklog 2.1.1 support.
- PHP **5.6.40** remains the minimum supported PHP runtime. Write syntax compatible with PHP 5.6, and validate on 5.6 and maintained PHP 8.x versions; PHP 8.1 and 8.3 are useful test targets. Do not confuse the Geeklog minimum with a PHP 8.1 minimum.
- Update native install metadata, compatibility callbacks, plugin.json, CI, README and release notes consistently when applying this policy.
- Continue preserving historical plugin configuration and persistent state during upgrades even though old Geeklog Core runtime support has ended. Shared-files multisite staggered upgrades must be safe across Geeklog 2.2.2 sites.
- Do not change historical release notes to imply a previously shipped release supported a different runtime. Historical migration guides may document Geeklog 2.1.1 but must clearly separate that history from the active baseline.

## Plugin independence and bootstrap safety (December 2026)

**Plugins must own their translations, configuration, business logic, persistent data and lifecycle.** Depend on supported public Geeklog APIs and documented integration contracts, not incidental Core internals, numbered language arrays or the order in which Core or other plugins initialize.

- Define every plugin-specific message in the plugin's own language files. Do not reference Core language arrays (such as `$LANG09` or `$LANG32`) or another plugin's translations from these resources. Use a local default locale for missing translations.
- Declare plugin-owned and API-required shared language/configuration globals explicitly when files may be included from function scope. Do not assume that `require_once` establishes global scope. Preserve Geeklog's documented configuration and message registration conventions.
- Keep unconditional bootstrap safe. No request-specific work, external provider calls or database operations requiring pending schema migrations at load time. Use lifecycle callbacks and runtime feature detection where appropriate.
- Use Geeklog's public APIs for authentication, authorization, CSRF, database access, configuration registration and lifecycle dispatch; do not reimplement shared security or bypass permissions in the name of independence.
- Other plugins are optional unless an explicit, documented hard dependency is genuinely necessary. Integrate via public services/contracts, detect availability, and degrade safely when a provider is missing or disabled. Never access another plugin's private tables or globals.
- Validate locale files in isolation from function scope, with Core translations absent and present; assert identical plugin messages and unchanged Core arrays. Include regression checks for bootstrap during install, upgrade, enable and disable, and verify lifecycle completion in a real Geeklog environment.

This is a binding Memorandum maintenance rule, not a new official Geeklog API. SearchRank 1.4.1 is the initial application: its 1.4.0 bootstrap could fail during the Geeklog 2.2.2 → 2.2.3 beta upgrade because of an unavailable Core translation. Apply the rule progressively when auditing maintained plugins; avoid unrelated refactors in urgent fixes.

## Release gate
Validate the installable archive, PHP 5.6 lint, PHP 8.x lint, fresh install, upgrade, enable/disable, uninstall, front-end rendering, isolated language resources and bootstrap independence, and shared-files multisite where applicable.
