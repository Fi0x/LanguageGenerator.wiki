# Overview

# Setup
## Create .war-file
To run the application, you need the .war-file of it. If you don't have a version of it, or want to use a modified version of the tool, you can build the .war-file yourself.

1. Update the [application.properties](https://github.com/Fi0x/LanguageGenerator/wiki/Configure-application.properties)-file before you build the .war-file, so that the properties match the ones your [database](https://github.com/Fi0x/LanguageGenerator/wiki/Database) has. This can be very useful, if you don't want to put a custom `application.properties`-file next to your .war-file when you run it.
2. If you want to, update or change the code before building.
3. Use `mvn clean install` to generate the .war-file.

If you have already built the .war-file, but need to adjust some properties to work with your [database](https://github.com/Fi0x/LanguageGenerator/wiki/Database), you can create an external [application.properties](https://github.com/Fi0x/LanguageGenerator/wiki/Configure-application.properties)-file.

## Create docker-file