
# Vectom Core
===========
NPM MODULE = https://www.npmjs.com/package/vectom-core
Vectom Core is a small, focused Discord bot framework and project scaffold tool.
It provides a lightweight `VectomClient` wrapper around `discord.js`, a tiny
command decorator helper, and a CLI generator that scaffolds bot projects
quickly with sensible defaults.

Goals
-----
- Make building a Discord bot simple and predictable.
- Provide an easy-to-use CLI to scaffold new projects (`npx vectom-core`).
- Keep the core library minimal so you can extend it as needed.

Features
--------
- `VectomClient` — simple client wrapper that manages command registration
	and interaction routing.
- `command()` decorator helper for consistent command definitions.
- CLI generator that creates a ready-to-run project (JavaScript or TypeScript)
	including `package.json`, `tsconfig.json` (for TS), `.env`, basic command and
	event files.

Quick start
-----------
Local development (from repository root):

```bash
# build core and cli
npm run build

# run the CLI locally via npx with the packed tarball
npm pack
npx ./vectom-core-1.0.0.tgz
```

Install from npm (after publishing):

```bash
npx vectom-core
```

Usage
-----
The CLI walks you through creating a new bot project. After creation:

```bash
cd your-bot
npm start
```

API
---
Exported modules in `src`:

- `VectomClient` — extends `discord.js` Client and provides `command()`
	registration and a `start(token)` helper.
- `command(data)` — returns the command definition object (thin helper).
- `Logger` — tiny logging helpers (`success`, `error`, `warn`, `info`).
- `hasPermission(member, key)` — permission helper mapping common keys.

Publishing tips
---------------
- Bump the package `version` in `package.json` before publishing.
- Ensure `dist/` and `cli/dist/` are present (run `npm run build`).
- Use `npm publish --access public` for public packages.

Contributing
------------
Contributions are welcome. Please open issues for bugs or feature requests.
Keep changes focused and add tests or examples where appropriate.

License
-------
MIT

---
If you want, I can also:

- Wire `commandType` and `features` choices into the CLI scaffold output.
- Add `.gitignore` and a basic `README` template for generated projects.
- Remove inline comments from sources (tell me which files to process).

