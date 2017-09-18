The homebridge-ambiclimate-thermostat plugin uses the Ambi Climate API to control your Ambi Climate device.  Ambi Climate use OAuth2 to authenticate interactions with their API, and as such it is necessary to register a OAuth Client with Ambi Climate.  Below are steps to be completed in order to register a Ambi Climate OAuth Client.

* Go to the Ambi Labs Dev Portal - https://api.ambiclimate.com/ - and log on using your Ambi Climate **username** (an email address) and **password**;
* In the top navigation bar, go to **OAuth Clients**;
* Click on the left side navigation panel **Create an App**;
* Complete the form by:
    * Giving the client a name e.g. homebridge
    * Entering the recommended callback URL - https://httpbin.org/get
    * Clicking the "I have read the Terms and Conditions" checkbox
* Click on your newly created OAuth Client to display its **client id** and **client secret**.  Record these values, as you will need them for your homebridge configuration.