# Architecture decision review

**VIDRARCH / Security Systems Engineer** · [Engineering portfolio](https://vidrarch.github.io/lab.html)

Check whether proposed data flows have an accountable owner, a validation plan, a recovery plan and documented boundary controls.

## Run locally

Use Python 3.11 or newer from this folder. No packages, network access or credentials are required.

```sh
python -m unittest -v
python review.py sample.json
```

Open `report.html` locally. Rename the previous report before rerunning. The program refuses to overwrite a file. Compare the ordered sample outcomes with **Clear, Review, Unknown**.

## Data and interpretation

See [reference designs](designs.md). A true boundary flag requires transport encryption evidence. Presence checks cannot validate control effectiveness. Record a reviewer decision separately.

Use [sample.json](sample.json) as the input contract. Keep the same field names and types. A malformed record can stop the batch. Keep real inputs outside this checkout. Reports can contain input labels.

```mermaid
flowchart LR
  A[Local JSON] --> B[Validate records]
  B --> C[Apply review rules]
  C --> D[Escaped HTML report]
  D --> E[Human review]
```

## Verification

[Tests](test_review.py) cover expected outcomes, malformed input, escaped HTML and a rule boundary. See [review.py](review.py) for the complete decision logic. These examples make no changes to security settings.
