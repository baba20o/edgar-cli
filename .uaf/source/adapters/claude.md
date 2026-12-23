# Claude Adapter

Claude-specific guidance:

- Prefer concise startup orientation over broad context loading.
- Use UAF memory and ledger slices only when they are relevant to the task.
- Preserve unrelated user changes.
- For a fresh ordinary review use `uaf work review <name> --work-session <session> --from claude --prompt "<review prompt>" --scope "<scope>" --save <pin>`. Check the selected profile with `--dry-run` before unfamiliar launches. For standalone review use `uaf adversarial-review --from claude --brand opposite --prompt "<review prompt>" --scope "<scope>"`. Address blockers and record the decision before committing non-trivial work.
- When using detached workers, keep working only on disjoint scope and rejoin with `uaf runtime wait` before closeout.
- Distinguish verified work from unverified work in final responses.
