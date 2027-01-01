# Phase 2 / Phase 3 historical evidence recovery

**Archive date:** 2026-10-10  
**Recovery type:** verbatim historical evidence; no results regenerated.

## Source archives

| Archive | SHA-256 |
|---|---|
| MTech_Guide_Validation_Evidence.zip | 3a45ec4f6c13e6acdbad4e6f3f9449cbd74d1be95144d53bf6cfcabb0358c47a |
| MTech_Four_Phase_Complete_Evidence.zip | 40027c0d210bdc5909154a25dd9644a6727434bd3c32054ba278d7178111bab4 |

## Recovered Phase 2 output

- Original path: `phase_workflow/phase_02_parsing/results/uart_knowledge.json`
- Archived path: `phase_workflow/phase_02_parsing/results/archive_2026-10-10/uart_knowledge.json`
- SHA-256: `3eed5160c8d9fc9c778ddd9fb7b794fd9bce0f9094b7ea1f412e80455bf82263`
- Four UART modules are represented.
- The four archived RTL SHA-256 values match the UART source hashes recorded in the Phase 3 evaluation summary and the Phase 4 repeatability evidence.
- This is the historical baseline. It predates the later `module_specifications` addition to the parser and is not claimed as output from that later revision.

## Recovered Phase 3 baseline

- Original path: `phase_workflow/phase_03_ai_verification/results/evaluation_summary.json`
- Archived path: `phase_workflow/phase_03_ai_verification/results/archive_2026-10-10/evaluation_summary.json`
- SHA-256: `d8e375290152c9c88f1391eff684813c239bd56ae21583ba2c0807d0d1c054d8`
- Status: PASS.
- CPB values: 8, 16, 32 and 64.
- Directed: 10 scenarios, 60% minimum defined-bin coverage, 30,116 checks, zero failed.
- Deterministic random: 10 scenarios, 20% minimum defined-bin coverage, 30,116 checks, zero failed.
- Initial Hermes: 10 scenarios, 100% minimum defined-bin coverage, 36,408 checks, zero failed.
- The recovered full execution log is `uart_ai_full_execution.log`, SHA-256 `70a0dd569e71f64716ea8ef5747fda38cbd9e16e858e37b6b7c2cd6083d2455d`.
- The earlier failed attempt log is retained separately as historical evidence; it is not represented as the final successful run.

## Repeatability and mutation study interpretation

- Five fresh Hermes trials: 98.0% mean defined-bin coverage; four of five achieved 100%, one achieved 90%. This is not evidence of statistical independence.
- Five raw Hermes calls record a mean 13,412 input tokens, 2,031 output tokens and 33.64 seconds wall time (range 28.51–45.14 seconds). Monetary cost was not measured.
- The 14-mutant corrected-checker study and later 15-mutant corrected-checker study are separate experiments.
- In the 15-mutant study, the original checker score was 93.33% for AI and balanced-directed suites. The later corrected checker scored 100% for AI and balanced-directed, 82.0% protocol random and 47.34% payload random.
- The fifteenth false-start mutant was added post hoc; disclose this exploratory extension and do not imply a pre-registered comparison.
- The 100% result is over the selected mutants and ten predefined functional bins only, not all possible faults or structural coverage.

## Recovery boundary

The recovery bundle is available separately as `phase23_recovered_evidence.zip` in the conversation. Its SHA-256 is `8dba3276ccbc2b480621dfb8d6d390fafce26d93cf179df10288505412251671`. It contains the original Phase 2/3 artifacts, recovery README and per-file checksum manifest.

No RTL, testbench, parser, Hermes pipeline or historical simulation was changed or rerun during recovery. The archived Phase 2/3 baseline predates the later module-requirements prompt extension. A fresh run of that later aligned prompt remains a separate reproducibility task.
