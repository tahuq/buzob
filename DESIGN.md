# buzob design notes

These design notes explain why buzob keeps its symbol map report sorted, small and free of runtime dependencies.

Goal: symbol map for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- ISO 4217 codes change when currencies are redenominated, so this case is handled explicitly.
