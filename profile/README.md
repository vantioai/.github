# Vantio

**Vantio** builds the infrastructure control layer for autonomous AI. Optics observes, and it is available today. Phantom Engine is on the Roadmap: it will set limits for AI agents on the Linux servers you enroll. Vantio Enterprise, also on the Roadmap, will add governance on top.

Blind by design. Not a proxy. We do not read private conversations.

| Product | Job | List |
|---------|-----|------|
| [**Vantio Optics**](https://github.com/vantioai/vantio-open-core) | Observe | Free |
| [**Vantio Phantom Engine**](https://vantio.ai/phantom) | Control on enrolled Linux. Roadmap | Contact Vantio |
| **Vantio Enterprise** | Governance. Roadmap | Contact Vantio |

Phantom Engine lab result (runs 11 to 12 December 2026, signed off 12 December 2026): on four Google Cloud lab setups, each with a different Linux kernel, Phantom Engine build `63dccacb` refused a program in an enrolled workload access to a protected file (errno 13). The refusal held after one reboot, and each refusal was written to a signed ledger. The result covers those four lab setups and that build only. Enforcement for customers is not yet available.

Start with Optics:

```bash
npm install -g @vantio/cli
vantio run node agent.js
```

Python: `pip install vantio-agent-sdk`, then `vantio run python agent.py` or wrap with `shield()`. Prefixing `vantio run python` does not intercept by itself.

- Website: [vantio.ai](https://vantio.ai)
- Optics: [vantio.ai/optics](https://vantio.ai/optics)
- Docs: [vantio.ai/docs](https://vantio.ai/docs)
- Phantom Engine: [vantio.ai/phantom](https://vantio.ai/phantom)
- Pricing: [vantio.ai/pricing](https://vantio.ai/pricing)
