# GitHub Advisory: GHSA-gmm4-w8c3-x7pm - GitHub Actions head.sha checkout injection in Svelte

## Vector
GitHub Actions head.sha checkout injection in Svelte in GitHub Actions workflows enables RCE.

## Affected Component
- **Package ecosystem:** actions
- **Package name:** .github/workflows/ci.yml
- **Vulnerable version range:** all versions
- **CVSS:** 9.8 (Critical)

## PoC
```yaml
name: CI
on: pull_request
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.ref }}
```

## Fix
Quote the ref: `ref: '${{ github.event.pull_request.head.ref }}'`
