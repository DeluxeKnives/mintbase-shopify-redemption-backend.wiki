Now it's time to mint your NFTs. Currently, this package only supports NFTs that are on Mintbase, because it relies on Mintbase's API.

### Creating Your Store
This step is for those of you who do not have an NFT store yet. The process is simple, but will require the NEAR cryptocurrency, which you can purchase on Coinbase.  

Please follow [this guide](https://docs.mintbase.io/creating/store/deploy-fee) by Mintbase to create your store. Mintbase's website can be [found here](https://mintbase.io).  

![Mintbase Create Store Picture](https://2202550836-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-LodhLxRlN8XeuCalsaR%2Fuploads%2F3J9HFvqiX79La4dNWzuF%2FUntitled%20design%20(16).png?alt=media&token=1563f2d2-376e-42c0-a8af-23457c085e4f)

### Getting Your Mintbase Store ID
You will need to know your Mintbase Store ID for the backend to know which store to query NFT data from. This is the same as the contract address that you minted in the previous step.

You can view your Mintbase Store ID on the Mintbase website by going to Launchpad, then under Store Settings. Put this value in a safe space because you will need to put it in the `.env` file for the backend later.
![Mintbase Store ID](https://cdn.discordapp.com/attachments/617838827980980225/1043971415709335663/documentation.png)

### Requirements for Minting
You can learn how to mint your products into NFTs in the [Mintbase documentation](). But before you do that, there is an important requirement for each product that you mint.  

In the extra section of the NFT's metadata, you **must** include the Shopify productID of the product that is representative of the object. This must be called `shopify_productId` for the backend to understand. If this was done incorrectly, you will have to wait for a future release to allow for modifications.
![Add shopify_productId to Metadata](https://cdn.discordapp.com/attachments/617838827980980225/1043974332424130591/Screenshot_2022-11-20_at_1.41.06_PM.png)

If you don't know where to get the Shopify product ID, you can get it in the URL of the relevant product page in the Shopify admin interface.
![Find Shopify Product ID](https://cdn.discordapp.com/attachments/617838827980980225/1043976396650848366/shopify_product_id.png)

Some suggestions for minting your digital twin NFT include:
* Including a "type" in the Metadata to categorize the product.
* Including a 3D model of the object so that it can be used in future Metaverse integrations.
* Adding the link to the Shopify product as the "Website" value of the NFT.

Now it's time to set up MongoDB. Move on to the [next step](https://github.com/DeluxeKnives/mintbase-shopify-redemption-backend/wiki/Step-3:-Setting-up-MongoDB).
