# Adding the dependency.
The first thing you must do before using the plugin's API is add it to your dependencies. You can do this by simply adding the plugin to your plugin's build path.

If you're using Maven, as most do, you can add the plugin in your pom.xml by adding these fields:
```
<repositories>
        <repository>
            <id>jitpack-repo</id>
            <url>https://jitpack.io</url>
        </repository>
</repositories>
<dependencies>
	<dependency>
	    <groupId>com.github.MidenTheDev</groupId>
	    <artifactId>Miden-s-Foods</artifactId>
	    <version>1.0</version>
            <scope>provided</scope>
	</dependency>
</dependencies>
```

If you're using Gradle, add the following:
```
repositories {
	...
	maven { url 'https://jitpack.io' }
	}
dependencies {
	        implementation 'com.github.MidenTheDev:Miden-s-Foods:1.0'
	}
```

This should allow you to access the plugin's API.

# Events
At the moment, the plugin's API consists of one thing and one thing only: a custom event.
This event is called when a player eats a custom food, and can be used to execute your own code when the player eats a custom food made in the plugin.

The event is called CustomFoodEatenEvent, and you can retrieve the food's ID, Name, Config Name, the amount of hunger and saturation filled, and more, as well as run your own code when the event is called.