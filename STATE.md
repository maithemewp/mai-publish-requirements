# State
Updated: 2026-12-08 by Claude (fleet pass, WordPress 7.2 check, 0.3.0 release)

## Now
- 0.3.0 is released (tag `0.3.0`): the Confirm severity, the EmbedCount rule, rule `detail` sentences, warnings as full sentences, plugin-update-checker 6.0. Smoke-tested in the block editor before release: with an EmbedCount Confirm rule, Cancel kept the draft ("You chose not to publish yet.") and Publish anyway published and showed the warning with its detail.
- Fleet pass on `develop` (2026-12-08): dev tools current, PHPStan at level 5, the fleet exclusion list, this file.
- `config.platform.php` is pinned to 8.2, matching `Requires PHP: 8.2`. Change both together or neither.
- Dev tools: PHPUnit 9.6, yoast/phpunit-polyfills 4, PHPStan 2.4 with wordpress-stubs 7.1. PHPUnit stays on 9.6 because WordPress's test library calls an API removed in PHPUnit 10.
- PHPStan baseline: 5 errors, all in `includes/Gate.php` (four are docblock types that disagree with the code around `warnings()`, `flag_notice()` and `$pending_warnings`, one is `MINUTE_IN_SECONDS` the stubs do not declare).
- `.distignore` and `.gitattributes` are byte-identical copies of the fleet list in mai-accordion. `docs/` no longer ships in the zipball.
- The committed `vendor/composer/installed.json` is now prod-only. Before this pass it was a dev install's copy.

## Next
- Look at the Gate.php docblock types the baseline hides.

## Blocked / waiting on
- Nothing.

## Verify
- PHPUnit: dev install in a throwaway copy, then `WP_TESTS_DIR=<lib> vendor/bin/phpunit`. 105 tests green on PHP 8.2, 8.3 and 8.4 (2026-12-08), and again on WordPress 7.2 on PHP 8.2 and 8.4 with no change. CI installs `latest`, so it is on 7.2 already. php-stubs/wordpress-stubs has no 7.2 release yet (newest v7.1.2). The bootstrap reads `tests/wp-tests-config.php` when present (git-ignored, machine-specific).
- `composer stan` after a dev install. Only errors not in the baseline fail.
- `php /tmp/dg-v1/bin/deployable-guard check --root=.` prints `OK: committed autoloader is deployable as-is.`
- CI: `ci.yml` runs tests on 8.2 and 8.3 and the deployable smoke on 8.2 to 8.4; `deployable.yml` and `phpstan.yml` come from the deployable-guard templates.
- `zsh ~/Plugins/.agents/audit.sh mai-publish-requirements` prints only the plugin name and the PHPUnit 11 major, which the WordPress test library blocks.

## Gotchas
- Nothing is enforced until a site registers rules through `mai_publish_requirements_rules`. A bare install gates nothing, and CI checks that.
- A local `tests/wp-tests-config.php` points `ABSPATH` at `/tmp/wordpress/`, which the OS clears. Point it at a stable WordPress copy, such as `~/.wp-test-libs/wordpress/`.
- Run tests and PHPStan in a throwaway copy. A dev install left in `vendor/` changes `vendor/composer/installed.json`.
- The working tree holds an old, untracked `vendor/maithemewp/deployable-guard`. It is ignored by git, so it never ships in a zipball. It is leftover from before the guard moved to bizbudding and can be deleted.
