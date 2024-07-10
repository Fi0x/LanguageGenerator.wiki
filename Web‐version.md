# Overview

# Setup
## Create .war-file
To run the application, you need the .war-file of it. If you don't have a version of it, or want to use a modified version of the tool, you can build the .war-file with `mvn clean package`.

Generating the .war-file yourself, allows you to edit the code, and the [application.properties](https://github.com/Fi0x/LanguageGenerator/wiki/Configure-application.properties)-file, before you build. This can be very useful, if you don't want to put a custom `application.properties`-file next to your .war-file when you run it.

## Create docker-file