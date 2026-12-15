# repo-positive-negative

QA test data for QScanner secret scan: values that must be detected (positive) and values that must not be detected (negative).

All values are made up. Nothing here works against a real service.

EXPECTED.csv lists every case: file, line, what it is, the expected result and the reason.

## Positive cases (13, all must be detected)

- positive/should-detect.env: one valid value per line for 13 different rules.

## Negative cases (57, none must be detected)

- negative/wrong-format.env: near misses. Wrong length, wrong prefix or wrong character set.
- negative/missing-keyword.env: values with a valid shape for rules that also need a keyword on the line, written without that keyword.
- negative/placeholder-values.env: values with a valid format that contain a word from an allow-rule (EXAMPLE, sk_test_, changeme, abcdef, 123456789, abc123, 0987654321, qwerty, secret123, password).
- negative/references.env: variable references, placeholders and empty values instead of a secret.
- Skipped paths: each of these files holds three valid values (AWS Access Key Id, GitHub PAT, Slack Token) that are suppressed only because of where the file is.
  - examples/sample-config.env
  - test/fixtures.env
  - app/node_modules/demo-pkg/config.env
  - vendor/go.sum
  - assets/logo.svg
  - docs/report.html

## Expected scan result

13 secrets detected in 1 file (positive/should-detect.env), and 3 language packages.

## Packages

requirements.txt holds three old Python packages. They are not part of the secret cases. They are there so that the backend has a vulnerability report for this repo, which get-report and evaluate-policy modes need.
