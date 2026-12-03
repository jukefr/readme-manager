# readme-manager

Deno CLI tool for generating and keeping `README.md` files consistent across repositories using shared Eta templates.

![Deno](https://img.shields.io/badge/Deno-000000?style=flat-square&logo=deno&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](https://github.com/jukefr/readme-manager/blob/main/LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/cmoswipe)

## Installation

Requires [Deno](https://deno.com/). Clone the repository and install the CLI locally:

```bash
git clone https://github.com/jukefr/readme-manager.git
cd readme-manager
deno install --name readme-manager --reload --allow-all cli.ts
```

## Usage

On first run, `readme-manager` creates a config with two defaults:

- `match`: per-repo template filename (default `.README.template.md`)
- `templates`: shared template directory (default `$USER_CONFIG_DIR/readme-manager`)

```bash
readme-manager                                      # render README in the current directory
readme-manager my-project                           # render README in my-project/
readme-manager --templates ./tpl --match .README.md # override config for one run
readme-manager --setup                              # re-run setup (backs up old config)
readme-manager --bootstrap                          # re-create starter templates
readme-manager --debug                              # verbose console and file logging
readme-manager --help                               # print CLI usage
```

### Templates and variables

Bootstrapping creates `README.template.md` (required entrypoint), `HEADER.template.md`, and `FOOTER.template.md`. Any non-dotfile in the templates folder can be pulled in with `await include("FILENAME")` inside an async [Eta](https://eta.js.org/) template.

Available fields on `it`:

| Variable | Value |
| --- | --- |
| `name` | Folder basename |
| `readme` | Content of the repo's `.README.template.md` |
| `readmeFilePath` | Absolute path to the repo template file |
| `readmeDirectoryPath` | Absolute path to the repo directory |
| `gitTag` | Current git tag |
| `gitURL` | Repository remote URL |
| `gitCommit` | Current commit SHA |
| `gitBranch` | Current checked-out branch |

Example templates live in [jukefr/readme-templates](https://github.com/jukefr/readme-templates).

### Pre-commit hook example

```bash
#!/usr/bin/env bash
~/.deno/bin/readme-manager
git add -u
```

## Tests

```bash
deno task test
deno task lint
```

## License

GPL-3.0-or-later. See [LICENSE](./LICENSE).
