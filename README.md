# CI Activity (7 Oct 2025)

Simple Node.js function with Jest test and a GitHub Actions CI pipeline.

## How it works
- `sum.js` exports a basic `sum(a,b)`.
- `__tests__/sum.test.js` contains a Jest unit test.
- `.github/workflows/ci.yml` runs tests on push/PR to `main` on Node 18 & 20.

## Commands
- Install: `npm ci`
- Test: `npm test`
