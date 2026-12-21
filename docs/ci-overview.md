# CI/CD Pipeline Overview

> Explains what each job in `.github/workflows/ci.yml` does and when it runs.

The workflow is named **TaskFlow CI/CD Pipeline** and triggers on every push to `main`/`develop` and on every pull request targeting `main`.

## Job 1: Code Quality & Testing (`code-quality`)

Runs on every push and PR. Steps:

1. **Checkout repository** - checks out the code being tested.
2. **Setup Node.js** - installs Node 24 with npm caching enabled.
3. **Install dependencies** - runs `npm ci` if a `package.json` exists.
4. **Run ESLint** - runs `npm run lint` if configured.
5. **Run tests** - runs `npm test` if configured.
6. **Validate HTML files** - checks every `*.html` file has a `<!DOCTYPE html>` and a closing `</html>` tag.
7. **Validate CSS files** - checks every `*.css` file exists and isn't empty.
8. **Check file sizes** - prints the size of every HTML/CSS/JS file, for visibility.
9. **Security scan** - greps the JS files for `eval(`, `innerHTML`, and `document.write`, and prints a warning if found (informational only - it doesn't fail the build).

## Job 2: Build Validation (`build-validation`)

Depends on `code-quality` and only runs when the workflow is triggered on `main` (`if: github.ref == 'refs/heads/main'`). It checks that a fixed list of required files exists before confirming the build is "ready for deployment to GitHub Pages." On a pull request it shows as **skipped**, which is expected.

## Job 3: Pipeline Status (`notify`)

Always runs (`if: always()`) after the other two jobs. It reads their results and prints a success or failure summary. If either job failed, this job also fails, which is what shows up as the overall pipeline status on a PR/commit.

## Known limitations

- `build-validation`'s required-files list (`index.html`, `styles/main.css`, `scripts/app.js`, `README.md`) still points at the pre-containerization paths. Since the Node.js backend PR moved the static assets into `public/`, this check needs updating to `public/index.html`, `public/styles/main.css`, `public/scripts/app.js`.
- The lint/test steps use `npm run lint || echo "... skipping"` and `npm test || echo "... skipping"`. This pattern can't tell "no script configured" apart from "script ran and failed" - both print the same "skipping" message and let the step exit successfully either way.
