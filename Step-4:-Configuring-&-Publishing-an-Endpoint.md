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

### Using AWS for Production Deployment