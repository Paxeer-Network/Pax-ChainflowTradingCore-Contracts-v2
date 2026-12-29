# ChainFlow contracts

Solidity contracts for ChainFlow, written for the Paxeer Network (chain ID 125).

The ChainFlow programme is planned and not open yet. Current information: [chainflowtrading.com](https://chainflowtrading.com).

## Contracts

| File | Subject |
| --- | --- |
| `contracts/CapitalPool.sol`, `contracts/Vault.sol` | Pooled capital |
| `contracts/TraderAccountRegistry.sol` | Trader accounts |
| `contracts/TradeLedger.sol` | Record of trades |
| `contracts/PayoutManager.sol` | Payouts |
| `contracts/InsuranceFund.sol` | Reserve |
| `contracts/GovernanceManager.sol`, `contracts/OperatorRegistry.sol` | Parameters and operators |
| `contracts/KeeperIncentive.sol` | Keepers |
| `contracts/oracles/` | Price oracles |

## Compile and test

```bash
pnpm install
pnpm compile
pnpm test
```

Tests are in `test/`.

## License

See [LICENSE.md](LICENSE.md).
