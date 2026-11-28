# Macro / abstraction design — <name>

- Mechanism: function | decorator | context manager | callback | config-driven builder | Lispyn macro (version: <…>)
- Problem: <which repetition, where (≥2 consumers)>
- Interface: <signature / syntax>
- Inputs: <…>
- Outputs: <…>
- Side effects: <files written, global state changed — all logged>
- Parameters affecting results (must be explicit): <…>
- Generated code reviewable at: <path, if macro expansion/compilation applies>
- Alternatives considered: <…>
- Validation: <tiny-input check; result>
- Dependencies added: <none | … (authorized on …)>
