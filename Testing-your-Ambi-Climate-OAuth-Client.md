These instructions are intended to help resolve API authentication issues reported by the plugin in its use.  It uses a script associated with a API wrapper used by the plugin.  It should return a list of devices associated with your account.

* In a temporary directory install the module `node-ambiclimate` using npm

`npm i node-ambiclimate`

* Change directory into `node-ambiclimate`
* Change directory into `test`
* Edit the script `test-node-ambiclimate` using your favourite text editor (e.g. vi or Atom)
* Modify the declaration block to reflect your implementation by providing values for `clientId`, `clientSecret`, `username` and `password`
* Run `test-node-ambiclimate` on the command line

`node test-node-ambiclimate`