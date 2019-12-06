To build `larsServer.zip` yourself:

* Download all the [Prerequisites](Prerequisites)
* Clone this repo
* Copy `gradle.properties.template` to `gradle.properties` and edit to point to your MongoDB and Liberty installation directories:
```libertyRoot=/Users/user/Documents/wlp```
```mongodExecutable=/Users/user/Documents/mongod```
* Launch Gradle from the root directory to build the code, run the tests and produce the distribution archives: `gradle build dist`
* You should now have three files in the `build/distributions` directory: `larsServer.zip`, `larsClient.zip` and `bluemixServer.zip`

Now `larsServer.zip` can be [installed, configured and started](Downloading,-installing,-configuring-and-running-LARS#install-lars-into-liberty)