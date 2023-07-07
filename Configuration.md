
# Example
```{
  api: {
    url: 'https://api-options.prd.foxify.trade',
  },
  contracts: {
    rpc: 'https://arbitrum-one.publicnode.com',
    privateKey: '7aaaaaa123aaaaa567aaaaaaaaaaaaabeaaaaadaeccaaaaaaadfaaaaaaaa7890e',
    address: {
      core: '0xF3713169355ce882A6148Ea07e6B667D075640d2',
      stable: '0xaf88d065e77c8cc2239327c5edb3a432268e5831',
    }
  }
}
```
## API module configuration
### `api.url` // TODO: rate limits ?
URL of the foxify options server
### `api.token`
Token to access API // TODO: add generate link

## Contracts module configuration

### `contracts.rpc`
#### What is Ethereum JSON-RPC
JSON-RPC is a simple remote procedure call protocol encoded in JSON (Extensible Markup Language), over the HTTP 1.1 protocol. The Ethereum JSON-RPC API is implemented as a set of Web3 object methods that allow clients to interact with the Ethereum blockchain.

#### Where RPC url can be found

* Public RPC
To access a public RPC URL, you can refer to [chainlist.org](https://chainlist.org/?search=42161). This website provides a list of public RPC URLs that you can use for your decentralized exchange SDK. Public RPC URLs are typically suitable for small to medium-sized projects utilizing the SDK.
* Private RPC
If you require higher reliability and throughput, you have the option to subscribe to paid RPC providers. Private RPC providers offer enhanced performance and stability. However, it's worth noting that public RPC URLs are usually sufficient for most small and medium-sized projects using the SDK. For larger projects, you may consider utilizing private nodes.


###### List of recommended RPC providers.
* [NodeReal MegaNode](https://nodereal.io/meganode) (*has free subscription with normal limits*)
* [QuickNode](https://quicknode.com)

### `contracts.privateKey`
An Ethereum private key is a randomly generated 256-bit (64-character hexadecimal) number that serves as a unique identifier and secret key for an Ethereum account. It is a crucial component in accessing and controlling the funds and smart contracts associated with the account.

To generate an Ethereum private key, you can use various Ethereum wallet software or hardware wallets. Here are some popular options where you can obtain or generate an Ethereum private key:

1. Wallet Software:
    1. MetaMask: MetaMask is a browser extension wallet that allows you to create an Ethereum account and generates a private key within the wallet.
    1. MyEtherWallet (MEW): MEW is a web-based wallet that enables you to generate an Ethereum private key directly on the website.
    1. Trust Wallet: Trust Wallet is a mobile wallet that supports Ethereum and other cryptocurrencies. It provides a simple account creation process that includes generating a private key.
1. Hardware Wallets:
    1. Ledger Nano S or Ledger Nano X: These hardware wallets are widely trusted and provide a secure environment to generate and store Ethereum private keys.
    1. Trezor Model T: Trezor is another popular hardware wallet option that offers secure key generation and storage for Ethereum.
1. Manual Generation
    1. Advanced users with a deep understanding of cryptography can manually generate an Ethereum private key using cryptographic libraries or tools.
    1. **However, manual generation is not recommended for inexperienced users due to the potential security risks and complexities involved.
Generating a private key manually requires a strong understanding of random number generation, entropy sources, and secure key management practices.**

When using wallet software or hardware wallets, it's important to follow the instructions provided by the respective wallet provider for generating an Ethereum private key. They typically guide you through the account creation process, including the generation of a private key.

### `contracts.address`
Describes smartcontract addresses that should be used.