# Password Security & Python Testing

[Back to portfolio](../../README.md)

## Objective

Build a small Python CLI that gives a user immediate feedback on a candidate password and test its decision rules with synthetic inputs.

## Architecture and contribution

I separated the password evaluator from the command-line interface so the rules could be tested without interactive input. The CLI uses Python's hidden input prompt. The evaluator checks length, uppercase and lowercase letters, digits, and special characters. It returns a rating and suggestions, and the CLI displays that feedback.

## Methodology and results

I wrote standard-library unit tests for weak, moderate, and strong cases. The suite also checks empty input, whitespace handling, individual suggestions, and length boundaries. All eight tests passed in a local run of the original coursework during portfolio preparation.

For example, an empty synthetic input exercises the empty-input case. A string that meets the other checks but ends in a space exercises the rule that whitespace alone does not satisfy the special-character check.

## Security considerations and lessons

The rating describes how well a string matches this project's rules. Predictable patterns can satisfy composition checks, so a high rating does not establish resistance to guessing. Hidden input limits casual screen exposure. It does not guarantee secure memory erasure.

Keeping the evaluator independent from the CLI made the rules easier to verify. Boundary tests helped document exactly where a rating changes.

## Proposed improvements

For an actual account creation workflow, evaluate common and compromised password screening and document how that check handles user input. Keep real passwords out of tests, output, and logs.
