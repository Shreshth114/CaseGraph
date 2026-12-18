# TestEcho for GitHub Actions

The included workflow runs pytest on pushes to the default branch of a trusted Python project. It sends results even when a test fails. A reporting failure produces a warning. The original test step owns the job result.

## Install

1. Sign in to a publicly reachable HTTPS TestEcho instance and connect your personal public repository. Hosted GitHub runners cannot reach a loopback server. TestEcho's local preview can build and exercise this kit without a deployment.
2. Review the extracted files. In macOS Finder, press Command + Shift + Period to show hidden files. Copy the hidden `.github/testecho/` folder and `.github/workflows/testecho.yml` into that repository. Avoid overwriting existing files. The collector wheel and dependency lock belong together.
3. Adjust the test dependency step to match your project. The collector requires Python 3.12 or newer. The example uses Python 3.12 and checks for `requirements-dev.txt`, then `requirements.txt`. Replace that step for other package managers. Keep the JUnit flag, the start timestamp and the original pytest exit code.
4. Under **Settings → Secrets and variables → Actions**, add the following repository settings. The upload token is shown once in TestEcho's **Repository settings**. Do not place it in the workflow or in an Actions variable.

| Kind | Name | Value |
| --- | --- | --- |
| Variable | TESTECHO_API_URL | Public HTTPS origin of your TestEcho instance without an API path |
| Variable | TESTECHO_REPOSITORY_ID | UUID from the connected TestEcho repository |
| Secret | TESTECHO_UPLOAD_TOKEN | A dedicated TestEcho upload token for this repository |
| Optional variable | TESTECHO_OMIT_MESSAGES | Set to `true` to omit failure text and signatures |
| Optional variable | TESTECHO_KEEP_RETRY_ARTIFACT | Set to `true` only if readers may see the JSON |

5. Merge the reviewed files to the trusted default branch. Check **Actions → Pytest with TestEcho**, then refresh TestEcho. Compare the run ID, attempt and counts. A green test job alone does not confirm report delivery.

## Verify delivery

Look for `Report <id> accepted` or `Report <id> replayed` in **Deliver the frozen report**. Match the four outcomes in a small demonstration suite to TestEcho's history. To check recurring failures, use a disposable demo repository with a deliberate failure, a fix and the same failure again. The first and third jobs should fail. All three reports should arrive, with the same error grouped twice. Keep deliberate failures out of production.

Check that a feature branch skips the reporting job and opening a fork pull request does not trigger this workflow. A canceled run or missing report gives no evidence of passing tests. A new push creates a separate run.

## Existing CI

If your trusted push job already runs pytest, integrate the reporting steps into it to avoid duplicate test runs. Use the same step IDs, runner paths and guards. Restrict credentials to trusted default-branch pushes. Never add the secret to a job that runs pull-request code. Only the delivery step needs the token. Keep checkout credentials disabled. Use stable, distinct `TESTECHO_JOB_KEY` and `TESTECHO_VARIANT` values in the collection step for each matrix combination. Use a different `TESTECHO_REPORT_KEY` for each XML stream. Defaults are the GitHub job ID and `pytest`.

The example records Python, OS, processor architecture and an available requirements file digest. Adapt `TESTECHO_DEPENDENCY_FILE` in the collection step if a different file determines dependencies. The digest only describes the selected file. Test names, parameters, paths and messages can contain sensitive data. Review sample output before enabling collection.

## Recovery and removal

The uploader retries transient failures for up to five minutes. For HTTP 401 or 403 check token expiry and repository verification. For 409 compare the identity and contents against the stored report. For 413 reduce the report size at source. Never edit an already submitted report to retry it.

The optional one-day retry artifact contains only the frozen JSON. It can expose test details to repository readers. Leave it disabled unless you have reviewed that risk. Install from the repository root with `python -m pip install --only-binary=:all: --require-hashes -r .github/testecho/requirements.lock` in a fresh Python 3.12 virtual environment. Download and inspect the JSON, then run `python -I -m testecho upload --input testecho-payload.json` with the original API origin and a valid upload token supplied through your environment. Reuse the original bytes. A GitHub rerun creates a new attempt.

To disconnect, revoke the token in TestEcho, remove the Actions secret and variables, and remove the reporting steps and collector files. Keep your existing pytest job. Removing a registration from TestEcho also removes its stored history.
