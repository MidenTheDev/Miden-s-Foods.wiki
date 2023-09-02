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
</dependencies>
```

# Events
At the moment, the plugin's API consists of one thing and one thing only: a custom event.
This event is called when a player eats a custom food, and can be used to execute your own code when the player eats a custom food made in the plugin.