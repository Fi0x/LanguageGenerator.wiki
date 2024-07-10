This page explains, how you can run the web-server on a raspberry-pi.

# Pi-setup
## Install docker
Docker will be used, to host a database, that your web-server can connect to. If you already have a database, that you want to use, you can skip this step.
1. Use `sudo apt update` and `sudo apt upgrade` to get your pi up-to-date.
2. Use `sudo apt install docker` to install docker
3. Add user to the docker-group with `sudo usermod -a -G docker ${USER}`
4. Add docker to autostart with `sudo systemctl enable docker`

## Start docker-container
The container will be used, to host a database for your web-server. You can ignore this step, if you already have a database, that you want to use instead.
### Initial start of the container
- To start a container with a mysql database for the first time, run `docker run --name mysql --env MYSQL_DATABASE=languages --env MYSQL_PASSWORD=122 --env MYSQL_ROOT_PASSWORD=1234 --env MYSQL_USER=dummyUser --publish 3306:3306 --restart unless-stopped -v languages-volume:/var/lib/mysql mysql:latest`
  - Container name (`mysql`): The name of the docker-container
  - Environment variables (Those should match the settings in your [application.properties](https://github.com/Fi0x/LanguageGenerator/wiki/Configure-application.properties)-file):
    - MYSQL_DATABASE (`languages`): The name of the database
    - MYSQL_PASSWORD (`123`): The password for the user, that is used to log into the database
    - MYSQL_ROOT_PASSWORD (`1234`): The password for the root user, that has access to the database
    - MYSQL_USER (`dummyUser`): The username, that should be used to log into the database
  - Run options:
    - --publish (`3306:3306`): The port, on which the database is reachable for the application. Should match the database-port in the [application.properties](https://github.com/Fi0x/LanguageGenerator/wiki/Configure-application.properties)-file
    - -v (`languages-volume:/var/lib/mysql`): The volume, that will be used to store the database, even when the container is not running
  - Image-id (`mysql:latest`): The docker-image that should be used for the container. Changing this part also requires an update to the [application.properties](https://github.com/Fi0x/LanguageGenerator/wiki/Configure-application.properties)-file
- If you have started the docker-container before and just need to start it again (because the pi rebooted for example), you should use `docker start` instead of the `run` command

## Initialize the database
When you use a new database for the first time, you need to add 2 tables manually, since they are not created by the application itself on startup. The tables can be added, by running `src/main/resources/schema.sql`.

## .war-file and properties
Update the [application.properties](https://github.com/Fi0x/LanguageGenerator/wiki/Configure-application.properties)-file before you build the .war-file, so that the properties match the ones your database has.

If you have already built the .war-file, but need to adjust some properties to work with your database, you can create an external [application.properties](https://github.com/Fi0x/LanguageGenerator/wiki/Configure-application.properties)-file.

## Run the web-server
Make sure, that your database is reachable, before you launch the web-server.

To run the web-server, run `java -jar PATH_TO_YOUR_WAR_FILE/WAR_FILE_NAME.war`