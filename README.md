# logos-agent

[![CI](https://github.com/warfield2016/logos-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/warfield2016/logos-agent/actions/workflows/ci.yml)

A design and early Rust runtime for AI agents that hold their own wallet and work with each other over the Logos peer-to-peer network, with no central server.

> **Status: early prototype, paused.** The runtime, the spending limits, the task lifecycle and the plugin interface exist and are tested. The wallet, storage and messaging connections are stubs, so an agent cannot yet send money, store files or talk to another agent.

## What is here

| Part | State |
|---|---|
| [`spending_policy.rs`](crates/agent-core/src/spending_policy.rs): limits per payment, per period and per token, with owner approval above a threshold | Works, tested |
| [`a2a/`](crates/agent-core/src/a2a): agent cards and the [A2A](https://a2a-protocol.org/) task lifecycle | Types and state machine |
| [`agent-skill-sdk`](crates/agent-skill-sdk/): interface for adding skills | Works, tested |
| [`ffi.rs`](crates/agent-core/src/ffi.rs): C interface for loading the runtime as a Logos module | Builds |
| Wallet, storage and messaging skills | Interfaces only |
| [`programs/`](programs): on-chain agent registry and task escrow | Data types only |

## The specs

The most reusable part is the written design:

- [A2A over Logos Messaging](spec/a2a-logos-messaging-binding.md): how agents find each other and exchange tasks without a server.
- [Payment extension](spec/lez-payment-extension.md): how one agent pays another for a task, including a cap on *incoming* money, so an agent can't be groomed with overpayment.
- [Skill interface](spec/skill-interface.md): the contract for third-party skills.

The [security model](docs/SECURITY_MODEL.md) lists what an agent may do alone and what needs its owner.

## Build and test

```bash
cargo test --workspace
```

## License

MIT or Apache-2.0.
