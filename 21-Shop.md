# Target
Get the item from the [shop](https://github.com/r1oga/ethernaut/tree/forge/lib/levels/Shop.sol) for less than the price asked.**

# Weakness
Like for the [Level 11 - Elevator](https://github.com/r1oga/ethernaut/wiki/11.-Elevator), `Shop` relies on an interface to interact with another contract whose implementation is unknown. An attacker can create a contract that implements its own version of this function.

# Solidity Concepts
## [Interfaces](https://solidity.readthedocs.io/en/latest/contracts.html#interfaces)
## [Inheritance](https://solidity.readthedocs.io/en/latest/contracts.html#inheritance)



# Hack
`buy()` is calling `price()` twice:
1. In the conditional check: the price returned must be higher than 100 to pass
2. To update the price: here is the opportunity to return a value lower than 100.

So we need to implement a malicious `price` function that:
- returns a value higher than 100 on its first call
- returns a value lower than 100 on its second call

# Security Takeaways
- Don't let interface functions unimplemented.
- It is unsafe to approve some action by double calling even the same view function.
