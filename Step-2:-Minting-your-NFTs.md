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

You gotta put in the shopify_productId

