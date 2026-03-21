# TODOS

## After first build: landscape card design iteration
After implementing the 1200×628 landscape card, review the aesthetics side by side with
the portrait wireframe. The split-panel layout (stat left / context right) was not the
chosen direction — but landscape constraints may make it the better outcome. Run /design-review
after first PNG is rendered.
Why: The landscape format was chosen for Twitter social preview, but the Guardian pull-quote
aesthetic that was approved was portrait. These may be in tension.
Depends on: Completion of share modal implementation.

## Add 2018/19 EHE national baseline to data
The copy-text template for EHE cards currently references 2022/23 growth only. DfE published
approximately 57,000-60,000 EHE children in 2018/19 (pre-pandemic). Adding this as a constant
in the JS (or to build.py RAW injection) would unlock a stronger "up X% since before the
pandemic" framing on EHE share cards.
Why: Consistent pre-covid comparison story across all three metrics.
Where to start: build.py RAW extraction or a hardcoded EHE_BASELINE_201819 = 58000 constant
in template.html, with a note to verify from DfE LAIT data.
Depends on: Confirming the exact DfE figure from primary source before publishing.
