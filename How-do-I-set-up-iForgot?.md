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

After you've dealt with that, run `ember build production` within the `iForgot/` directory. This will build the iForgot web interface with your configurations within `iForgot/config/environment.js`. This will take around 5 minutes to complete.

When that is done, copy the `iForgot/dist` directory into `iForgot/node_server/`. 
