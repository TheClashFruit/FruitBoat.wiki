### Prerequisites
- Java 11 or later
- The standalone jar

### Installing & Running
1. Place the jar in your desired folder (MUST BE EMPTY!).
2. Run the jar file `java -jar ./FruitBoat-0.1.0-alpha+discord-standalone.jar`, it should create all files and folders.
3. It will exit once the files are created so you will need to run it again: `java -jar ./FruitBoat-0.1.0-alpha+discord-standalone.jar`.
4. It should be running and working.

<!--
## Future plan
**Prerequisites**:
- Java 11 or later

You need to download the latest standalone jar from either releases or action artifacts, after that navigate to the folder where you want to the bot data then put the jar there and initialize the bot with `java -jar ./FruitBoat-standalone.jar --init` once it create all the directories and files, edit `bot.properties` with the following content:
```properties
bot_token=token
public=false
home_server=0 # if public is set to false it will make it so it doesn't create global commands otherwise leave it as 0
```
once you saved it you can run `java -jar ./FruitBoat-standalone.jar --invite` to generate an invite for the bot. Invite the bot then start it `java -jar ./FruitBoat-standalone.jar`. And it should work now!
-->