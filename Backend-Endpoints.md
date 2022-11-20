This is a list of all of the endpoints that can be accessed. Refer to [this frontend](https://github.com/DeluxeKnives/dk-frontend) for examples on how it can be used.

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
Requires a body object in a JSON format with the following values:
- `nonceId`: the ID of the nonce object returned by /redemption/getNonce/:account.
- `nftID`: the ID of the NFT to redeem that the user owns.
- `accountID`: the name of a NEAR account that owns the NFT with ID `nftID`.
- `password`: a signed message. Should be signed by the NEAR account of `accountID`, where the message value is the `nonce` value returned by /redemption/getNonce/:account.  

Redeems an NFT for a Shopify discount code. Must have a signed message of a previously requested nonce from an account that owns the NFT with the ID specified. If already redeemed, the redemption code will be returned (still needs to be authenticated with a message). Returns an object:  
```javascript
{
  redemptionCode: string,
  checkoutLink: string
}
```

The `redemptionCode` is the Shopify discount code. The `checkoutLink` is a link that will automatically direct the user to a Shopify checkout page with the NFT's relevant product & discount already applied.