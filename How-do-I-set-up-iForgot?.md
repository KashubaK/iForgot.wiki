## Requirements

Here are some projects you'll need to set up first. iForgot uses the EdData API in order to pull data for verification in the password reset step, and the teacher tool. iForgot also uses the PowerShell API for executing the command necessary for changing the user's password within Active Directory. iForgot utilizes CAS for authenticating users, and verifying a user's changed credentials are able to be used.

* [EdData API](https://github.com/psd401/eddata-api)
* [PowerShell API](https://github.com/psd401/PowerShell-API)
* [CAS Server](https://github.com/apereo/cas) *Working on LDAP authentication, CAS won't be a requirement in the future.* 

---

* [Node.js](https://nodejs.org/en/download)
* [Ember CLI](https://ember-cli.com)
* [Docker](https://www.docker.com/products/docker) *Not really required, but highly recommended*


## Steps

First thing, acquire the iForgot source: `git clone https://github.com/psd401/iForgot.git`

There are some configurations you will need to edit before you're ready to run iForgot. Let's take a look at the Web Interface's configuration, you'll find this in `iForgot/config/mock_environment.js`. Scroll towards the bottom of this configuration and you'll find some `ENV["configuration"] = value` settings. You'll find colors, language, and server URL configurations you can change to your environment's needs. If there is something within the web interface you'd like to change but don't want to dig through the HTML, submit an issue and the proper configuration will be put in place. When you're done making changes, save and rename the `mock_environment.js` file to `environment.js`.

After you've dealt with that, run `ember build` within the `iForgot/` directory. This will build the iForgot web interface with your configurations within `iForgot/config/environment.js`. This will take around 5 minutes to complete. Note that whenever you need to edit configurations you will need to run `ember build` in order to compile the changes. If you're not familiar with Ember.js, `ember build` compiles all of the HTML templates into JavaScript code, and minifies all of the source (which uses ES2015/ES6 syntax) into code compatible (ES5) with all major browsers. The output of this process is located within the `iForgot/dist` directory. *See [Ember CLI Documentation](https://ember-cli.com/user-guide/#getting-started) for more details.*

When that is done, copy the `iForgot/dist` directory into `iForgot/node_server/`. Now that the Web Interface is built and ready, it's time to configure the back end to properly pull data from the EdData API, communicate with the PowerShell API to execute tasks, and authenticate with CAS. **Now we can make changes to the `iForgot/node_server/config/mock_config.js` file.**

Here you'll find fields where you can fit in the proper URLs for iForgot to reach out to. Explanations for these fields are in the values, but if you need more help feel free to submit an issue.

When you've filled out your configuration and are ready to test, simply run `node app.js` inside the `iForgot/node_server` directory. If all is well, open up a browser and head to `http://localhost:<your port>/`. iForgot does not have written tests, so you'll need to test functionality yourself (apologies, but unfortunately time isn't abundant). You'll find the three tools at `http(or https)://<host>:<port>/`, `http(or https)://<host>:<port>/forgot` and `http(or https)://<host>:<port>/teacher` for password change, reset and teacher tool. *If it isn't working for you, submit an issue, and include as much detail as possible.*


