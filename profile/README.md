# Verifiable Plan Format

**VPF** is an open file format for plans. A person or a program writes a plan, and any program can read it, check it
and run it, step by step. Every step says what is wanted, who does it and what proves it is done, and the proof is
written before the work begins.

Behind it stands one principle, **VEP**: every plan is a **vision** (what is wanted), an **execution** (who makes it,
and the making) and a **proof** (what shows it was made). VPF is VEP written down in a file.

```json
{
  "$schema": "vpf/1",
  "wish": "The monthly sales report, sent to the team",
  "steps": [
    { "id": "numbers", "do": "Export last month's sales.", "by": "algorithm", "run": "export-sales" },
    { "id": "report", "do": "Write the report from {{numbers}}.", "by": "agent",
      "proof": { "by": "person", "ask": "Send this report to the team?" } }
  ]
}
```

Version 1 is a draft. Read it, try it and tell us what you think at
**[verifiableplanformat.org](https://verifiableplanformat.org)**.

## Repositories

| Repository | What it holds |
| --- | --- |
| [vpf](https://github.com/verifiableplanformat/vpf) | The specification, JSON Schema, examples, conformance cases and the site. |
| [rust-sdk](https://github.com/verifiableplanformat/rust-sdk) | Read, check and show plans from Rust, with the `vpf` command. |
| [typescript-sdk](https://github.com/verifiableplanformat/typescript-sdk) | The same, from TypeScript and JavaScript. |
| [python-sdk](https://github.com/verifiableplanformat/python-sdk) | The same, from Python. |
| [runner](https://github.com/verifiableplanformat/runner) | The reference runner, `vpf-run`: runs a plan and proves each step. |

Code, schema and examples are under the Apache License 2.0; guide text is also under CC BY 4.0.
