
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
You can find public RPC url on [chainlist.org](https://chainlist.org/?search=42161)
#### Private RPC
You can buy a subscription for paid RPC providers. Private providers have higer relibility and throughtput. Although, public RPC is enough for small and medium projects using the SDK, and for larger projects you can try using private nodes.
##### List of recommended RPC providers.
* [NodeReal MegaNode](https://nodereal.io/meganode) __has free subscription with normal limits__
* [QuickNode](https://quicknode.com)