# UltraChat API
## Using Maven
```xml
<repositories>
	<repository>
		<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>
<dependency>
        <groupId>com.github.ryandw11</groupId>
	<artifactId>UltraChat</artifactId>
	<version>ee4968b309</version>
        <scope>provided</scope>
</dependency>
```
## Gradle
```gradle
repositories {
	maven { url 'https://jitpack.io' }
}
dependencies {
	implementation 'com.github.ryandw11:UltraChat:ee4968b309'
}
```
## Starting off
To start you need to put this:  
```Java
UltraChatAPI chat = new UltraChatAPI(UltraChatAPI.plugin);
```  
This will allow you to access the API features.
## Events
### Json Event
There is also a json chat event since the main chat event gets cancelled. If developing a plugin and you want to modify the chat with json this is the event for you.
```Java
@EventHandler
public void onChat(JsonChatEvent e){
	e.setCancelled(true); //does not show the message.
	UltraChatAPI u = new UltraChatAPI(UltraChat.plugin);
	u.setPlayerColor(e.getPlayer(), "&5"); //this sets the player message color. (Note: will not be called due to the event being cancelled).
}
```  
You would call this event like any other one in the onEnable method.  
[Here is the javadoc for assistance.](https://ryandw11.github.io/Ultra-Chat/)

### Global Chat Event
```Java
@EventHandler
public void onChat(GlobalChatEvent e){
	e.setCancelled(true); //does not show the message.
	UltraChatAPI u = new UltraChatAPI(UltraChat.plugin);
	u.setPlayerColor(e.getPlayer(), "&5"); //this sets the player message color. (Note: will not be called due to the event being cancelled).
}
```  
Global chat event is triggered when ranged chat is enabled and the /global command is done.  
Note: this does not have a recipients value.
### World Chat Event
```Java
@EventHandler
public void onChat(WorldChatEvent e){
	e.setCancelled(true); //does not show the message.
	UltraChatAPI u = new UltraChatAPI(UltraChat.plugin);
	u.setPlayerColor(e.getPlayer(), "&5"); //this sets the player message color. (Note: will not be called due to the event being cancelled).
}
```  
The world chat event is triggered when ranged chat is enabled and the /world command is done.

## Player Formatting
This is a handy class to have when trying to get information about the player. 
Example:  
```Java
PlayerFormatting pf = new PlayerFormatting(player);
pf.getPrefix();
pf.getSuffix();
pf.getOpFormat(); //Already translates placeholder api stuff
pf.getColor();
```  