# Codex Adapter

Codex-specific guidance:

- Use fast local search such as `rg` when available.
- If `rg` is unavailable, use the next best local search tool.
- Preserve unrelated user changes.
- For a fresh ordinary review use `uaf work review <name> --work-session <session> --from codex --prompt "<review prompt>" --scope "<scope>" --save <pin>`. Check the selected profile with `--dry-run` before unfamiliar launches. For standalone review use `uaf adversarial-review --from codex --brand opposite --prompt "<review prompt>" --scope "<scope>"`. Address blockers and record the decision before committing non-trivial work.
- When using detached workers, keep working only on disjoint scope and rejoin with `uaf runtime wait` before closeout.
- Distinguish verified work from unverified work in final responses.
