# Migration guide for AI agents: 0.25 (ESLint + Prettier) → 0.26 (oxlint + oxfmt)

This guide tells an AI agent how to move a project from `@touch4it/eslint-config-sandokan` 0.25.x to 0.26.0. Follow the steps in order and run every check. Stop and ask the user when a step says so.

## What changed

| | 0.25.x | 0.26.0 |
|---|---|---|
| Linter | ESLint 9, `eslint.config.mjs` | oxlint, `oxlint.config.mts` |
| Formatter | Prettier, `.prettierrc.yaml` | oxfmt, `oxfmt.config.mts` |
| React config | `@touch4it/eslint-config-sandokan/react` | `@touch4it/eslint-config-sandokan/react/oxlint` + `@touch4it/eslint-config-sandokan/react/oxfmt` |
| Angular config | `@touch4it/eslint-config-sandokan/angular` | `@touch4it/eslint-config-sandokan/angular/oxlint` + `@touch4it/eslint-config-sandokan/angular/oxfmt` + `@touch4it/eslint-config-sandokan/angular/eslint-templates` for `.html` |
| Prettier config | `@touch4it/eslint-config-sandokan/prettier` | removed, use the oxfmt config |
| TypeScript config | `@touch4it/eslint-config-sandokan/typescript` | same, plus `allowUnusedLabels: false` |
| Type-aware rules | typescript-eslint | `tsrs`, React only |

The exports `./react`, `./angular` and `./prettier` no longer exist. Importing them fails.

## 1. Inspect the project

