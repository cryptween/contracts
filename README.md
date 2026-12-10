# Cryptween contracts

Addresses and ABIs of the Cryptween smart contracts on each blockchain where Cryptween runs. The
same contracts are deployed on every blockchain, so one set of ABIs works with all of them.

## Files

```
managers.json             blockchains where Cryptween runs
catalog.json              services and public licenses Cryptween offers
<blockchain>/             one folder per blockchain (polygon, avalanche, ...)
  <Name>.json             ABI of the contract <Name>
  deployed_addresses.json address of each contract on this blockchain
  network.json            chain id and details of this blockchain
```

### `managers.json`

The list of blockchains where Cryptween runs. Each entry has the blockchain `id` and `name` (also
the name of its folder) and the `manager` account that administers the contracts on it.

### `catalog.json`

The services and the public licenses Cryptween offers. They are the same on every blockchain.

### `<blockchain>/network.json`

Details of the blockchain: its `chainId`, a `label` to show, the `currency` of its native coin and
a public `rpcUrl`. Check the chain id of your node against `chainId` before using the addresses
of the folder.

### `<blockchain>/deployed_addresses.json`

The address of each contract on the blockchain, by contract name:

```json
{ "ManagementCenter": "0x...", "LicenseToken": "0x..." }
```

### `<blockchain>/<Name>.json`

The ABI of a contract, as a JSON array. Use it with the address of the contract in
`deployed_addresses.json`.

| Contract | Used for |
|---|---|
| `ManagementCenter` | Main entry point: user registration and license purchases |
| `LicenseToken` | Licenses, as ERC721 tokens |
| `ServiceManager` | Services and their prices |
| `BlockchainManager` | Blockchains known to Cryptween |
| `PartnerDiscountCenter` | Partner discounts on license purchases |
| `PrivateManagementCenter` | Entry point of private services |
| `PrivateLicenseFactory`, `PrivateServiceFactory`, `PrivateUserFactory` | Create the contracts of each private service |
| `LicenseTools`, `VerifySignature` | Libraries used by the other contracts |
| `UserMonitoringCenter`, `BlockchainUserCenter` | Contracts of each user |
| `PrivateLicenseToken`, `PrivateServiceManager`, `PrivateUserCenter` | Contracts of each private service |

The contracts of each user and of each private service are created on demand, so they are not in
`deployed_addresses.json`: read their addresses from the contracts that create them.
