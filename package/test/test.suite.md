# google-slides test suite

Run the CI-safe group with `aux4 test run --group core` from this directory. The
`integration` group needs a real Google login and is skipped unless requested.

## core

- google__slides__create.test.md
- google__slides__get.test.md
- google__slides__pages__get.test.md
- google__slides__batch-update.test.md
- google__slides__injection.test.md

## integration (optional)

- google__slides.test.md
