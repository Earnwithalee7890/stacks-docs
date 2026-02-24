# Developer Experience Guide

This guide is designed to help you build on Stacks more efficiently by leveraging the best tools and workflows.

## Fast Iteration with Clarinet
[Clarinet](https://github.com/hirosystems/clarinet) is the backbone of Stacks development. To speed up your workflow:

- **Use Simnet**: Run tests in the simulation environment for instant feedback.
- **Hot Reloading**: Clarinet automatically reloads your contracts when changes are detected.
- **Console Debugging**: Use `(print ...)` in your Clarity code to output values during Simnet execution.

## Tooling Cheat Sheet

| Command | Description |
|---------|-------------|
| `clarinet check` | Check contracts for syntax errors |
| `clarinet test` | Run your project's test suite |
| `clarinet console` | Open an interactive REPL |
| `stx balance <address>` | Quickly check a wallet balance via CLI |

## Community Tools
The Stacks ecosystem has several community-built tools that enhance DX:
- **[stxer](https://stxer.xyz/)**: A powerful simulation UI for testing contract calls without writing scripts.
- **[Hiro Explorer Sandbox](https://explorer.hiro.so/sandbox)**: Test contract deployments and calls in a web-based environment.
- **[Leather Wallet](https://leather.io)**: The preferred wallet for interacting with dApps during development.

## Common Pitfalls & Solutions
- **Post-condition Failures**: Always double-check that your post-conditions match the expected asset transfers.
- **tx-sender vs contract-caller**: Remember that `tx-sender` is the original transaction signer, while `contract-caller` is the immediate caller of the function.
- **Integer Overflows**: Clarity handles numbers safely, but always ensure your math logic accounts for 128-bit constraints if dealing with large values.

## Additional Resources
- [Clarinet Documentation](https://docs.hiro.so/clarinet)
- [Stacks.js Documentation](https://docs.hiro.so/stacks.js)
- [Stacks Developer Discord](https://discord.gg/stacks)
