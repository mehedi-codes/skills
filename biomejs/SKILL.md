---
name: biomejs
description: Guidance for configuring and using BiomeJS (biome.json/biome.jsonc) for linting and formatting JS/TS/JSON/CSS projects. Use this skill whenever the user is setting up, editing, or troubleshooting a Biome config, migrating from ESLint/Prettier to Biome (including the `biome migrate` command), configuring monorepo/workspace Biome inheritance, setting up lint-staged/pre-commit hooks or CI pipelines with Biome, configuring VS Code/editor integration, or asking about specific Biome rules, overrides, or CLI flags (biome check, biome ci, biome rage, --only, --skip). Also use when the user mentions "biome.json", "biome.jsonc", "@biomejs/biome", or asks how Biome and Prettier/ESLint should divide responsibilities.
---

# BiomeJS Skill

Quick guidance for BiomeJS configuration.

## Core Concepts

### Base Configuration

Every project should define its own self-contained `biome.jsonc` — no external shared-config package is required. Always specify `files.includes` explicitly:

```jsonc
{
  "$schema": "./node_modules/@biomejs/biome/configuration_schema.json",
  "files": {
    "includes": ["**/*.{js,json,jsonc,ts}", "!node_modules/**/*"]
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true
    }
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space"
  }
}
```

For UI projects, add CSS/JSX coverage and Tailwind-aware settings directly in the same file:

```jsonc
{
  "$schema": "./node_modules/@biomejs/biome/configuration_schema.json",
  "files": {
    "includes": ["**/*.{css,js,jsx,json,jsonc,ts,tsx}", "!node_modules/**/*"]
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true
    }
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space"
  },
  "css": {
    "parser": {
      "tailwindDirectives": true
    }
  }
}
```

If you do want to share config across multiple internal projects, you can still publish your own local/internal package and reference it via `"extends": ["your-package/biome"]` — the `extends` mechanism itself is a general Biome feature, not tied to any particular vendor's package. This skill assumes no such package is available and shows fully standalone configs.

### Monorepo Inheritance

In monorepos, workspace configs inherit from root using `"//"`:

```jsonc
// packages/my-package/biome.jsonc
{
  "extends": ["//"],
  "overrides": [
    // package-specific overrides
  ]
}
```

### File Includes Pattern

Always specify `files.includes` explicitly. Common patterns:

| Project Type   | Pattern                                          |
| -------------- | ------------------------------------------------- |
| Library        | `**/*.{js,json,jsonc,ts}`                          |
| UI/Frontend    | `**/*.{css,js,jsx,json,jsonc,ts,tsx}`              |
| With GraphQL   | `**/*.{css,graphql,js,jsx,json,jsonc,ts,tsx}`      |

Exclusions: `!node_modules/**/*`, `!**/generated`, `!dist`

## Common Overrides

### Test Files

Relax strict rules in test files:

```jsonc
{
  "overrides": [
    {
      "includes": ["**/tests/**/*.ts", "**/*.test.ts"],
      "linter": {
        "rules": {
          "style": {
            "noNonNullAssertion": "off"
          },
          "suspicious": {
            "noExplicitAny": "off"
          }
        }
      }
    }
  ]
}
```

### Generated/ABI Files

Disable sorting and compact formatting for generated code:

```jsonc
{
  "overrides": [
    {
      "includes": ["**/abi/**/*.ts", "**/generated/**/*.ts"],
      "assist": {
        "actions": {
          "source": {
            "useSortedKeys": "off"
          }
        }
      },
      "javascript": {
        "formatter": {
          "expand": "never"
        }
      }
    }
  ]
}
```

### Import Restrictions

Enforce barrel imports for specific modules:

```jsonc
{
  "overrides": [
    {
      "includes": ["src/**/*.{ts,tsx}"],
      "linter": {
        "rules": {
          "correctness": {
            "noRestrictedImports": {
              "level": "error",
              "options": {
                "paths": {
                  "@/core": "Import from @/core (barrel) instead of subpaths"
                }
              }
            }
          }
        }
      }
    }
  ]
}
```

## Key Rules Reference

| Rule                       | Default              | Rationale                                    |
| -------------------------- | -------------------- | --------------------------------------------- |
| `noFloatingPromises`       | error                | Floating promises cause bugs                   |
| `noUnusedImports`          | off                  | Allow during dev, enforce in pre-commit        |
| `noUnusedVariables`        | error                | Keep code clean                                |
| `useImportType`            | warn (separatedType) | Explicit type imports                          |
| `useSortedKeys`            | on                   | Consistent object ordering                     |
| `useSortedClasses`         | warn (UI)            | Tailwind class sorting                         |
| `useFilenamingConvention`  | kebab/camel/Pascal   | Flexible naming                                |
| `noVoid`                   | off                  | Useful for useEffect callbacks                 |
| `useTemplate`              | off                  | Allow string concatenation                     |

## Git Hooks Integration

### Lint-Staged Configuration

Standard pattern for pre-commit hooks:

```javascript
// .lintstagedrc.js
module.exports = {
  "*.{json,jsonc,ts,tsx}": "bun biome check --write",
  "*.{md,yml,yaml}": "bun prettier --cache --write",
  "*.{ts,tsx}": "bun biome check --write --only=correctness/noUnusedImports",
};
```

