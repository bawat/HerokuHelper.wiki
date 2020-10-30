### To get started with HerokuHelper, declare the following annotations with your own values.

* @HerokuApp(herokuAppName = "myAppName")
* @UploadToHeroku(environmentVariableName = "DISCORD_BOT_TOKEN")
* @UploadToHeroku(environmentVariableName = "twitter4j.oauth.accessToken")

***

_DISCORD_BOT_TOKEN_ and _twitter4j.oauth.accessToken_ will now be automatically checked to make sure they exist on runtime.

All enviroment variables are availible to Java through the Enumeration **heroku.HerokuEnvironmentVariables**.

6 Batch files have been automatically generated for your convenience.

1. START_SERVER : Set the number of Dynos to 1.
1. STOP_SERVER : Set the number of Dynos to 0.
1. OPEN_SERVER_LOGS: Displays the log history of the server.
1. FIRST_TIME_SETUP: Generates your Procfile for you, and sets the Heroku server to expect to run the :jar gradle task.
1. DOWNLOAD_ENVIRONMENT_VARIABLES: Copys "DISCORD_BOT_TOKEN" and "twitter4j.oauth.accessToken" from Heroku's server to this machine.
1. UPLOAD_ENVIRONMENT_VARIABLES: Copys "DISCORD_BOT_TOKEN" and "twitter4j.oauth.accessToken" from this machine to Heroku's server.