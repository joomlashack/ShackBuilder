ShackBuilder Developer Guide
============================

This guide is for people working on ShackBuilder itself. To use the
builder from an extension repo, see [README.md](README.md).

ShackBuilder is a set of [Phing](https://www.phing.info/) 3 build files
and custom PHP tasks. It never builds itself. Each Joomlashack extension
repo holds a copy of `src/clients/build.xml`, and that file imports the
build files from a local ShackBuilder checkout.

## Contents
* [Setting up](#setting-up)
* [Repository layout](#repository-layout)
* [How a build runs](#how-a-build-runs)
* [Targets](#targets)
* [Recursive builds](#recursive-builds)
* [Custom tasks](#custom-tasks)
* [Tests](#tests)
* [Conventions](#conventions)
* [Releasing ShackBuilder](#releasing-shackbuilder)
* [Gotchas](#gotchas)

## Setting up
You need PHP 8.4 or later and Composer. Node.js is needed too: builds
use the `sass` and `lessc` commands to compile SCSS and LESS files, and
the tests for that run the same commands.

```shell
composer install   # phing, PHPUnit, JShrink and the PSR-4 autoloader
npm install        # sass and less, used by the SCSS/LESS tests
composer test      # run the whole suite
```

`composer install` is required, not optional. `src/build.xml` loads the
custom tasks through `vendor/autoload.php`, so a checkout without
`vendor/` can't build anything.

To try a change against a real extension, point that extension's
`build.properties` at your checkout (`builder.path=/path/to/ShackBuilder`)
and run `phing` there. Copy `global.dist.properties` to
`global.properties` for settings shared by every extension on your machine.
`global.properties` is gitignored.

## Repository layout
```
src/
  build.xml             Main entry: properties, task registration, composer/manifest loading
  build-include.xml     Lightweight entry for include-only repos (target: copy)
  clients/
    build.xml           Copied into every extension repo's root
    build.dist.properties  Template for an extension's build.properties
  projects/             Every *.xml here is imported by build.xml
    packager.xml        Packaging, versions, pre-build (SCSS/LESS/JS), templates
    development.xml     merge-languages
  tasks/                Custom Phing tasks (namespace ShackBuilder\Tasks)
tests/
  bootstrap.php         Phing::startup() so a bare Project can load default tasks
  Support/              Base test cases and helpers
  Unit/                 Tasks run in-process
  Integration/          Real phing runs against throwaway extension repos
global.dist.properties  Template for global.properties
```

## How a build runs
When someone runs `phing build` in an extension repo:

1. **Client `build.xml`** (the copy in the extension repo) loads
   `./build.properties`. It fails if `builder.path` is missing, then
   imports `${builder.path}/src/${builder.type}.xml`. `builder.type`
   defaults to `build`. Include-only repos set it to `build-include`.
2. **`src/build.xml`** does the following:
   - loads `global.properties`, if it exists
   - sets defaults (`builder.thread.count=2`, `project.hasFreeVersion=1`,
     `builder.debug=0`)
   - sets `capabilities.parallel` from `extension_loaded('pcntl')`
   - registers the autoloader and the custom tasks with `<taskdef>`
   - loads `${home.path}/.composer/vendor/autoload.php` if it exists (for a
     globally installed JShrink)
   - `propertiesFromComposer` reads `composer.json` into `composer.*` and
     sets `project.type` (`plg`, `com`, `mod`, …)
   - finds the free source path for pro builds (see
     [Free/Pro builds](#freepro-builds))
   - decides whether this is a direct build or a sub-build (see
     [Recursive builds](#recursive-builds))
   - finds the manifest by trying, in order, `src/<element-short>.xml`,
     `src/<project.type>_<element-short>.xml` and `src/templateDetails.xml`
   - loads the manifest with `xmlproperty` (`prefix="manifest"`,
     `keepRoot="false"`, `collapseAttributes="true"`). For example,
     `<alledia><scss destination="x">` becomes
     `manifest.alledia.scss.destination`.
   - `getRelatedExtensions` and `getIncludes` read the `<alledia>` block
     into `project.relatedExtensions` and `project.includes`
   - imports `src/projects/*.xml`

### Property precedence
Phing properties can't be changed once set, unless a task says so with
`override="true"`. So the first value set wins:

1. `-D` on the command line
2. The extension's `build.properties`
3. ShackBuilder's `global.properties`
4. Defaults in `src/build.xml`

Keep this in mind when adding a default. Set it with a plain
`<property>` after `global.properties` has loaded, and users can still
override it.

### Important properties
| Property | Set by | Meaning |
|---|---|---|
| `builder.path` | client `build.properties` | ShackBuilder checkout |
| `project.path` | `build.xml` (`project.basedir`) | Extension repo root |
| `project.source.path` | `build.xml` | `${project.path}/src` |
| `project.free.source.path` | `build.xml` | Free repo's `src/` for pro builds, otherwise `project.source.path` |
| `project.type` | `PropertiesFromComposerTask` | Short type: `plg`, `mod`, `com`, `tpl`, `lib`, `pkg`, `file`, `cli` |
| `project.name.short` / `project.name.long` | `build.xml` | `composer.extra.element-short` / `composer.extra.element` |
| `project.manifest` | `build.xml` | Path to the primary manifest |
| `packages.path` | `build.xml` | `${project.path}/packages` (direct builds only) |
| `packages.tmp.path` | `build.xml` or `-D` | Staging folder that gets zipped |
| `buildingdirectly` | `build.xml` | `1` unless `packages.tmp.path` was passed in |
| `capabilities.parallel` | `build.xml` | `pcntl` loaded. Pass `-Dcapabilities.parallel=0` to force serial runs |
| `project.relatedExtensions` | `RelatedExtensionsTask` | Comma list of related extension names, plus `.<name>.element` / `.<name>.updateversion` |
| `project.includes` | `IncludesTask` | Comma list of includes, plus `.<name>.<attribute>` |
| `project.<Name>.path` | user properties | Local clone of another repo (related extension, include, free version, ShackInstaller) |

Set `builder.debug=1` to keep `packages/tmp` and dump every property to
`package.properties` (or `standards.properties`) in the extension repo.
This is usually the fastest way to see what a build actually had.

## Targets
Public targets (shown by `phing -l`):

| Target | File | Purpose |
|---|---|---|
| `build` (default) | packager.xml | Package the current manifest version |
| `build-new` | packager.xml | Prompt for release type, bump version and dates, then package |
| `set-version` | packager.xml | Same as `build-new` without packaging |
| `version` | packager.xml | Echo version and creation date |
| `update-creation` | packager.xml | Set `<creationDate>` to today |
| `pre-build` | packager.xml | Compile SCSS/LESS and minify/merge JS in the source tree |
| `merge-languages` | development.xml | Merge free and `.pro` language files into `packages/dev` |
| `copy-language` | build.xml | Copy a language's files under a new language code |
| `standards` | build.xml | Normalize `composer.json` and manifests |
| `copy` | build-include.xml | Copy an include repo's source into `packages.tmp.path` |

Hidden targets are only called from other targets: `package`,
`build-tmp`, `pack-related-extensions`, `pack-includes`,
`set-version-related-extensions`, `compile-scss-file`,
`compile-less-file`, `merge-language-files`, `build-template`,
`build-assets`, `prompt-new-version`, `prompt-new-dev-version`,
`merge-languages-subtask`.

### The `package` target
`build` and `build-new` both call `package` through `phingcall`, with
`package.file=<element>_<license>_<version>.zip`. The order of the steps
matters, because later copies overwrite earlier ones:

1. Delete any old zip and recreate `packages.tmp.path`.
2. Run `pre-build`. Compiled CSS and minified JS are written into the
   **source tree** (`project.source.path`), not into tmp. They reach the
   package in the source copy in step 5.
3. If the manifest has a `<scriptfile>`, copy ShackInstaller's `src/`
   (into `admin/` for components) and its `media/` into `media/`.
4. Copy includes (`pack-includes`).
5. For templates, run `build-template`. Otherwise:
   - copy the free source (if `project.hasFreeVersion=1`)
   - for pro builds, copy the pro source over it, then merge
     `*.pro.*` language files in every language folder
     (`admin/language` and `site/language` for components)
6. Build related extensions into `extensions/<name>` (`pack-related-extensions`).
7. Only when `buildingdirectly=1`: zip, optionally move the zip to
   `project.movePackageTo`, then delete tmp (or dump properties in debug
   mode).

### Free/Pro builds
When `composer.extra.package-license` is `pro` and
`project.hasFreeVersion=1`, `build.xml` needs
`project.<composer.extra.name>.path` and fails without it. The free
repo's `src/` is copied first and the pro `src/` over it. Then
`MergeFilesTask` appends each `xx.pro.ini` file to its `xx.ini`
counterpart and deletes the `.pro` file. A pro file without a free
counterpart is left as it is.

## Recursive builds
Related extensions and includes live in their own repos and are built by
starting a new phing process:

```
pack-related-extensions:
  phing -f <project.Name.path>/build.xml build
        -Dpackages.tmp.path=<tmp>/extensions/<Name>
        -DignoreRelatedExtensions=<parent's project.relatedExtensions>

pack-includes:
  phing -f <project.Name.path>/build.xml copy
        -Dpackages.tmp.path=<tmp>/<destination>
        -Dproject.type=<parent's type> -Dinclude.source=<source or src/>
```

* Passing `packages.tmp.path` is what makes the child a sub-build
  (`buildingdirectly=0`), so it stages files and doesn't zip.
* `ignoreRelatedExtensions` stops the child from building extensions the
  parent already builds, which would otherwise loop or duplicate work.
* A related extension that already exists under `<tmp>/extensions/<Name>`
  (for example, one embedded in the free repo's `src/extensions`) is
  skipped as "pre-packed".
* The child runs whichever `phing` is first on `PATH`, which isn't
  necessarily the one running the parent. The integration tests put
  `vendor/bin` first on `PATH` for this reason.

### Parallelism
When `capabilities.parallel` is true, the two loops use `foreachParallel`
(`ForeachParallelTask`) instead of `foreach`. This is a modified copy of
Phing's `ForeachTask`, because the core class keeps its members private.
It builds one `PhingCallTask` per item, then `pcntl_fork()`s up to
`builder.thread.count` children at a time. A child that throws exits
with 1, and the parent then fails the build with "A parallel task
failed". Items run in no fixed order, so only use it for independent
work.

## Custom tasks
| Task (taskdef name) | Class | Used for |
|---|---|---|
| `propertiesFromComposer` | `PropertiesFromComposerTask` | Flatten `composer.json` into properties, validate `type`, set `project.type`. Rewrites dotted types (`joomla.plugin`) to dashed ones in place. |
| `getRelatedExtensions` | `RelatedExtensionsTask` | `<alledia><relatedExtensions>` → `project.relatedExtensions` |
| `getIncludes` | `IncludesTask` | `<alledia><include>` → `project.includes` and their attributes |
| `setVersion` | `SetversionTask` | Bump `<version>` in a manifest (major/minor/bugfix/a/b/rc/custom/stable) |
| `mergeFiles` | `MergeFilesTask` | Append `*.pro.*` files to their free counterparts |
| `mergeMinify` | `MergeMinifyTask` | `<alledia><minify>`: JShrink single scripts and merged bundles |
| `foreachParallel` | `ForeachParallelTask` | Forked `foreach` |
| `copyLanguage` | `CopyLanguageTask` | `copy-language` target |
| `standardsFixes` | `StandardsFixesTask` | `standards` target |
| `templateDetails` / `templateVersion` | `TemplateDetailsTask` / `TemplateVersionTask` | Wright template builds |

`TraitShack` holds the shared helpers:
* `$types` (composer type → prefix) and `$extensionTypes` (manifest
  type → prefix)
* `getProperty($name, $default)`: if `$name` is unset, tries `$default`
  as a property name, then as a literal value
* `setProperty()`, and `setProperties()`, which flattens nested arrays
  into dotted names
* `throwError()`: logs at error level, then calls **`die(1)`**
* `tryXmlFunctions()`: runs a callable with libxml internal errors on
  and stops the build on any XML error
* `findManifestFile()`, `findRegexStrings()`, and `initProjectTask()`,
  which creates a core Phing task (such as `append`) inside a custom task

### Adding a task
1. Create `src/tasks/FooTask.php` in namespace `ShackBuilder\Tasks`,
   extending `Phing\Task` (add `use TraitShack;` if you need the
   helpers). Composer's PSR-4 autoloader picks it up, so there's no
   `composer dump-autoload` to run.
2. Add attribute setters (`setFoo()` maps to `foo="..."`) and `main()`.
3. Register it in `src/build.xml`:
   `<taskdef name="foo" classname="ShackBuilder\Tasks\FooTask"/>`.
4. Write unit tests for the success paths, and integration tests for any
   `throwError()` path (see below).
5. If it reads a new manifest or `composer.json` setting, document that
   setting in README.md.

Error handling isn't consistent across the existing tasks. Most use
`throwError()` (log and `die(1)`). `RelatedExtensionsTask` and
`IncludesTask` throw a plain `Exception` from `setFile()`.
`CopyLanguageTask` logs an invalid language code and returns without
failing. For new code, use `throwError()` so the message and exit code
match the rest of the builder.

## Tests
```shell
composer test                     # everything
composer test:unit                # tests/Unit
composer test:integration         # tests/Integration
vendor/bin/phpunit --filter Name  # one test or class
SHACKBUILDER_KEEP_TMP=1 vendor/bin/phpunit --filter Name   # keep the temp folders
```

`phpunit.xml.dist` sets `failOnWarning`, `failOnNotice`,
`failOnDeprecation` and `failOnRisky`, so any PHP warning or deprecation
fails the suite.

Every test case extends `Support\TestCase`, which creates a fresh
`$this->tmpPath` (realpath'd, so `/var` → `/private/var` on macOS doesn't
break comparisons) and removes it afterwards. `writeFile()` and
`readFile()` take paths relative to it.

### Unit tests (`tests/Unit`, `Support\TaskTestCase`)
These create a bare `Phing\Project` with a `LogCollector` listener and a
dummy `Target`, then drive a task directly:

```php
$task = $this->createTask(MergeFilesTask::class);
$task->setBasePath($this->tmpPath . '/en-GB');
$task->setPattern('.pro.');
$task->setReplace('.');
$task->main();

$this->assertStringContainsString('Merged files', $this->logs->getText());
```

Use `$this->setProperties([...])` to fake the properties `build.xml`
would have set. **You can't test error paths here**, because
`throwError()` calls `die(1)` and would end PHPUnit itself.

### Integration tests (`tests/Integration`, `Support\PhingTestCase`)
These run `vendor/bin/phing` in a subprocess against throwaway repos:

* `setUp()` creates `$this->builderPath`, a builder copy that symlinks
  `src/` and `vendor/` and has no `global.properties`, so your machine's
  settings never leak into a test.
* `createExtension($folder, $options)` writes a complete extension repo:
  the client `build.xml`, `build.properties`, `composer.json`, a manifest
  and any extra `files`. The docblock lists every option (`type`,
  `license`, `alledia`, `properties`, `composer`, …).
* `runPhing($path, $args, $input, $withNode)` runs phing and returns a
  `PhingResult` (`exitCode`, combined `output`). `$input` answers
  `<input>` prompts, one per line. `PATH` is limited to `vendor/bin`,
  PHP and the system folders, unless `$withNode` adds ShackBuilder's
  `node_modules/.bin` and your full `PATH` (needed for sass and lessc).
  `LC_ALL` is fixed to `en_US.UTF-8` because creation dates use the
  locale's date format.
* `createBuildFile($folder, $targets)` writes a stand-alone build file
  that registers every `src/tasks/*Task.php`. Use it to test a task's
  error paths in a real process. Task names there come from the class
  name (`MergeMinifyTask` → `mergeMinify`, `RelatedExtensionsTask` →
  `relatedExtensions`), so some differ from the names in `src/build.xml`.
* Assertions: `assertBuildSucceeded()`, `assertBuildFailed($result, $message)`,
  `zipEntries($zip)` (sorted file list), `zipContent($zip, $entry)`.

```php
$path = $this->createExtension('Foo', [
    'alledia' => '<minify><script>media/a.js</script></minify>',
    'files'   => ['src/media/a.js' => "var a = 1;\n"],
]);
$result = $this->runPhing($path, ['build']);

$this->assertBuildSucceeded($result);
$this->assertContains('media/a.min.js', $this->zipEntries($path . '/packages/plg_system_foo_free_1.2.3.zip'));
```

More conventions:
* Behaviour that depends on parallelism takes a `parallelProvider` and
  passes `-Dcapabilities.parallel=0|1` (see `RelatedBuildTest`).
* `ForeachParallelTaskTest` is marked `#[RequiresPhpExtension('pcntl')]`.
* SCSS/LESS tests call `requireSass()` / `requireLessc()`, which skip the
  test when the tool is in neither `node_modules/.bin` nor `PATH`.

## Conventions
* Every PHP file starts with the standard GPL header block
  (`@package ShackBuilder`, `@copyright <first year>-<current year>`).
  Copy it from an existing file.
* PHP: 4-space indents, PSR-12-style braces, aligned `=` in blocks of
  assignments. New code may use PHP 8.4 features, because that is the
  minimum version.
* Build XML: start `<fail>` messages with `-` and a newline
  (`<fail>-\nMessage</fail>`), which keeps phing's output readable. Use
  `override="true"` whenever a target that runs more than once (from
  `foreach`) reassigns a property.
* Keep README.md (users), DEVELOPMENT.md (maintainers) and CLAUDE.md (AI
  assistants) in step when behaviour changes.
* When a new manifest feature would be silently ignored by older
  builders, say so in README.md with the minimum ShackBuilder version
  (see the `<less>` section).

## Releasing ShackBuilder
1. Bump the version in **all three** places:
   - `src/build.xml`: `builder.version`
   - `src/build-include.xml`: `builder.version`
   - `src/clients/build.xml`: `builder.version.client`
2. If the required tool versions changed, update the Requirements
   section of README.md.
3. Run `composer test`.
4. Commit as `Release vX.Y.Z` (pre-releases use `vX.Y.ZbN`), with a
   bulleted summary of the changes in the commit body.
5. Tag the commit `vX.Y.Z` and push the commit and the tag.

Extension repos only pick up a new `src/clients/build.xml` when someone
copies it in again. Everything else takes effect as soon as the local
checkout is updated.

## Gotchas
* **`die(1)` in tasks.** See [Unit tests](#unit-tests-testsunit-supporttasktestcase).
  It also means a failing task inside a `foreachParallel` child ends only
  that child. The parent sees the non-zero exit code and fails the build.
* **Unexpanded properties.** Phing passes `${foo}` through literally when
  `foo` is unset. `RelatedExtensionsTask` and `IncludesTask` treat an
  ignore list starting with `$` as empty, and `build-include.xml` resets
  an `include.source` that contains `${`. Do the same for any attribute
  that may reference an optional property.
* **`phingcall` inherits properties.** Properties set in the caller are
  already set in the called target, and so can't be changed there without
  `override="true"`.
* **Timezone.** `update-creation` sets `date.timezone` to
  `America/New_York` before `tstamp`, so creation dates follow US Eastern
  time wherever the build runs.
* **`build` without a version.** If the manifest has no `<version>`,
  `build` packages it as `0.0.0`.
* **Related extension manifests.** `set-version-related-extensions` looks
  for `<element>.xml`, then `mod_<element>.xml`, then `templateDetails.xml`
  under `src/extensions/<Name>` (or tmp). If none exists, it only logs a
  warning, and that extension's version is not bumped.
* **Composer type rewrite.** `propertiesFromComposer` rewrites
  `composer.json` in place when `type` uses dots. This happens on every
  target, not only `standards`.
