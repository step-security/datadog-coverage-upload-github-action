[![StepSecurity Maintained Action](https://raw.githubusercontent.com/step-security/maintained-actions-assets/main/assets/maintained-action-banner.png)](https://docs.stepsecurity.io/actions/stepsecurity-maintained-actions)

# Datadog Code Coverage Upload Action

A GitHub Action to upload code coverage report files to [Datadog](https://docs.datadoghq.com/code_coverage/).

This action uses the [datadog-ci](https://github.com/DataDog/datadog-ci) standalone binary (installed via
[install-datadog-ci-github-action](https://github.com/step-security/install-datadog-ci-github-action)), so **no Node.js
setup is required**.

## Usage

```yaml
name: Test Code
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: make tests
      - uses: step-security/datadog-coverage-upload-github-action@v1
        with:
          api_key: ${{ secrets.DD_API_KEY }}
```

### Upload with flags

```yaml
- uses: step-security/datadog-coverage-upload-github-action@v1
  with:
    api_key: ${{ secrets.DD_API_KEY }}
    flags: "type:unit-tests,jvm-21"
```

### Specify report files path

```yaml
- uses: step-security/datadog-coverage-upload-github-action@v1
  with:
    api_key: ${{ secrets.DD_API_KEY }}
    files: ./coverage
    ignored-paths: "**/vendor"
```

### Pin a specific datadog-ci version

```yaml
- uses: step-security/datadog-coverage-upload-github-action@v1
  with:
    api_key: ${{ secrets.DD_API_KEY }}
    version: "v5.6.0"
```

## Inputs

| Name            | Description                                                                                                            | Required | Default         |
|-----------------|------------------------------------------------------------------------------------------------------------------------|----------|-----------------|
| `api_key`       | Datadog API key to use to upload the reports.                                                                          | Yes      |                 |
| `site`          | The [Datadog site](https://docs.datadoghq.com/getting_started/site/) to upload the reports to.                         | No       | `datadoghq.com` |
| `files`         | Directories, files, or glob patterns used when looking for coverage report files.                                      | No       | `.`             |
| `ignored-paths` | A comma-separated list of paths to exclude from report file discovery. Glob patterns are supported.                    | No       |                 |
| `flags`         | Flags for grouping and filtering (e.g., `type:unit-tests,jvm-21`). Comma-separated, max 32 per report.                | No       |                 |
| `format`        | Override the format of the coverage report files (auto-detected by default).                                           | No       |                 |
| `base-path`     | Base path (relative to repo root) for the file paths inside the coverage reports.                                      | No       |                 |
| `version`       | Version of `datadog-ci` to install. Use a major version like `v5` or a specific tag like `v5.6.0` to pin.             | No       | `v5`            |
| `extra-args`    | Extra args to be passed to the `datadog-ci coverage upload` command. See the [datadog-ci coverage upload docs](https://github.com/DataDog/datadog-ci/blob/master/packages/plugin-coverage/README.md) for available options. | No       |                 |

### Security note: `files` and `extra-args`

`files` and `extra-args` are intentionally expanded unquoted, so they are split into multiple arguments and glob-expanded before being passed to `datadog-ci coverage upload`. The values are passed through environment variables and are never evaluated as shell commands, so this is not shell injection. However, if your workflow sets these inputs from untrusted data (for example a PR title, branch name, or issue body), an attacker could inject additional `datadog-ci` options. Only set `files` and `extra-args` from trusted, static values.

## Supported platforms

This action supports all platforms supported by the `datadog-ci` standalone binary:

| Runner OS | Architecture |
|-----------|-------------|
| Linux     | X64, ARM64  |
| macOS     | X64, ARM64  |
| Windows   | X64         |

## License

Apache 2.0 - See [LICENSE](LICENSE) for details.
