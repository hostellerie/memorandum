> **Current maintenance baseline (October 2026):** Geeklog 2.2.2 minimum; PHP 5.6.40 minimum. Previous Geeklog 2.1.1 compatibility discussion is historical migration context, not a requirement for new changes. See [runtime support policy](../policy/geeklog-runtime-support-policy.md).

# Geeklog Multisite Development Principles

## Purpose

Multisite support is a development constraint that applies now, even though a dedicated Multisite Manager plugin is a later project.

Current plugin modernization should remain compatible with:

- **Geeklog 2.2.2 and later**
- **PHP 5.6.40 through PHP 8.1 (and later supported versions)**

## Core principle

A plugin must operate within the context of the current Geeklog site and must not assume that one installation equals one site.

Every plugin storing configuration, files or persistent state should define:

- site context;
- data isolation;
- configuration isolation;
- permissions context;
- installation behavior;
- upgrade and migration behavior.

## Site context

Use the configuration already selected by Geeklog for the active site.

Plugins should prefer site-scoped values such as:

```php
$_CONF['path_data']
$_CONF['path_html']
$_CONF['site_url']
$_CONF['site_admin_url']
```

rather than recreating host detection or maintaining a second site-selection mechanism inside each plugin.

## Bootstrap-critical site settings

Some multisite values are not ordinary runtime customizations. They must be resolved **before Geeklog initializes Core services**.

At minimum, treat these settings as bootstrap-critical when they vary by site:

```php
$_CONF['path_data']
$_CONF['path_log']
$_CONF['path_images']
$_CONF['images_url']
$_CONF['site_url']
$_CONF['site_admin_url']
```

Other installation-specific paths should follow the same rule when a Core service, cache, logger, template system, editor, media handler or plugin may initialize from them during bootstrap.

The active host/site context must therefore select these values early enough that every later Core component sees the final site-specific value on its first use.

Recommended order:

```text
HTTP_HOST / site selection
        ↓
site-specific bootstrap configuration
        ↓
final path_data / path_log / paths / URLs
        ↓
Geeklog Core initialization
        ↓
plugins and lib-custom.php
```

Do **not** defer bootstrap-critical overrides to `lib-custom.php` when the corresponding Core service may already have initialized.

For example, Geeklog 2.2.2 initializes `Geeklog\Log` from the current `$_CONF['path_log']` during `lib-common.php`. The logger keeps that directory in static state and does not normally reinitialize it later in the request. Changing `$_CONF['path_log']` afterwards can therefore produce inconsistent behavior: code reading `$_CONF['path_log']` may see the new site-specific path while `Geeklog\Log` still reads or writes through the path captured earlier.

This rule is about **initialization order**, not about duplicating multisite detection inside plugins. Plugins should still consume the already-selected site context rather than implement their own host routing.

## Persistent data isolation

Persistent files should derive their storage path from the current site's configuration.

Do not use one shared hard-coded directory for all sites unless shared data is an explicit feature.

See [`plugin-persistent-storage-guide.md`](plugin-persistent-storage-guide.md).

## Database isolation

Plugins must use the active Geeklog table definitions from `$_TABLES` and must not hard-code prefixes such as `gl_`.

Where a multisite installation uses separate tables or different prefixes, the plugin should follow the table mapping already established for the active site.

A plugin should not attempt to discover or modify another site's tables during normal frontend or administration requests.

Cross-site administration belongs in a dedicated master-site tool such as the planned Multisite Manager.

## Configuration isolation

Use Geeklog's configuration system where appropriate and ensure settings are read from the active site context.

Do not cache plugin configuration globally in a way that can leak values between sites in the same runtime or shared storage environment.

## Permissions

Permissions must always be evaluated in the active site's Geeklog security context.

A user being an administrator on one site must not implicitly grant access to another site's plugin data unless the multisite architecture explicitly defines that relationship.

## Installation and upgrades

Installation and upgrade routines should operate only on the current site's plugin state unless they are explicitly part of a master-site administration operation.

When migrating files or configuration:

- derive paths from the active site;
- avoid scanning sibling site directories;
- do not overwrite another site's data;
- make migrations repeatable where practical;
- log enough context to identify the affected site.

### Shared plugin files and staggered upgrades

