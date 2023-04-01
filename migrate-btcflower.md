### `_registryState : [(TokenIndex, AccountIdentifier)]`
- mapping from token index to owner

### `_tokenMetadataState : [(TokenIndex, Metadata)]` 
- mapping from token index to metadata, always `#nonfungible : {
      metadata : ?Blob;
    };`  
- metadata encodes the corresponding asset as the index of the asset in `_assets` ( `0` index belongs to placeholder, so it's `tokenIndex + 1`)

### `_ownersState : [(AccountIdentifier, [TokenIndex])]`
- mapping from account identifier to owned tokens 

### `_tokenListingState : [(TokenIndex, Listing)]`
- all listings
```
  type Listing = {
    seller : Principal;
    price : Nat64;
    locked : ?Time;
  };
```

### `_tokenSettlementState : [(TokenIndex, Settlement)]`
- when a user locks a token, a settlement is created and the account the ICP has to be sent to returned
- on settlement, the entry is removed
```
type Settlement = {
    seller : Principal;
    price : Nat64;
    subaccount : SubAccount;
    buyer : AccountIdentifier;
  };
```

### `_paymentsState : [(Principal, [SubAccount])]`
- related to escrow payments, not needed for power equalizer

### `_refundsState : [(Principal, [SubAccount])]`
- not used

### `_usedPaymentAddressess : [(AccountIdentifier, Principal, SubAccount)]`
- related to escrow payments, not needed for power equalizer

### `_transactions : [Transaction]`
- record of all transactions
```
  type Transaction = {
    token : TokenIdentifier;
    seller : Principal;
    price : Nat64;
    buyer : AccountIdentifier;
    time : Time;
  };
```

### `_supply : Balance`
- total collection size

### `_minter : Principal`
- canister deployer

### `_nextTokenId : TokenIndex`
- used for minting

### `_assets : [Asset]`
- all the assets in this collection
- each token maps to an asset
```
  type Asset = {
    name : Text;
    thumbnail : ?File;
    highres: ?File;
    metadata: ?File;
    payload : File;
  };
```

### `isShuffled : Bool`
- has the collection been revealed yet

### `_saleTransactions : [SaleTransaction]`
- only transactions that occurred during sale
- because of batch sale `tokens` is an array (only difference to `transactions`
- 
```
  type SaleTransaction = {
    tokens : [TokenIndex];
    seller : Principal;
    price : Nat64;
    buyer : AccountIdentifier;
    time : Time;
  };
```

### `_salesSettlementsState : [(AccountIdentifier, Sale)]`
- irrelevant because sale is over

### `_failedSales : [(AccountIdentifier, SubAccount)]`
- irrelevant because sale is over

### `_tokensForSale : [TokenIndex]`
- irrelevant because sale is over

### `_soldIcp : Nat64`
- irrelevant because sale is over and not being used in the canister

### `_whitelist : [AccountIdentifier]`
- irrelevant because sale is over
