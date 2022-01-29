## How to host
The official server is <https://cry-vs.herokuapp.com>. but maybe you want to host your own? no problem. Here's How to do it

### Finding a hosting service
The first thing you will need to do is figure out what hosting service you are going to use. we recommend [Heroku](https://heroku.com); they have a nice free plan, that will work well for our project. but this guide will work with any hosting service with node.js support, you can even host on your PC if you like. we have only tested this API on Linux and Windows (although it should be OS independent)

### Setting up the project
<details>
  <summary>Heroku Prerequisite</summary>
If using Heroku, you will need to do the following (after you have created your project)

- go to your app settings (https://dashboard.heroku.com/apps/your-app-name/settings) !! CHANGE "YOUR-APP-NAME" TO THE NAME OF YOUR APP !!
- Click "Add Buildpack"
- choose node.js

</details>
You need to set up your project in a way that runs the following command on startup `sh run.sh`. if you are using Heroku, this will already be set up for you.

Now, you need to add the env variables. the two required variables for this project are

- `DB_URL`: create a MongoDB database and put the URL here including the username and password if required.
- `PORT`: the port that the API will listen to. if you are using Heroku then this is not required.

<details>
 <summary>If using PC</summary>
If you are using your PC, then make a file called `.env` in the root directory and paste the following data:

```
DB_PASSWORD=DATABASE_PASSWORD_WITHOUT_QUOTES
PORT=80
```

Then you can edit it accordingly.
</details>

## How to contribute
This is an open-source project welcoming contributors with open arms. You may do whatever you want with the code as long as it is permissible by our [license](https://github.com/ProtagonistsWasTaken/crypto_versus/LICENSE). 