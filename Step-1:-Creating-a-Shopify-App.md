Before you can mint digital twin NFTs, you need to know what product you're twinning. You will need to set up a Shopify store if you haven't already. If you haven't set up a Shopify store yet, then you can [learn how to here](https://www.shopify.com/start).

### Creating a Custom Shopify App
This repository generates redemption codes, but to do so it needs access to your Shopify store. This can be done by creating a custom Shopify app. For now, it's best to do this yourself instead of depending on one that we officially publish, because this gives you greater control and is in the spirit of decentralization.  

To create a custom Shopify app, you will have to follow parts of [this guide provided by Shopify](https://help.shopify.com/en/manual/apps/custom-apps). The relevant steps are also copied from the guide and pasted below:

**Enabling Custom Shopify Apps:**
1. From your Shopify admin, click Settings > Apps and sales channels.
2. Click Develop apps.
3. Click Allow custom app development.
4. Read the warning and information provided, and then click Allow custom app development.

**Creating the App:**
1. From your Shopify admin, click Settings > Apps and sales channels.
2. Click Develop apps.
3. Click Create a custom app.
4. In the modal window, enter the App name and select an App developer. The app developer can be the store owner, or any staff or collaborator account with the Develop apps permission.
5. Click Create app.

### Giving the Correct API Scopes
As of the current state, there are only five scopes that the backend needs: `write_discounts, read_discounts, write_price_rules, read_price_rules, read_products`.  

Search for "Discount" to find the first four. They are necessary to create new discounts for your NFT purchasers.
![Search Discount for API Scopes](https://cdn.discordapp.com/attachments/617838827980980225/1043717684472320030/Screenshot_2022-11-19_at_8.41.21_PM.png)

Just search for "read_products" for the last API scope. This scope is required so that the system knows how much to discount for each digital twin.
![Search for read_products for API Scope](https://cdn.discordapp.com/attachments/617838827980980225/1043718237029937163/Screenshot_2022-11-19_at_8.43.34_PM.png)

### Getting the Access Key And Shop ID
This is the most important part: getting the access key so that the backend works. You need to install your app so that you can get your API token.

1. Click Install app.
2. In the modal window, click Install app.
3. Get the access token. **COPY IT AND SAVE IT SOMEWHERE SAFE, YOU CAN ONLY SEE IT ONCE!**

Ok, now that you have the access key with the correct API scopes, there's only one last piece of information you need from Shopify: the Shopify shop ID. You can easily get it by looking at the URL of your store's admin page:

![Shopify Admin URL](https://cdn.discordapp.com/attachments/617838827980980225/1043745904068403200/Screenshot_2022-11-19_at_8.53.51_PM.png)

In this example, the Shopify shop ID was `deluxeknives.myshopify.com`.

After you have both the Shopify shop ID and the access key safely copied and stored in a file for later use, you can move on to the [next step](https://github.com/DeluxeKnives/mintbase-shopify-redemption-backend/wiki/Step-2:-Minting-your-NFTs).