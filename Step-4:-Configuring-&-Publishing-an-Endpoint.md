This is the final step, where you configure the `.env` file for local development or production deployment.

### Clone the Repository & Install Packages
The first step is to clone the repository to your local machine. You will need [git installed](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to do so. In the command line:
```
git clone https://github.com/DeluxeKnives/mintbase-shopify-redemption-backend.git
```

Next, you'll want to install the relevant packages while in the root directory. You will need [node installed](https://nodejs.org/en/download/) to do so.
```
npm install
```

### Configure the Environment File
This is part where you use all of the strings that you've been saving in the previous steps. First, in the root directory of the repository that you cloned, make a new `.env` file. In the file, fill in the relevant information like so: 
```
SHOPIFY_ACCESS_CODE=<THE ACCESS CODE THAT YOU GOT IN STEP 1>
SHOPIFY_DOMAIN=<THE SHOPIFY SHOP ID THAT YOU GOT IN STEP 1>
MINTBASE_SHOP=<THE MINTBASE SHOP ID THAT YOU GOT IN STEP 2>
NEAR_NETWORK=<"testnet" IF SHOP IS ON TESTNET, "mainnet" IF SHOP IS ON MAINNET>
DATABASE_URL=<THE CONNECTION URL THAT YOU GOT IN STEP 3>
SESSION_SECRET=<GENERATE A RANDOM STRING OF LETTERS, NUMBERS, AND SYMBOLS FOR THIS>
```

### Running Locally
Running the repository locally is a good way to see if things are working right. To start, run this command in the root directory:
```
npm start
```

You should see something like the following in the console:
![Console logs from starting](https://cdn.discordapp.com/attachments/617838827980980225/1043991551870767114/Screenshot_2022-11-20_at_2.49.33_PM.png)

By default, port 8080 of localhost is where the API can be accessed.

### Using AWS for Production Deployment
If you're technically inclined, you can deploy with any server you like. This is just a guideline on a possible way of doing it.  

To deploy with AWS, you will have to create an [AWS account](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/). Then, you will want to set up a container. Here’s a good series of videos by Sam Meech-Ward and others on how to set it up. Will require some knowledge of Linux & AWS, and will be very difficult for non-technical issues.

1. Set up the [node server](https://www.youtube.com/watch?v=oHAQ3TzUTro) (by Sam Meech-Ward)
2. Set up [NGINX to configure ports for HTTP](https://www.youtube.com/watch?v=_EBARqreeao) (by Sam Meech-WardO
3. Set up [SSL Encryption with NGINX](https://www.youtube.com/watch?v=wQcSql62zRo) (by SecureRandom)

**Troubleshooting:**
- **IMPORTANT:** in the third step, explained at the [7:28 timestamp](https://youtu.be/wQcSql62zRo?t=448), you likely want to delete the 405 redirection based on the request method. This blocks the preflight requests, which have `OPTIONS` request methods. You can also add `OPTIONS` to the if condition.
- If you get stuck with SSH for Amazon, [here is an additional helpful video](https://www.youtube.com/watch?v=yrqp7AC7JiQ) (by Open Source for Geeks).  


That's it for the deployment. Checkout the [API endpoints page](https://github.com/DeluxeKnives/mintbase-shopify-redemption-backend/wiki/Backend-Endpoints) to see how you can use this backend in your frontend.