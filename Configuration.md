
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

## `contracts.rpc`
### What is Ethereum JSON-RPC
JSON-RPC is a simple remote procedure call protocol encoded in JSON (Extensible Markup Language), over the HTTP 1.1 protocol. The Ethereum JSON-RPC API is implemented as a set of Web3 object methods that allow clients to interact with the Ethereum blockchain.

### Where RPC url can be found

#### Public RPC
To access a public RPC URL, you can refer to [chainlist.org](https://chainlist.org/?search=42161). This website provides a list of public RPC URLs that you can use for your decentralized exchange SDK. Public RPC URLs are typically suitable for small to medium-sized projects utilizing the SDK.
#### Private RPC
If you require higher reliability and throughput, you have the option to subscribe to paid RPC providers. Private RPC providers offer enhanced performance and stability. However, it's worth noting that public RPC URLs are usually sufficient for most small and medium-sized projects using the SDK. For larger projects, you may consider utilizing private nodes.


##### List of recommended RPC providers.
* [NodeReal MegaNode](https://nodereal.io/meganode) (*has free subscription with normal limits*)
* [QuickNode](https://quicknode.com)