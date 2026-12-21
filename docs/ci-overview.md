# CI/CD Pipeline Overview

> Explains what each job in `.github/workflows/ci.yml` does and when it runs.

The workflow is named **TaskFlow CI/CD Pipeline** and triggers on every push to `main`/`develop` and on every pull request targeting `main`.

## Job 1: Code Quality & Testing (`code-quality`)

Runs on every push and PR. Steps:

1. **Checkout repository** - checks out the code being tested.
2. **Setup Node.js** - installs Node 24 with npm caching enabled.
3. **Install dependencies** - runs `npm ci --include=dev` if a `package.json` exists. `--include=dev` is required because the workflow sets `NODE_ENV: production` globally, which otherwise makes `npm ci` silently skip devDependencies (including ESLint).
4. **Run ESLint** - runs `npm run lint --if-present`, which only no-ops when the `lint` script is missing; a real lint failure still fails the step.
5. **Run tests** - runs `npm test --if-present`, same reasoning as above.
6. **Validate HTML files** - checks every `*.html` file has a `<!DOCTYPE html>` and a closing `</html>` tag.
7. **Validate CSS files** - checks every `*.css` file exists and isn't empty.
8. **Check file sizes** - prints the size of every HTML/CSS/JS file, for visibility.
9. **Security scan** - greps the JS files for `eval(`, `innerHTML`, and `document.write`, and prints a warning if found (informational only - it doesn't fail the build).

## Job 2: Build Validation (`build-validation`)

Depends on `code-quality` and only runs when the workflow is triggered on `main` (`if: github.ref == 'refs/heads/main'`). It checks that a fixed list of required files exists before confirming the build is "ready for deployment to GitHub Pages." On a pull request it shows as **skipped**, which is expected.

## Job 3: Pipeline Status (`notify`)

Always runs (`if: always()`) after the other two jobs. It reads their results and prints a success or failure summary. If either job failed, this job also fails, which is what shows up as the overall pipeline status on a PR/commit.

## Fixes applied during ass. 8 CI validation

- **`.eslintrc.js` was missing entirely** - ESLint 8 refuses to run without a config file. Added a minimal config (`eslint:recommended`, browser + node env) at the repo root.
- **ESLint wasn't actually installed in CI** - the workflow's global `NODE_ENV: production` made `npm ci` skip devDependencies, so the lint step always printed "eslint: not found" and silently fell through to "skipping." Fixed by installing with `npm ci --include=dev`.
- **Lint/test failures were swallowed** - `npm run lint || echo "... skipping"` treats "no script configured" and "script failed" the same way, so a real failure would never fail the build. Switched both steps to `npm run <script> --if-present`, which only no-ops when the script is missing and still fails the step on a real error.
- **`build-validation`'s required-files list pointed at pre-containerization paths** (`index.html`, `styles/main.css`, `scripts/app.js`). Updated to `public/index.html`, `public/styles/main.css`, `public/scripts/app.js` to match the Node.js backend restructure.
