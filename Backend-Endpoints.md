This is a list of all of the endpoints that can be accessed.

### GET /redemption/check/:nftID
- `nftID`: the ID of an NFT in the Mintbase store.  

Returns `true` if the NFT of ID `nftID` has already been redeemed for a discount code. `false` if otherwise.

### GET /redemption/checkBatch/:nftIDs
- `nftIDs`: a list of NFT IDs in the Mintbase store, formatted as commas. Example: `0,1,2,3,4...`.  

Returns a dictionary of boolean values, where the key is an NFT ID and the value is `true` if that ID has been redeemed for a discount code and `false` if otherwise.

### GET /redemption/getNonce/:account
- `account`: the name of a NEAR account.  

Creates a nonce for a wallet to authorize with.  
Returns an object. `nonce` is the nonce to sign and `id` is the ID of the nonce document.
```javascript
{
  nonce: string,
  id: string
}
```

### POST /redemption/redeemMirror