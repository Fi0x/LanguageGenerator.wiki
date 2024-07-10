This page explains, how you can run the web-server on a raspberry-pi.

# Pi-setup
## Database setup
Follow the instructions on [this page](https://github.com/Fi0x/LanguageGenerator/wiki/Database), to setup a database with docker, or to configure your custom database.

# Create and run the web-server
## .war-file and properties
Update the [application.properties](https://github.com/Fi0x/LanguageGenerator/wiki/Configure-application.properties)-file before you build the .war-file, so that the properties match the ones your database has.

If you have already built the .war-file, but need to adjust some properties to work with your database, you can create an external [application.properties](https://github.com/Fi0x/LanguageGenerator/wiki/Configure-application.properties)-file.

## Run the web-server
Make sure, that your database is reachable, before you launch the web-server.

To run the web-server, run `java -jar PATH_TO_YOUR_WAR_FILE/WAR_FILE_NAME.war`