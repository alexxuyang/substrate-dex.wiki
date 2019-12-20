# Token Module

## Token Entity

Everyone can issue a token, with a token ***symbol***, and ***total supply***.

We define the token object as:

```Rust
struct Token<Hash, Balance> {
    pub hash: Hash,
    pub symbol: Vec<u8>,
    pub total_supply: Balance,
}
```

## Events

Because substrate runtime can deposit event to let the client know what happen in the blockchain, we need define some events related to token.

```Rust
Issued(AccountId, Hash, Balance)
Transferred(AccountId, AccountId, Hash, Balance)
Freezed(AccountId, Hash, Balance)
UnFreezed(AccountId, Hash, Balance)
```

## Storage

```Rust
Tokens get(token): map T::Hash => Option<Token<T::Hash, T::Balance>>;
Owners get(owner): map T::Hash => Option<T::AccountId>;
BalanceOf get(balance_of): map (T::AccountId, T::Hash) => T::Balance;
FreeBalanceOf get(free_balance_of): map (T::AccountId, T::Hash) => T::Balance;
FreezedBalanceOf get(freezed_balance_of): map (T::AccountId, T::Hash) => T::Balance;

OwnedTokens get(owned_token): map (T::AccountId, u64) => Option<T::Hash>;
OwnedTokensIndex get(owned_token_index): map T::AccountId => u64;

Nonce: u64;
```

- We use ***Tokens*** map key/value pair to store token's Hash (Key) and token entity (value)
- We use ***Owners*** map key/value pair to store token's Hash and token's creator's account ID
- We use 