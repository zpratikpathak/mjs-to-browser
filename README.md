<div align="center">

<img src="./assets/logo.svg" alt="mjs-to-browser logo" width="160" height="160" />

# mjs-to-browser

**Turn any npm package into a single, minified `<script>` you can drop into a web page.**

[![npm version](https://img.shields.io/npm/v/mjs-to-browser?color=cb3837&logo=npm)](https://www.npmjs.com/package/mjs-to-browser)
[![npm downloads](https://img.shields.io/npm/dm/mjs-to-browser?color=blue)](https://www.npmjs.com/package/mjs-to-browser)
[![Node.js](https://img.shields.io/node/v/mjs-to-browser?color=339933&logo=node.js&logoColor=white)](https://nodejs.org)
[![License](https://img.shields.io/npm/l/mjs-to-browser?color=yellow)](./package.json)
[![Release](https://img.shields.io/github/actions/workflow/status/zpratikpathak/mjs-to-browser/release.yml?branch=main&label=release&logo=github)](https://github.com/zpratikpathak/mjs-to-browser/actions/workflows/release.yml)
[![GitHub stars](https://img.shields.io/github/stars/zpratikpathak/mjs-to-browser?style=social)](https://github.com/zpratikpathak/mjs-to-browser)

[Quick start](#-quick-start) •
[Examples](#-examples) •
[Options](#%EF%B8%8F-options) •
[How it works](#-how-it-works) •
[Contributing](#-contributing)

</div>

---

## ✨ Why mjs-to-browser?

Many modern npm packages ship only as ES modules or CommonJS and don't publish a ready-to-use browser build. `mjs-to-browser` bundles the package and all of its dependencies into one minified file that sets a global variable, so you can use it with a plain `<script>` tag. No bundler config, no build step, and no global install.

- ⚡ **One command:** `npx mjs-to-browser <package>` and you're done.
- 📦 **Works with ESM, CommonJS, and mixed packages**, powered by [esbuild](https://esbuild.github.io/).
- 🌐 **Exposes a global:** the package's default export (or its namespace) is assigned to `globalThis`.
- 🏷️ **Smart naming:** global names and output file names are inferred, including for scoped packages.
- 🔒 **Safe by default:** installs run in an isolated temp project with lifecycle scripts disabled.
- 🛡️ **Non-destructive:** never overwrites an existing file unless you pass `--force`.

## 🚀 Quick start

> **Requires** [Node.js](https://nodejs.org) 20 or newer.

```sh
npx mjs-to-browser package-name
```

This creates `package-name.min.js` in the current directory. Load it in your page and use the inferred global:

```html
<script src="./package-name.min.js"></script>
<script>
  // The package's default export (or namespace) is now available globally
  console.log(window.PackageName);
</script>
```

The latest version is used when no version is given. You can pin an exact version:

```sh
npx mjs-to-browser package-name@1.2.3
```

## 📚 Examples

**Bundle the latest Fuse.js release**

```sh
npx mjs-to-browser fuse.js
# Creates fuse.js.min.js and exposes globalThis.Fuse
```

```html
<script src="./fuse.js.min.js"></script>
<script>
  const fuse = new Fuse(['apple', 'banana', 'cherry']);
  console.log(fuse.search('banan'));
</script>
```

**Custom global name and output path**

```sh
npx mjs-to-browser package-name@1.2.3 -o "vendor/package.js" --global PackageAPI
```

**Scoped packages get filesystem-safe output names**

```sh
npx mjs-to-browser @scope/my-lib@1.2.3
# Creates scope-my-lib.min.js and exposes globalThis.MyLib
```

**Replace an existing bundle**

```sh
npx mjs-to-browser fuse.js --force
```

## ⚙️ Options

```text
Usage: mjs-to-browser <name[@exact-version]> [options]

Options:
  -o, --output <path>  Output path (default: <package>.min.js)
      --global <name>  Browser global name (inferred by default)
      --force          Replace an existing output file
  -h, --help           Show this help
```

| Option | Description | Default |
| --- | --- | --- |
| `-o`, `--output` | Where to write the bundle | `<package>.min.js` |
| `--global` | Name of the global variable to assign | Inferred from the package name |
| `--force` | Overwrite the output file if it already exists | `false` |
| `-h`, `--help` | Print usage information | |

### Accepted package specs

| Spec | Supported |
| --- | :---: |
| `name` (latest version) | ✅ |
| `name@1.2.3` (exact version) | ✅ |
| `@scope/name` and `@scope/name@1.2.3` | ✅ |
| Tags (`name@next`) and ranges (`name@^1.0.0`) | ❌ |
| Aliases, git URLs, remote tarballs, local paths, workspace specs | ❌ |

## 🔍 How it works

1. **Resolve:** the package spec is validated, and only registry names with an optional exact version are accepted.
2. **Install:** the package is installed into a fresh temporary npm project using `npm install --ignore-scripts`.
3. **Bundle:** esbuild bundles the package into a minified IIFE that targets `es2020` for the browser platform.
4. **Expose:** the default export, or the full module namespace when there is no default, is assigned to `globalThis[<global>]`.
5. **Clean up:** the temporary project is removed and the bundle is written to disk with a short header naming the package and version.

## 🧩 Supported packages

ESM, CommonJS, and mixed-export packages are supported when esbuild can bundle their browser entry point.

The following are **not** supported at this time:

- Node.js built-in polyfills (`fs`, `path`, `crypto`, ...)
- Native addons and runtime filesystem access
- CSS and other asset imports
- Selecting a package subpath (for example `pkg/utils`)
- Source maps and configurable browser targets

Packages meant only for Node.js will fail with a clear esbuild diagnostic.

## 🔒 Security

Every package is installed into an isolated, temporary npm project with **lifecycle scripts disabled** (`--ignore-scripts`), and the project is deleted after bundling. This keeps dependency install scripts from running on your machine.

> [!WARNING]
> The generated bundle still contains third-party code. Treat it as untrusted and review it before shipping it to your users.

## 🛠️ Development

```sh
git clone https://github.com/zpratikpathak/mjs-to-browser.git
cd mjs-to-browser
npm install
npm test
```

The default test suite runs fully offline. Tests that hit the npm registry are opt-in:

```sh
MJS_TO_JS_NETWORK_TESTS=1 npm run test:network
```

### Project structure

```text
bin/            CLI entry point
lib/
  cli.js           Argument parsing and help text
  package-spec.js  Package spec validation and global name inference
  install.js       Isolated, script-free npm install
  bundle.js        esbuild bundling and banner generation
  run.js           Orchestrates the full pipeline
  errors.js        User-facing error types
test/
  unit/         Fast, offline unit tests
  integration/  End-to-end bundling against local fixtures
  network/      Opt-in tests against the live npm registry
```

## 🤝 Contributing

Contributions, bug reports, and feature requests are welcome!

1. Fork the repository and create a branch: `git checkout -b feat/my-feature`
2. Make your changes and add tests where it makes sense.
3. Run `npm test` and make sure everything passes.
4. Open a pull request describing what you changed and why.

Found a bug or have an idea? [Open an issue](https://github.com/zpratikpathak/mjs-to-browser/issues).

## 🚢 Releases

Releases are automated. When `package.json` changes on `main`, the [release workflow](./.github/workflows/release.yml) runs the tests, publishes the new version to npm with provenance, and creates a matching GitHub release.

## 📄 License

Distributed under the **ISC License**. See [`package.json`](./package.json) for details.

## 👤 Author

**Pratik Pathak**

- GitHub: [@zpratikpathak](https://github.com/zpratikpathak/)
- Website: [pratikpathak.com](https://pratikpathak.com)
- Run `npx pratikpathak -y` to learn more about me

---

<div align="center">

If this project saves you time, please consider giving it a ⭐ on [GitHub](https://github.com/zpratikpathak/mjs-to-browser)!

</div>
