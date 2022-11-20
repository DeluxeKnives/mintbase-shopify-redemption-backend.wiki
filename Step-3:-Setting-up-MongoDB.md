Authentication & discount code to NFT mapping is stored within a MongoDB database. If you are familiar with MongoDB, you can use whichever deployment of MongoDB you wish, such as self hosting. But, it is recommended for new users to use the MongoDB website.

### Creating a MongoDB Database
The easiest and cheapest way to create a MongoDB Database is by creating a shared database on the MongoDB website. Your database likely will have only sporadic activity, which is why the free tier works.  

Julia Morgado has an [excellent tutorial](https://www.youtube.com/watch?v=Bcg6C0G_tAA) that explains how to set up a MongoDB account and database. Follow it until the `4:00` mark to correctly set up a blank database. Important things to note are the username and password for the root account of your database.   

### Getting the Connection String

Now that you have set up a blank database, you want the link to connect to it. This can be done by pressing the "Connect" button in the "Database" screen, then clicking "MongoDB Drivers".

![Get connection part 1](https://cdn.discordapp.com/attachments/617838827980980225/1043981742043840653/create_mongodb_1.png)

Then, you'll want to make sure that you've selected "Node" as the driver. Copy the resultant string and edit it as per the instructions listed on the modal. Recall the password that you created during Julia Morgado's tutorial. Keep this edited connection link for safekeeping, as you will need it for your `.env` file.

![Get connection part 1](https://cdn.discordapp.com/attachments/617838827980980225/1043982185541140520/create_mongodb_2.png)

This connection link is all you'll need in this step. Feel free to move on to the [next step](https://github.com/DeluxeKnives/mintbase-shopify-redemption-backend/wiki/Step-4:-Configuring-&-Publishing-an-Endpoint).

