The most important documents to start with are the following:
 - [BackboneJS Getting Started]. The version of [Parse] that I'm using is closely derived from [BackboneJS] and the entire application is organized around [Backbone's style of routing].
 - [JQuery Mobile Pages] describe the structure of the UI for the application.
 - [Parse Javascript Guide] describes the object and database structure

[Parse Javascript Guide]: <https://parse.com/docs/js/guide>
[JQuery Mobile Pages]: <http://demos.jquerymobile.com/1.4.5/pages/>
[BackboneJS Getting Started]: <http://backbonejs.org/#Getting-started>
[Backbone's style of routing]: <http://backbonejs.org/#Routing>
[RequireJS]: <http://requirejs.org/>
[JQuery Mobile]: <http://requirejs.org/>
[BackboneJS]: <http://backbonejs.org/>
[lodash]: <http://backbonejs.org/>
[Parse]: <https://www.parse.com/>

# Quickstart with Nitrous.io
Nitrous.io is a great remote workstation that I tend to use when I need to make changes to code like this on the fly.

Start up a workstation with the node.js configuration. Run the following commands to checkout the repository and run the nitrous initialization script. When it's done you will have the dashboard running on port 4000 and the website running on 8080. The default dashboard username and password is tmp. You can use the preview buttons to get at them.

    git clone https://github.com/gnu-lorien/yorick.git ~/code/yorick
    bash ~/code/yorick/dotfiles/initialize_nitrous.bash

# Quickstart with Cloud9
I've started using Cloud9 so there's also a quick start script for this.

Start up a workstation with the node.js configuration. Clone the yorick address from github https://github.com/gnu-lorien/yorick.git ~/code/yorick. Once it starts up, run the following command in the terminal:

    bash ~/workspace/dotfiles/initialize_nitrous.bash

You'll get the webapp running on the default port and connecting to a mongodb also hosted on C9.

# Using Parse-Server to Host Locally

I've been working lately to update Yorick to run under the latest [Parse Server] on your local box. Here's an outline of how to do that. This is roughly broken down into a few components:

* Database
* Parse API server
* Dashboard
* Yorick front-end

## Database: MongoDB

You need a local MongoDB installed in order to store the database back end. At the time of this writing the latest version was in the 3.2 series and worked fine. Most of the settings are entirely up to you except for failIndexKeyTooLong. You need to either add `--failIndexKeyTooLong=false` to the command line you use when starting mongod, or the following to the conf file:

    setParameter:
      failIndexKeyTooLong: false


## Parse Server

This is easiest using npm.

    npm install -g parse-server

I then started it with the following parameters:

    parse-server --appId SOME_ID --masterKey SOME_TEXT --databaseURI "mongodb://localhost:27017/parse" --mountPath "/parse/1" --cloud "/path/to/yorick/cloud/main.js"


## Parse Dashboard
To test that the API installed correctly, I used the parse dashboard project

    npm install -g parse-dashboard
    parse-dashboard --appId SOME_ID --masterKey SOME_TEXT --serverURL "http://localhost:1337/parse/1" --appName yorick

## Yorick Front End

Clone the latest Yorick and switch to the [migrate to parse server] branch. This has updated Cloud Code that works on your local host. Then from that base directory run:

    npm install
    node server.js

You should now have a locally hosted copy of the application.

[public]: <https://github.com/gnu-lorien/yorick/tree/master/public>
[migrate to parse server]: <https://github.com/gnu-lorien/yorick/tree/migrate_to_parse_server>
[MongoDB]: <https://www.mongodb.com/>

# With a Sandbox

If you want a private sandbox to be able to make more alterations to the database representation or the cloud code back-end, you'll need a parse account. Create an account with [Parse]. Send me the account details and I'll set up a sandbox for you to experiment with and send you the keys.

# Overview of Important Files
## [mobileRouter.js]
[mobileRouter.js]: <https://github.com/gnu-lorien/yorick/blob/master/public/scripts/app/routers/mobileRouter.js>

Handles the routing from the url-bar to the javascript code. Whenever you click on a button you're directed to the next page by updating the url. This file contains all of that routing url strings to javascript functions.

## [index.html]
[index.html]: <https://github.com/gnu-lorien/yorick/blob/master/public/index.html>
[javascript views]: <https://github.com/gnu-lorien/yorick/tree/master/public/scripts/app/views>

This is a single page application so the templates for each page of the application are in here. The top-level `div` tags are the core pages loaded using [JQuery Mobile]'s style. The top-level `script` tags are read in by the [javascript views] and used as templates.