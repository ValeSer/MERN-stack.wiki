Welcome to the MERN-stack wiki!

# MERN Stack project tutorial

- Create a repository on Github
- Open IDE: I am using Visual Studio Code
- Clone repository locally
- Create a new folder called MERN_SHOPPING_LIST
- BE CAREFUL TO INSTALL EVERYTHING INSIDE THE CORRECT FOLDER!!! I had to remove it.
- Run npm install
- Press enter filling up with entry point <server.js> author <your name> and press enter
- Npm i express body-parser mongoose concurrently
- npm i -D nodemon
- In package.jason change line 7 into "start": "node server.js"
- “server": "nodemon server.js" (#it doesn’t need updating the server every time)
- create a new file called server.js
- Inside type: const express = require('express');
	const mongoose = require('mongoose');
	const bodyParser = require('body-parser');
	const app = express();

	//Bodyparser Middleware
	app.use(bodyParser.jason());

- Now we need a mongo db URI 
- Go to lab.com  sign up (free) and login
- Choose cloud provider( Amazon or Google cloud)
- PLAN TYPE FREE > continue
- AWS region: Europe…choose where you are
- Database name: mern_shopping  > continue
- Submit order and the blue key turns in a green check > it’s all set
- Click user tab and create databaseUser 
- All set: copy mongoldb URI 
- Install Mongo Shell for Mac OSX with this command:  brew install mongodb/brew/mongodb-community-shell
- Connect with the Mongo Shell with:
- mongo "mongodb+srv://valeser-mzcl3.mongodb.net/test"  --username Vale in my command line 
- Connect your application with: 
- mongodb+srv://Vale:<password>@valeser-mzcl3.mongodb.net/test?retryWrites=true&w=majority
	(Replace <password> with the password for the Vale user.
	When entering your password, make sure that any special characters 	are URL encoded.)

- create a folder called config and inside a file called keys.js
In keys.js type:
	module.exports = {
    	mongoURI: 'mongodb+srv://Vale:<my password in Mongo>@valeser-mzcl3.mongodb.net/	test?retryWrites=true&w=majority'
	}
- in server.js:
	// DB Config
	const db = require('./config/keys').mongoURI;

	//Connect to Mongo
	mongoose
	.connect(db)
	.then(() => console.log('MongoDB Connected...'))
	.catch(err => console.log(err));

	const port = process.env.PORT || 5000;

	app.listen(port, () => console.log(`Server started on port ${port}`));





