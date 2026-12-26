# DepositCashierV2

A Solidity smart contract for securely accepting ERC-20 deposits. Every deposit is authorized by an off-chain EIP-712 signature and verified on-chain before any tokens are transferred.

## How it works

1. The off-chain signer authorizes a deposit by signing its details.
2. The buyer approves the contract to spend their tokens.
3. The buyer calls `deposit` with the deposit details and signature.
4. The contract verifies the signature, collects the tokens, and records the deposit.

## Security features

- **Signed authorization:** each signature is bound to the buyer, token, amount, chain, and contract address.
- **Replay protection:** each nonce can be used only once per buyer.
- **Expiry:** signatures are rejected after their expiry time.
- **Token allowlist:** only approved ERC-20 tokens are accepted.
- **Reentrancy protection:** deposits use a reentrancy guard and safe token transfers.

## EIP-712 signature

Domain: name `DepositCashierV2`, version `1`, plus the chain ID and contract address.

```text
Deposit(address buyer,uint256 user_id,address token,uint256 amount,uint256 nonce,uint256 exp)
```

## License

MIT
