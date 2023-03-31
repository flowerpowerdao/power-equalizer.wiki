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
- 