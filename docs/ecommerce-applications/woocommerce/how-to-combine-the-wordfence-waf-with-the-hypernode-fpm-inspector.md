---
myst:
  html_meta:
    description: Combine the Wordfence WAF with the Hypernode FPM Inspector.
    title: How to combine Wordfence WAF with the FPM Inspector? | Hypernode
---

# How to Combine the Wordfence WAF With the Hypernode FPM Inspector

If you run a WordPress website or WooCommerce store on Hypernode and want to use the Wordfence Web Application Firewall (WAF) in **Extended Protection** mode, follow the steps below to combine the Wordfence WAF with the Hypernode FPM Inspector.

In Extended Protection mode, Wordfence loads its firewall on every PHP request through the PHP setting `auto_prepend_file`. The Hypernode FPM Inspector runs on every PHP request as well, to collect request data for platform monitoring. The FPM Inspector is part of the Hypernode platform: it lives under `/usr/lib/hypernode/` and is installed and maintained by Hypernode, so there is nothing to install or enable yourself. PHP supports only one `auto_prepend_file` directive, so only one of the two can be set as the prepend file. By loading the FPM Inspector from the Wordfence WAF file, both Wordfence protection and Hypernode monitoring stay active.

This guide assumes Wordfence is installed and the firewall optimization has been completed in the WordPress admin, so that the files `wordfence-waf.php` and `.user.ini` exist in the WordPress installation directory. Run all commands as the `app` user over SSH.

## 1. Check the active PHP version

Run the following commands:

```bash
hypernode-systemctl settings php_version
php -v
```

The first command displays the PHP version configured on the Hypernode, the second displays the PHP CLI version. If you use one of the [alternative PHP versions](../../hypernode-platform/php/how-to-use-alternative-php-versions.md) for this vhost, check which PHP version your WordPress website actually uses, and use that version's binary in the steps below.

## 2. Check the Wordfence WAF file

```bash
cat /data/web/wordpress/wordfence-waf.php
```

Check whether the FPM Inspector is already being loaded. If the line from step 3 is already present, you are done and no changes are needed.

If your WordPress installation lives in a subdirectory instead of the document root, use that directory, for example `/data/web/public/blog/wordfence-waf.php`.

## 3. Load the FPM Inspector from the Wordfence WAF file

Open `/data/web/wordpress/wordfence-waf.php` and add the following line directly below the opening `<?php` tag, if it is not already present:

```php
require_once '/usr/lib/hypernode/fpm-inspector/prepend.php';
```

The top of the file then looks like this:

```php
<?php
require_once '/usr/lib/hypernode/fpm-inspector/prepend.php';

// Before removing this file, please verify the PHP ini setting `auto_prepend_file` does not point to this.
```

Leave the rest of the file unchanged: Wordfence loads its own firewall bootstrap further down.

```{note}
Wordfence regenerates `wordfence-waf.php` every time the firewall is optimized, for example when you switch the WAF server configuration or remove and re-enable Extended Protection. After such an action, check that the `require_once` line from step 3 is still present and re-add it if needed.
```

## 4. Check the `auto_prepend_file` directive in `.user.ini`

When you optimized the Wordfence firewall, Wordfence wrote the following block to `/data/web/wordpress/.user.ini`:

```ini
; Wordfence WAF
auto_prepend_file = '/data/web/wordpress/wordfence-waf.php'
; END Wordfence WAF
```

Verify this directive is present and active, and make sure there is only **one** active `auto_prepend_file` directive in the file. Commented-out duplicates (lines starting with `;`) are harmless.

PHP reads `.user.ini` files per directory, starting from the directory of the executed script up to the document root. A `.user.ini` in the WordPress installation directory therefore applies to the entire WordPress site. See [How to override PHP settings](../../hypernode-platform/php/how-to-override-php-settings.md) for details.

```{note}
As with any PHP-FPM setup, a `php_admin_value[auto_prepend_file]` directive in an FPM pool configuration would take precedence over `.user.ini` and cannot be overridden from your site. On stock Hypernodes this does not apply, but it is the first thing to check if the setting refuses to take effect.
```

## 5. Validate and restart the PHP workers

Run the following command:

```bash
php -l /data/web/wordpress/wordfence-waf.php && hypernode-servicectl restart php8.4-fpm
```

Use the `php` binary if the CLI version matches the PHP version of your website. Otherwise use the version-specific binary, for example `php8.4` for PHP 8.4. Match the service name in the restart command to your PHP version as well, for example `php8.3-fpm` for PHP 8.3.

If the syntax check passes, the PHP-FPM service restarts with fresh workers. PHP-FPM caches `.user.ini` settings, which is why a restart is needed for the change to take effect. Requests that are in flight during the restart may be briefly interrupted.

## 6. Verify the configuration

- Verify that the website and the WordPress admin work as expected.
- In Wordfence → Firewall, verify that the protection level shows **Extended Protection**. If it still shows Basic WordPress Protection, wait up to five minutes: `.user.ini` changes are cached (the default `user_ini.cache_ttl` is 300 seconds), and step 5 clears that cache.
- Verify that the Hypernode FPM Inspector is still collecting data.
- Check the PHP-FPM and application logs for errors.

If anything fails to load, the quickest rollback is to remove the `require_once` line added in step 3 and restart the PHP-FPM service again with `hypernode-servicectl restart php8.4-fpm`.