1. Read `package.json` and find the sandokan version. Continue only if it is 0.25.x or older.
2. Find which config the project uses: look for `@touch4it/eslint-config-sandokan/react` or `/angular` in `eslint.config.*`.
3. Read the whole `eslint.config.*`. List everything it adds on top of sandokan: extra plugins, rules, `files` overrides and `ignores`.
4. Find every place that runs or configures ESLint or Prettier: `package.json` scripts, `lint-staged`, husky hooks, CI files (`.gitlab-ci.yml`, `.github/workflows/*`), `.vscode/settings.json`, `.vscode/extensions.json`, `.idea/`, and other tools such as knip (`knip.json`) or `vite-plugin-checker` (`vite.config.*`). Also look at `include` in every `tsconfig.json`, which often lists `eslint.config.mjs`, and at docs for agents and people (`AGENTS.md`, `CLAUDE.md`, `README.md`) that name ESLint commands or files.
5. Find leftovers in the package manager config: `overrides` and `resolutions` in `package.json`, `pnpm.overrides`, and `overrides`, `catalog` or `publicHoistPattern` entries in `pnpm-workspace.yaml` that name ESLint, Prettier or their plugins.
6. If the project is a monorepo, follow [Monorepos](#monorepos) as well.
7. If the project has its own config package that wraps sandokan (for example `@company/eslint-config-sandokan`), follow [Shared config packages](#shared-config-packages) as well.
8. Find suppressions in every form: ESLint bulk suppressions (`eslint-suppressions.json`, scripts with `--suppress-all`, `--suppress-rule` or `--prune-suppressions`), baseline files of tools that wrap ESLint, and `eslint-disable` comments. List them per file and rule. [Migrate suppressions](#migrate-suppressions) tells you what to do with them.

Port everything from step 3 to the new config, the same way the old config extended sandokan. Do not drop a plugin, rule or override. [Project plugins and rules](#project-plugins-and-rules) explains how.

### Questions before you start

Ask the user these questions before step 2. Show the numbers you found.

1. **Type-checked rules from plugins.** List the rules from step 3 whose plugin marks them with `meta.docs.requiresTypeChecking` (for example most of `eslint-plugin-rxjs-x` and about 57 rules of `eslint-plugin-sonarjs`). oxlint cannot run them: JS plugins get no TypeScript program, and `--type-aware` gives types only to native rules. Ask whether to:
   - keep them in ESLint with `projectService`. The project keeps every check, and lint stays slower because ESLint builds the TypeScript program. In React, this means React keeps ESLint too.
   - drop them. Lint runs on oxlint only and is fast. Name the checks that are lost, for example `rxjs-x/no-unsafe-takeuntil` and `rxjs-x/no-nested-subscribe`, which catch memory leaks.
2. **Editors.** Ask which editors the team uses, see [Editors: format on save](#editors-format-on-save).

## 2. Update dependencies

Use the project's package manager. The commands below use npm.

React:

```sh
npm install @touch4it/eslint-config-sandokan@0.26.0 oxlint oxfmt --save-dev
npm install tsrs@0.25.0-ts7.1.0-beta --save-dev --save-exact
npm uninstall eslint prettier prettier-plugin-curly prettier-plugin-packagejson
```

Angular:

```sh
npm install @touch4it/eslint-config-sandokan@0.26.0 eslint oxlint oxfmt --save-dev
npm uninstall prettier prettier-plugin-curly prettier-plugin-packagejson
```

- Install `tsrs` with exactly this version. A different version makes npm fail with `ERESOLVE`. Do not install `oxlint-tsgolint`.
- Angular keeps `eslint`, because oxlint cannot lint Angular templates.
- Uninstall only packages the project lists in `package.json`. Keep `eslint` in a React project only if the user decided in step 1 to keep extra ESLint rules.
- Remove the leftovers from step 1.5. A stale override pins a package that no longer exists, or pulls it back in.
- `prettier-plugin-packagejson` sorted the keys in `package.json`. If the project relied on it, ask the user whether to add `sort-package-json` instead.
- The installer may run the `prepare` script (husky). It writes `core.hooksPath` to `.git/config`, which `git diff` does not show. Check `git config core.hooksPath` after the install.
- oxlint, oxfmt and tsrs ship a native binary per platform as optional dependencies. Check that the lockfile contains the Linux binaries CI needs, not only the one for the local machine. If they are missing, CI fails with `Cannot find native binding`. Regenerate the lockfile from scratch if needed.

## 3. Replace config files

### React

Create `oxlint.config.mts`:

```ts
import sandokan from '@touch4it/eslint-config-sandokan/react/oxlint';
import { defineConfig } from 'oxlint';

export default defineConfig({
  extends: [sandokan],
  env: sandokan.env,
  settings: sandokan.settings,
});
```

Create `oxfmt.config.mts`:

```ts
export { default } from '@touch4it/eslint-config-sandokan/react/oxfmt';
```

Delete `eslint.config.*` and `.prettierrc*`.

### Angular

Create `oxlint.config.mts`:

```ts
import sandokan from '@touch4it/eslint-config-sandokan/angular/oxlint';
import { defineConfig } from 'oxlint';

export default defineConfig({
  extends: [sandokan],
  env: sandokan.env,
  ignorePatterns: sandokan.ignorePatterns,
});
```

Create `oxfmt.config.mts`:

```ts
export { default } from '@touch4it/eslint-config-sandokan/angular/oxfmt';
```

Replace the content of `eslint.config.mjs`. It now lints only `.html` templates:

```js
import angularTemplates from '@touch4it/eslint-config-sandokan/angular/eslint-templates';
import { defineConfig } from 'eslint/config';

export default defineConfig([angularTemplates]);
```

Delete `.prettierrc*`.

### Both

- Move `ignores` from the old `eslint.config.*` to `ignorePatterns` in the oxlint config. oxlint already skips files from `.gitignore`.
- Keep `.prettierignore`. oxfmt reads `.gitignore` and `.prettierignore` by default.
- Move simple rule overrides to `rules` in the oxlint config. Rename the plugin prefix with the table below. Check that the rule exists in the [oxlint rule list](https://oxc.rs/docs/guide/usage/linter/rules.html). If it does not exist, run it from a plugin as [Project plugins and rules](#project-plugins-and-rules) describes. Ask the user only if no plugin has it.
- Move `files` overrides to `overrides` in the oxlint config. oxlint overrides have no `ignores`. Narrow the `files` globs, or add a later override for the ignored files that turns the rule off. Ask the user if neither works.
- oxlint has no `no-restricted-syntax`. Check the rule list for a native rule that covers each selector the project used. Show the user the rest and ask what to do.
- If you replace a lost rule with a native one (for example `sonarjs/no-nested-conditional` with `no-nested-ternary`), rename the rule in the project's disable comments too. Otherwise the old comments become unused and the new rule reports the same places.
- Keep the `"extends": "@touch4it/eslint-config-sandokan/typescript"` line in `tsconfig.json`.
- Remove `eslint.config.mjs` from `include` in `tsconfig.json`. Do not add `oxlint.config.mts` there when the tsconfig sets `declaration: true`: `tsc` then fails with `TS4082`, because the oxlint types use a private name.

| ESLint prefix | oxlint prefix |
|---|---|
| `@typescript-eslint/` | `typescript/` |
| `react-hooks/` | `react/` |
| `react/` | `react/`, except `react/jsx-no-leaked-render` → `sandokan/jsx-no-leaked-render` and `react/jsx-sort-props` → `perfectionist/sort-jsx-props` |
| `unicorn/consistent-destructuring`, `expiring-todo-comments`, `no-unnecessary-polyfills`, `prefer-switch`, `prevent-abbreviations`, `template-indent` | `unicorn-js/`, these run through the eslint-plugin-unicorn JS plugin |
| `@typescript-eslint/naming-convention` | `sandokan/naming-convention` |
| `import-x/`, `import/` | `import/` |
| `jest/`, `vitest/` | `jest/` |
| `unused-imports/no-unused-vars` | `no-unused-vars` |
| `unicorn/`, `jsx-a11y/`, `promise/`, `jsdoc/`, `perfectionist/`, `regexp/`, `testing-library/`, `@tanstack/query/`, `@angular-eslint/` | same |
| `@stylistic/`, `prettier/` | none, oxfmt formats the code |
| `sonarjs/`, `@eslint-community/eslint-comments/` | mostly none, see [Lost rules](#lost-rules) |

### Project plugins and rules

oxlint runs ESLint plugins as JS plugins. Port the project's additions like this:

- Keep the plugin packages in `devDependencies`. Add each one to `jsPlugins` in the override with the same `files` as in the old config.
- oxlint cannot extend an ESLint preset such as `sonarjs.configs.recommended`. Import the plugin in `oxlint.config.mts` and spread the preset's rules: `rules: { ...sonarjs.configs.recommended.rules }`. Put the project's own rule settings after the spread.
- oxlint reserves the names of its native plugins (`vitest`, `jest`, `react`, `unicorn`, `import`, `jsdoc`, `jsx-a11y`, `promise`, `node`, `typescript`). For these, enable the native plugin with `plugins: ['vitest']` and spread the preset's rules the same way.
- A core ESLint rule that oxlint does not have may exist in a plugin. For example, `padding-line-between-statements` exists as `@stylistic/padding-line-between-statements` in `@stylistic/eslint-plugin`.
- Drop rules that the formatter now covers: `perfectionist/sort-imports` and `import-x/order` conflict with the import sorting in oxfmt.
- JS plugins get no type information. A rule with `meta.docs.requiresTypeChecking` either crashes oxlint (`You have used a rule which requires type information`, for example in `eslint-plugin-rxjs-x`) or silently does nothing (most of `eslint-plugin-sonarjs`). Split these rules out with a helper that both configs import:

  ```js
  const requiresTypeChecking = (plugin, ruleName) =>
    plugin.rules[ruleName.split('/').at(-1)]?.meta?.docs?.requiresTypeChecking === true;

  export const withoutTypeCheckedRules = (plugin, rules) =>
    Object.fromEntries(Object.entries(rules).filter(([ruleName]) => !requiresTypeChecking(plugin, ruleName)));

  export const onlyTypeCheckedRules = (plugin, rules) =>
    Object.fromEntries(Object.entries(rules).filter(([ruleName]) => requiresTypeChecking(plugin, ruleName)));
  ```

  Use `withoutTypeCheckedRules` in the oxlint config. Run the type-checked rules with ESLint, using `typescript-eslint`'s parser with `parserOptions.projectService: true`, and spread `onlyTypeCheckedRules` there. Add `typescript-eslint` to `devDependencies`. If the user chose in [Questions before you start](#questions-before-you-start) to drop these rules, leave them out of both configs.
- oxlint has no processors. Keep a processor such as `angular.processInlineTemplates` in `eslint.config.mjs`, with the `**/*.html` rules the project had. Without it, inline templates in `.ts` files are not linted.
- If a JS plugin crashes on some files (`Error running JS plugin`), turn its rule off for those files in a later override. For example, `@stylistic/padding-line-between-statements` crashes on `declare module` blocks in `.d.ts` files.

When ESLint also lints `.ts` files, both linters read the same disable comments. ESLint fails with `Definition for rule '...' was not found` for a rule that only oxlint runs. Separate them:

- Write directives for oxlint rules as `oxlint-disable`, `oxlint-disable-next-line` and `oxlint-enable`. Keep `eslint-disable` only for the rules that ESLint runs.
- Set `options: { respectEslintDisableDirectives: false, reportUnusedDisableDirectives: 'error' }` in the root oxlint config. oxlint then ignores `eslint-disable` comments and reports its own unused ones.

### Monorepos

- Create `oxlint.config.mts` and `oxfmt.config.mts` in every package that had `eslint.config.*`.
- With pnpm, check `pnpm-workspace.yaml`. If it uses `catalog:`, change the versions there, not in each `package.json`. Remove `eslint*` and `prettier*` from `publicHoistPattern`.
- Run the scripts from step 4 in every package, or from the root with the workspace command (`pnpm -r`, `npm --workspaces`).

### Shared config packages

Some projects publish their own package that extends sandokan and adds rules, and the other packages import that package instead of sandokan. Migrate it to an oxlint config:

- Its main file exports an oxlint config that extends sandokan. `extends` does not pass on `env` and `settings`, so set them in the shared config and again in every config that extends it:

  ```ts
  import sandokan from '@touch4it/eslint-config-sandokan/react/oxlint';
  import { defineConfig } from 'oxlint';

  export default defineConfig({
    extends: [sandokan],
    env: sandokan.env,
    settings: sandokan.settings,
    rules: {},
    overrides: [],
  });
  ```

- sandokan ships no type declarations for `react/oxlint`. If the shared config is TypeScript, `tsc` fails with `TS7016`. Add a declaration file:

  ```ts
  declare module '@touch4it/eslint-config-sandokan/react/oxlint' {
    import type { OxlintConfig } from 'oxlint';

    const reactConfig: OxlintConfig;
    export default reactConfig;
  }
  ```

- Export the oxfmt config from the shared package too, for example `oxfmt.mjs` with `export { default } from '@touch4it/eslint-config-sandokan/react/oxfmt';`. Add it to `files` in `package.json`.
- Replace `eslint` in `peerDependencies` with `oxlint` and `oxfmt`.
- Tests that use the `ESLint` class from `eslint` no longer work. Ask the user whether to rewrite them or delete them.
- Every package that imports the shared config uses it in `extends`, the same way as sandokan above.

## 4. Update scripts and tools

React `package.json` scripts:

```json
{
  "lint": "oxlint --type-aware",
  "format": "oxfmt",
  "format:check": "oxfmt --check"
}
```

Angular `package.json` scripts:

```json
{
  "lint": "oxlint && eslint 'src/**/*.html'",
  "format": "oxfmt",
  "format:check": "oxfmt --check"
}
```

Keep the project's script names if they differ. Change only the commands. When ESLint still lints `.ts` files, run both: `oxlint src && eslint src`.

- oxlint has no `--cache` and no `--concurrency`. It uses all cores, `--threads` limits them. Keep `--cache` only on the `eslint` command, and keep the CI cache for `.eslintcache` only if ESLint still runs.
- If formatting was checked only through `prettier/prettier` in lint, add `oxfmt --check` to the CI lint script.
- Delete scripts that manage ESLint suppressions (`--suppress-*`, `--prune-suppressions`) after you [migrate the suppressions](#migrate-suppressions).

Replace the commands everywhere else you found in step 1:

- `eslint --fix <files>` → `oxlint --fix <files>`. In Angular, keep `eslint --fix` for `.html` files.
- `prettier --write <files>` → `oxfmt <files>`
- `prettier --check` → `oxfmt --check`

Update the other tools:

- knip reports `tsrs` as an unused devDependency, because only `oxlint --type-aware` loads it. Add `"ignoreDependencies": ["tsrs"]` to every knip config.

### Editors: format on save

Use the answer from [Questions before you start](#questions-before-you-start). The team may use VS Code (or Cursor), JetBrains (WebStorm, IntelliJ IDEA) or Neovim. For each one, find out whether it formats or fixes on save with Prettier or ESLint, and switch it to oxfmt and oxlint. All editor integrations run the `oxfmt` and `oxlint` installed in the project.

**VS Code.** Look in `.vscode/settings.json`, including per-language blocks like `"[typescript]"`, for `esbenp.prettier-vscode`, `dbaeumer.vscode-eslint` and `source.fixAll.eslint`. Replace them:

```json
{
  "editor.defaultFormatter": "oxc.oxc-vscode",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.oxc": "always"
  }
}
```

- In `.vscode/extensions.json`, replace `esbenp.prettier-vscode` and `dbaeumer.vscode-eslint` with `oxc.oxc-vscode`.
- Angular keeps `dbaeumer.vscode-eslint` and `source.fixAll.eslint` for `.html` templates. Set `oxc.oxc-vscode` as the formatter for `.html` too, because oxfmt formats Angular templates.
- If there is no `.vscode/settings.json`, the settings are in the user's own VS Code settings. Tell the user what to change.

**JetBrains.** Look for `.idea/prettier.xml` and `.idea/jsLinters/eslint.xml`. They are often not committed. Ask the user to:

1. Install the **Oxc** plugin from JetBrains Marketplace.
2. Turn on format on save and fix on save in the Oxc plugin settings.
3. Turn off **Run on save** in Settings → Languages & Frameworks → JavaScript → Prettier.
4. React: turn off ESLint in Settings → Languages & Frameworks → JavaScript → Code Quality Tools → ESLint. Angular: keep ESLint, but only for `.html` files.

**Neovim.** The config is in the user's own dotfiles (usually `~/.config/nvim`), not in the project. Ask the user before you read or change it. Look for `prettier`, `prettierd`, `eslint` and `eslint_d` in conform.nvim `formatters_by_ft`, none-ls or null-ls sources, nvim-lspconfig servers and `BufWritePre` autocommands. Then:

- conform.nvim: set `oxfmt` for `javascript`, `javascriptreact`, `typescript`, `typescriptreact` and `json`, and keep the existing format-on-save setup.
- nvim-lspconfig: enable the `oxfmt` server with `vim.lsp.enable('oxfmt')`.
- Remove Prettier from formatting. React: remove ESLint too. Angular: keep ESLint only for `.html`.

## 5. Reformat the code

1. Run `npm run format`. oxfmt formats every file type it knows: JSON, Markdown, YAML, CSS, Less and HTML, not only what Prettier formatted before. If it fails to parse a file type (for example `Less syntax error: expect token`), add that type to `ignorePatterns` in `oxfmt.config.mts`:

   ```ts
   import sandokan from '@touch4it/eslint-config-sandokan/angular/oxfmt';
   import { defineConfig } from 'oxfmt';

   export default defineConfig({
     ...sandokan,
     ignorePatterns: ['**/*.less'],
   });
   ```

2. Commit the result as a separate commit with only formatting changes. oxfmt sorts imports differently from the old `import-x/order` rule, so many files change.
3. Add the hash of that commit to `.git-blame-ignore-revs` and commit it, so `git blame` skips the reformat.

## 6. Fix lint results

Do the steps in this order. Steps 2 and 3 must come before `--fix`, because `--fix` changes code that an unused directive used to protect.

1. Run `npm run lint`.
2. Rename rules in disable comments. oxlint reads existing `eslint-disable` comments, including old names like `@typescript-eslint/...`, but not for rules that moved to a JS plugin. Rename `@typescript-eslint/naming-convention` to `sandokan/naming-convention`, `react/jsx-no-leaked-render` to `sandokan/jsx-no-leaked-render`, the `unicorn-js/` rules from the prefix table in [Replace config files](#3-replace-config-files), and any rule you replaced with a native one.
3. Move directives that no longer cover their error. Some rules report on a different line than ESLint did, so oxlint calls the directive unused and reports the error a few lines away. For every unused directive, check whether the same rule reports an error nearby. If it does, move the directive to the line above that error. Known cases:
   - `jsx-a11y/no-redundant-roles` reports on the attribute (`role="list"`), not on the element. Without the move, `--fix` deletes the intentional role.
   - `react/jsx-key` reports on the `.map(` line, not on the element inside it. Inside JSX, write the directive as `{/* eslint-disable-next-line react/jsx-key */}` above `{items.map(`.
   - `react-hooks/exhaustive-deps` reports on the dependency array, not on the variable it complains about.
   - `complexity` reports on the line where the function starts, not where its parameters end.
   - `max-lines` reports on the last line of the file. Delete the matching `eslint-enable max-lines` at the end of the file, so the disable covers the whole file.
   - `unicorn/filename-case` reports at line 1, column 1. A disable comment cannot cover it, so oxlint always calls that comment unused. Delete the comment and add an override for those file names in the oxlint config instead, for example `files: ['**/with[A-Z]*.tsx']` with `case: 'camelCase'`.
4. Run `npx oxlint --fix` (React: `npx oxlint --type-aware --fix`) for autofixable problems. Run it twice, because some fixes need a second pass. `--fix` does not format its output, so run `npm run format` afterwards. Commit the fixes as a separate commit. Read the diff before you commit: some fixes change behavior, for example `sandokan/jsx-no-leaked-render` turns `a && b` into `a ? b : null`. Revert a fix that changes what the code does and ask the user.
5. Delete `eslint-disable` comments that `reportUnusedDisableDirectives` still reports as unused. Many old rules (most of `sonarjs`, `eslint-comments`) no longer exist, so their disable comments are unused. Search for directives in every form: `// eslint-disable-next-line`, `/* eslint-disable */` at the top of a file, and `{/* eslint-disable-next-line */}` inside JSX. When a comment lists several rules, delete only the unused rule. When you delete an `/* eslint-disable rule */` block, delete its `/* eslint-enable rule */` too. Then run `npm run lint` again. If a rule from a deleted directive now reports an error, put the directive back above that error.
6. [Migrate suppressions](#migrate-suppressions).
7. Fix the remaining errors in code. Do not turn rules off and do not add new disable comments without asking the user.

### Migrate suppressions

Every error that the old setup suppressed must stay suppressed, and nothing else. oxlint has no bulk suppressions, so turn them into disable comments:

1. Run oxlint with `-f json` before you add any comment. Keep only the results for the files and rules in the suppressions from step 1.8, with the rule names renamed by the prefix table.
2. Check that the count per file and rule matches the suppression file exactly. If it does not, stop and show the user the difference.
3. Add `// oxlint-disable-next-line <rule>` above every reported line, with the line's indentation. Join several rules on one line with commas. A script is faster than editing by hand.
4. Run `npm run format`, then lint again. The rules must report nothing and no directive may be unused.
5. Delete the suppression file and the scripts that maintain it. Update docs that describe the old workflow, for example "`npm run lint:prune` drops the entry" becomes "delete the disable comment together with the cast".

If more than about 50 errors remain, stop and show the user the count per rule. Ask how to continue.

Do not fix errors from the React Compiler rules (`react/purity`, `react/refs`, `react/immutability`, `react/set-state-in-render`, `react/set-state-in-effect`, `react/static-components` and others with a React Compiler note) on your own. oxlint can report more of them than ESLint did, for example `new Date()` during render. A fix often needs a different component design. Show the user the count per rule and a few examples, and ask how to continue.

## 7. Verify

Run all of these and fix what fails:

- `npm run lint` ends without errors.
- `npm run format:check` ends without errors.
- The TypeScript build (`tsc --noEmit` or the project's script) passes. The new `allowUnusedLabels: false` can report unused labels.
- The project's tests pass.
- No file imports `@touch4it/eslint-config-sandokan/react`, `/angular` or `/prettier`.
- Every rule, plugin and override from the old `eslint.config.*` runs in oxlint or ESLint. Every old suppression is a disable comment, and the suppression file is gone.
- No editor config in the project refers to Prettier. Ask the user to save a file with wrong formatting and confirm that oxfmt fixed it.
- `package.json` contains no `prettier*` packages. In React, it contains no `eslint`, unless the user chose to keep it.
- No override, catalog entry or tool config from steps 1.4 and 1.5 names ESLint, Prettier or their plugins.
- The project's other checks pass, for example knip.

## Known differences

- **Turned off on purpose:** `perfectionist/sort-arrays` and `jest/no-untyped-mock-factory`. Their `--fix` changes how the code behaves: the first reorders `as const` arrays such as React Query keys, the second writes `vi.mock<typeof import(...)>`, which fails `tsc` with vitest. Drop project overrides of these rules. Do not turn them back on.

- **`no-restricted-imports`:** oxlint reads patterns as globs, ESLint read them as gitignore patterns. Write `features/*/**` instead of `features/*/*`.
- **Messages:** for a `no-restricted-imports` pattern, oxlint prints only a general message, not the custom one.
- **`naming-convention`:** it does not check boolean prefixes, because oxlint does not pass type information to JS plugins.
- **Disable comments for `no-restricted-syntax`:** the rule does not exist, so these comments are reported as unused.

### Lost rules

These rules from 0.25 have no replacement. If the project turned one of them on or relied on it, tell the user. Do not add a JS plugin for it without asking.

- `sonarjs/*`: almost all, including `no-identical-functions`, `no-duplicated-branches`, `no-nested-template-literals`, `no-small-switch`, `no-commented-code` and the security hotspots. About 25 have a native replacement, such as `no-useless-assignment`, `no-self-compare`, `complexity`, `no-dupe-else-if` and `oxc/const-comparisons`.
- `@eslint-community/eslint-comments/*`. `unicorn/no-abusive-eslint-disable` replaces `no-unlimited-disable`.
- `require-atomic-updates`, `no-undef-init`, `@stylistic/spaced-comment`.
- `react/destructuring-assignment`, `react/boolean-prop-naming`, `react/no-typos`, `react/jsx-child-element-spacing`.
- Angular: 14 `jsdoc` rules for alignment and types, and `@typescript-eslint/member-ordering`.
