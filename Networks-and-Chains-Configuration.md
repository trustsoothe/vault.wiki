# Networks and Chains Configuration

This page describes how our project manages network configurations. These configurations power various aspects of our application, from the list of supported networks and chains to UI elements such as currency symbols and explorer URLs, disabling and enabling features.The configuration files are stored in JSON format and served from a CDN for ease of maintenance and updates.

The CDN is configured at build time using an ENV variable: NETWORKS_CDN_URL

Below is an overview of the main types and interfaces used in these network settings. While we draw from an example configuration, **we will not provide the full JSON file** here. Instead, we’ll break down the meaning of each field and how it is used.

---

## Overview of Network Settings

### 1. `Network` Interface

Each entry in the configuration array represents a single `Network`. This interface defines all the properties necessary to identify and interact with a specific blockchain or testnet.

| Property                         | Type                         | Description                                                                                                                                                                                                                                 |
|---------------------------------|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **id**                           | `string`                      | A unique identifier (usually a UUID) for the network.                                                                                                                                                                                      |
| **label**                        | `string`                      | A user-friendly name for the network (e.g., "Ethereum Mainnet," "BSC Testnet," etc.).                                                                                                                                                      |
| **protocol**                     | `SupportedProtocols`          | The underlying protocol the network implements (e.g., `Ethereum`, `Pocket`, `Cosmos`, etc.).                                                                                                                                               |
| **chainId**                      | `string`                      | The numeric or string chain ID of the network (for EVM networks, typically an integer like `"1"`, `"56"`, `"137"`, etc.).                                                                                                                  |
| **chainIdLabel**                | `string`                      | A descriptive label for the chain ID (e.g., "Ethereum Mainnet"). Useful for display in the UI.                                                                                                                                             |
| **currencySymbol**               | `string`                      | The native currency symbol of the network (e.g., `ETH`, `BNB`, `POKT`).                                                                                                                                                                    |
| **coinGeckoId**                  | `string`                      | The CoinGecko ID used for token price lookups. This can be empty if it’s not supported or unknown.                                                                                                                                         |
| **decimals**                     | `number`                      | The number of decimal places used by the network’s native currency. For example, ETH has 18 decimals, while POKT has 6.                                                                                                                    |
| **isTestnet**                    | `boolean`                     | Indicates whether this network is a testnet. Useful for differentiating between mainnets, testnets, and dev environments.                                                                                                                  |
| **isDefault**                    | `boolean`                     | A flag to note if this network is among the default networks for a given protocol in the application’s default configuration.                                                                                                               |
| **iconUrl**                      | `string`                      | A URL pointing to an icon image that represents the network (e.g., a chain logo).                                                                                                                                                          |
| **rpcUrl**                       | `string`                      | The RPC endpoint URL used for network interactions such as sending transactions or querying blockchain data.                                                                                                                               |
| **apiUrl**                       | `string \| undefined`         | The API REST URL used for network queries not available in the RPC for Shannon (Cosmos) networks.
|
| **explorerAccountUrl**           | `string`                      | A URL template for viewing an address on a block explorer. The string `:address` is replaced at runtime to produce a valid link.                                                                                                            |
| **explorerAccountWithAssetUrl?** | `string \| undefined`         | A URL template for viewing a specific token contract and address on a block explorer (used when dealing with ERC-20 tokens, etc.).                                                                                                         |
| **explorerTransactionUrl**       | `string`                      | A URL template for viewing a transaction on a block explorer. The string `:hash` is replaced at runtime to produce a valid link.                                                                                                           |
| **transferMinValue**             | `string`                      | The minimum transfer value (as a string) to ensure the user does not send dust amounts or below any chain-specific requirements.                                                                                                            |
| **assetPlatformId?**            | `string \| undefined`         | Another ID used by certain external services (e.g., CoinGecko) for more specific token or network lookups.                                                                                                                                |
| **addressPrefix?**              | `string \| undefined`         | For non-EVM networks (e.g., Cosmos-based or Pocket), this prefix might be required to identify valid addresses.                                                                                                                             |
| **isProtocolDefault?**           | `boolean \| undefined`        | Indicates whether this network is the default for its respective protocol (useful when multiple networks share a protocol).                                                                                                               |
| **wip?**                         | `NetworkNotice \| undefined`  | A `NetworkNotice` that highlights the network is a “Work in Progress” or incomplete. It can show disclaimers or warnings to users.                                                                                                         |
| **notices?**                     | `NetworkNotice[] \| undefined`| A list of `NetworkNotice` items to inform users about special constraints or upcoming changes.                                                                                                                                              |

---

### 2. `NetworkFeature` Enum

```ts
export enum NetworkFeature {
  Swap = 'Swap',
  Send = 'Send',
  Balance = 'Balance',
  CreateAccount = 'CreateAccount',
  PoktTransactionActions = 'PoktTransactionActions',
  Assets = 'Assets',
}
```

`NetworkFeature` is an enumeration that represents possible features or capabilities for a given network. For example, Swap might not be enabled for a certain network, or `PoktTransactionActions` may only apply to the Pocket protocol.

### 3. `NetworkNotice` and `NetworkNoticeReference`

**`NetworkNotice`** objects are used to display temporary or permanent notices/warnings about a specific network. They can also disable certain `NetworkFeature`s if necessary.

| Property                | Type                          | Description                                                                                                           |
|-------------------------|-------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| **name**               | `string`                       | The identifier for the notice (e.g., "DeprecatedBridge").                                                            |
| **showAsTag?**         | `boolean`                      | If `true`, a small tag or badge can be shown in the UI (instead of a full notice).                                    |
| **color?**             | `string`                       | A hex color code for styling the notice or tag (e.g., `#e2eeff`).                                                    |
| **descriptionTitle**    | `string`                       | A short title for the notice dialog or tooltip.                                                                       |
| **descriptionContent**  | `string`                       | The content body explaining what the notice is about.                                                                 |
| **references?**         | `NetworkNoticeReference[]`     | A list of references (links) that provide more information.                                                           |
| **disables?**           | `NetworkFeature[]`             | A list of features to disable while this notice is active.                                                            |

**`NetworkNoticeReference`** provides an optional set of references or external links:

| Property  | Type     | Description                                        |
|-----------|----------|----------------------------------------------------|
| **title** | `string` | The visible text or label for the link reference.  |
| **url**   | `string` | The actual URL to the external resource.           |