The separate `noUnusedImports` pass enforces import cleanup only at commit time, not during development.

## UI-Specific Configuration

For frontend projects with Tailwind CSS:

```jsonc
{
  "css": {
    "parser": {
      "tailwindDirectives": true
    }
  },
  "assist": {
    "actions": {
      "source": {
        "useSortedAttributes": "on"
      }
    }
  },
  "linter": {
    "rules": {
      "nursery": {
        "useSortedClasses": {
          "fix": "safe",
          "level": "warn",
          "options": {
            "attributes": ["classList"],
            "functions": ["clsx", "cva", "cn", "tv", "tw"]
          }
        }
      }
    }
  }
}
```

Biome `v2.4.0+` auto-enables CSS Modules parsing for `*.module.css`, so explicit `"cssModules": true` is usually unnecessary unless your project needs non-standard behavior.

## Editor Integration (VS Code)

Install the official extension, then set it as the default formatter per language and wire up format-on-save plus quick fixes:

```json
// .vscode/settings.json
{
  "editor.defaultFormatter": "biomejs.biome",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "quickfix.biome": "explicit",
    "source.organizeImports.biome": "explicit"
  },
  "biome.lspBin": "./node_modules/@biomejs/biome/bin/biome"
}
```

Point `biome.lspBin` at the local install so the editor and CLI stay on the same version. If Prettier or ESLint extensions are still installed, disable them for the same languages to avoid conflicting format-on-save behavior.

## Migrating from ESLint + Prettier

Biome ships automated migration commands that read an existing config and translate as much as possible:

```bash
biome migrate prettier --write
biome migrate eslint --write
```

Review the generated `biome.jsonc` afterward — not every ESLint plugin rule has a Biome equivalent, and some rules land in different categories (e.g. `no-unused-vars` → `correctness.noUnusedVariables`, `prefer-const` → `style.useConst`). Once satisfied, remove the old tooling:

```bash
npm uninstall eslint prettier eslint-config-prettier
rm .eslintrc.js .eslintrc.json .prettierrc .prettierignore
```

## Import Sorting

Biome can organize imports as part of `check --write`, grouping type-only imports, external packages, and relative imports. In current (v2) config this lives under `assist`:

```jsonc
{
  "assist": {
    "actions": {
      "source": {
        "organizeImports": "on"
      }
    }
  }
}
```

## CI/CD Integration

Use `biome ci` (not `check`) in pipelines — it's tuned for non-interactive environments and fails the build on any finding:

```yaml
# GitHub Actions
- uses: actions/checkout@v4
- uses: actions/setup-node@v4
  with:
    node-version: '20'
- run: npm ci
- run: npx @biomejs/biome ci .
```

## Performance Notes

Biome's Rust implementation is dramatically faster than an ESLint+Prettier pipeline on large codebases, which matters most for pre-commit hooks and CI where wall-clock time compounds. It also uses all available CPU cores by default; capping `--max-diagnostics=<n>` keeps output manageable on a first run against a large legacy codebase.

## Biome v2.4+ Notes

- `biome check` and `biome ci` now support `--only` and `--skip` for targeted rule/action runs.
- `biome check --write` now also applies formatting when applying fixes.
- Config lookup now also supports hidden files: `.biome.json` and `.biome.jsonc`.
- Config lookup now also supports user config directories (for example, `$HOME/.config/biome` on Linux/macOS equivalents).
- New formatter option `formatter.trailingNewline` can disable trailing newline insertion.
- HTML formatter behavior changed significantly in `v2.4.0`; expect larger diffs in HTML/Vue/Svelte/Astro if formatter support is enabled.

## Troubleshooting

### Common Issues

**"No files matched"**: Check `files.includes` patterns match your file structure.

**Conflicting rules**: Overrides are applied in order; later overrides take precedence.

**Schema errors**: Use local schema reference for IDE support:

```jsonc
"$schema": "./node_modules/@biomejs/biome/configuration_schema.json"
```

**Formatter/linter seems inactive or a file is silently skipped**: Run `biome rage` — it prints the resolved config, detected version, and environment info, which is the fastest way to spot a misconfigured `files.includes`/ignore pattern or a version mismatch between the CLI and editor extension.

### Biome vs Prettier

Biome handles JS/TS/JSON/CSS formatting. Use Prettier for:

- Markdown (`.md`, `.mdx`)
- YAML (`.yml`, `.yaml`)

## Additional Resources

### Examples

Working examples in `./examples/`:

- **`./examples/base-config.jsonc`** - Minimal library configuration
- **`./examples/ui-config.jsonc`** - Frontend project with Tailwind
- **`./examples/lint-staged.js`** - Pre-commit hook configuration

### Full Documentation

For advanced features, migrations, or complete rule reference, consult the official Biome documentation via Context7 MCP:

```
Use context7 to fetch Biome documentation for [specific topic]
```

The official docs at biomejs.dev should be consulted as a last resort for features not covered here.

### Reference Links

- Official docs: https://biomejs.dev
- Rules reference: https://biomejs.dev/linter/rules/
- Migration guide: https://biomejs.dev/guides/migrate-eslint-prettier/
- VS Code extension: https://marketplace.visualstudio.com/items?itemName=biomejs.biome
- GitHub: https://github.com/biomejs/biome
