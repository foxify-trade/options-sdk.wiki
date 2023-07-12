# Parameters and responses
Currently, the available specifications are provided in TypeScript typings. Additionally, you have the option to refer to the source code of the Solidity contracts for further details.

# Gas estimation
To estimate gas usage, we utilize a Gas Station mechanism. Its primary function is to multiply the original gas estimation by a configured factor to ensure the transaction's success.

# Parameters validation
Certain methods within the contract components have specific requirements in order to enhance user experience and convenience. These requirements pertain to the validation of method parameters.

# Methods
## Order management
### `core.contracts.createOrder`
Create order
### `core.contracts.closeOrder`
Close order
### `core.contracts.increaseOrder`
Increase order reserve
### `core.contracts.withdrawOrder`
Decrease order reserve

## Order interaction
### `core.contracts.acceptOrders`
Accept an order (create a position)