A multisite installation may share one plugin directory while each site stores its own installed plugin version, configuration and persistent data.

In that situation, replacing the shared plugin files updates the executable code for every site immediately, but each site may complete its Geeklog plugin upgrade later and independently.

New plugin code must therefore remain operational with the previous supported persisted plugin state until the active site's upgrade has completed successfully.

Uploading new shared files must not require every site to run its migration at the same time.

The full policy, implementation patterns and release checklist are defined in [`plugin-shared-files-upgrade-safety.md`](plugin-shared-files-upgrade-safety.md).

## Compatibility layer

Current plugins may need compatibility code because Geeklog 2.2.2 do not expose exactly the same facilities.

Keep compatibility logic isolated where practical.

A recommended pattern is:

```text
feature detection
      ↓
newer Geeklog path when available
      ↓
legacy-compatible fallback when required
```

Avoid version checks when reliable feature detection is possible.

## Multisite Manager status

The future Multisite Manager is a separate concern.

Its purpose may include:

- registering secondary sites;
- enabling or disabling sites;
- managing site-specific configuration;
- provisioning database tables;
- reducing manual edits to `db-config.php` and `siteconfig.php`;
- reusing official Geeklog installation functions where possible.

It is not required before plugins can follow correct multisite principles.

## Testing baseline

A plugin claiming multisite-safe behavior should be tested with at least two site contexts that have different:

- `path_data` values;
- site URLs;
- plugin storage directories;
- database table mappings or prefixes where applicable.

Actions performed on site A must not alter site B's files, configuration or records.

For releases that change persistent plugin state, also test a staggered-upgrade scenario where both sites execute the new shared plugin files but only one site has completed the new plugin migration. The site still using the previous persisted state must continue to operate safely.

## Guiding principle

> Multisite safety should emerge from normal site-scoped plugin design, not from special-case fixes added after a plugin is complete.

## CLI bootstrap on PHP 8.x (2026-12-30)

Geeklog 2.2.2 accesses HTTP_USER_AGENT in system/classes/device.class.php (line 104) and REQUEST_URI in system/classes/url.class.php (line 355) without checking whether they exist. CLI scripts do not necessarily populate these keys. PHP 8 promotes undefined array key notices to warnings; Geeklog may abort bootstrap. A legacy CUSTOM_handleError requiring a fifth argument also fails under PHP 8, since Core passes only four arguments. Make the fifth argument optional and report blocking CLI errors to STDERR with a nonzero exit code. Do not suppress warnings.

For CLI-only plugin entry points, select the intended site explicitly before requiring lib-common.php. In Hello, the domain argument sets HTTP_HOST. Supply absent request-context keys before bootstrap, without overriding existing values:

```php
$cliDefaults = array(
    'HTTP_USER_AGENT' => 'Geeklog CLI',
    'REQUEST_URI' => '/',
    'REQUEST_METHOD' => 'GET',
    'SERVER_NAME' => $_SERVER['HTTP_HOST'],
    'SERVER_PORT' => '443',
    'REMOTE_ADDR' => '127.0.0.1',
    'HTTPS' => 'on',
);
foreach ($cliDefaults as $key => $value) {
    if (!isset($_SERVER[$key])) {
        $_SERVER[$key] = $value;
    }
}
```

These HTTPS defaults reflect the tested deployment, not a universal requirement: use the appropriate scheme and port for other installations. Never use synthetic CLI values as authentication or authorization evidence. Preserve site selection and site-scoped database mappings.

Production verification: PHP 8.1.34, ecologie-pratique.org, shared Geeklog installation. Initial run exited 1 on HTTP_USER_AGENT; supplying it exposed REQUEST_URI; supplying the seven defaults as environment variables produced start/finish messages and exit 0. Delivery counts and automatic execution on both sites still require validation. Hello workaround: [commit d0e81b4](https://github.com/hostellerie/hello/commit/d0e81b4ff7f57b0ed20961ea7609d42baf4abce3). The permanent Core fix should guard absent HTTP keys rather than requiring plugins to emulate browser requests.

For troubleshooting, temporarily capture stdout and stderr separately per site instead of redirecting to /dev/null; verify the PHP executable, exit status, site context and actual queue progress. A successful process exit does not by itself prove message delivery.
