# Reusable workflows for GitHub Actions

## Usage
```
---
name: CI
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
jobs:
  ci:
    uses: kare/github/.github/workflows/go-pkg-ci.yaml@v0.5.0
    with:
      # staticcheck 2026.1 needs Go 1.25 and 2026.2 needs Go 1.26;
      # 2025.1.1 builds with Go 1.24.
      staticcheckversion: 2025.1.1
```
The CI workflow needs Go 1.23 or later in go.mod (`go mod tidy -diff`).
It fails if `go generate ./...` changes the working tree, new files
included.

### Release
Run on `published`, not `created`: `created` also fires for draft
releases. The workflow verifies that the tag is on the default branch and
adds the version to the Go module index through the module proxy.
```
---
name: Release
on:
  release:
    types:
      - published
jobs:
  release:
    uses: kare/github/.github/workflows/go-release.yaml@v0.5.0
    with:
      go_module_path: github.com/octocat/go-project
      version: ${{ github.event.release.tag_name }}
```

## Development
### Release
Git tag and create a release commit including version update in README.md.
```bash
./release.bash 0.2.1
```
