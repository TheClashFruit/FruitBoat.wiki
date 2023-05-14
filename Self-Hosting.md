**Prerequisites**:
- Java 11 or later

You need to download the latest standalone jar from either releases or action artifacts, after that navigate to the folder where you want to the bot data then put the jar there and initialize the bot with `java -jar ./FruitBoat-0.1.0-alpha+discord-standalone.jar --init` once it create all the directories and files, edit `bot.properties` with the following content:
```properties
bot_token=token
public=false
home_server=0 # if public is set to false it will make it so it doesn't create global commands otherwise leave it as 0
```
once you saved it you can run `java -jar ./FruitBoat-0.1.0-alpha+discord-standalone.jar --invite` to generate an invite for the bot. Invite the bot then start it `java -jar ./FruitBoat-0.1.0-alpha+discord-standalone.jar`. And it should work now!