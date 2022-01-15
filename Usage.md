This page goes over how the GalaxiEngine can be used.<br><br>

### Galaxi via Maven
You may want to use Maven to handle the dependency for you. If so, here's the code you need to make it happen.
```xml
<repositories>
    <repository>
        <id>ME1312.net</id>
        <url>https://dev.ME1312.net/maven</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>net.ME1312.Galaxi</groupId>
        <artifactId>GalaxiAPI</artifactId>
        <version>00w00a</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```
`artifactId` can be replaced with the access level you choose.<br>
`version` can be replaced with the [build version](https://dev.me1312.net/jenkins/job/GalaxiEngine/) of your choice.
<br>
[![](https://img.shields.io/badge/dynamic/xml.svg?label=latest%20build&url=https%3A%2F%2Fdev.me1312.net%2Fmaven%2Fnet%2FME1312%2FGalaxi%2FGalaxiEngine%2Fmaven-metadata.xml&query=%2F%2Fversioning%2Frelease&colorB=blue)](https://dev.me1312.net/jenkins/job/GalaxiEngine/)<br>

# Using GalaxiEngine
So, now that you have your project ready, just how do you use the GalaxiEngine? For starters, you can choose one of two ways.

## Writing plugins
**Access Level:** `GalaxiAPI`<br>
**Documentation:** [https://dev.me1312.net/jenkins/job/GalaxiEngine/javadoc/GalaxiAPI/](https://dev.me1312.net/jenkins/job/GalaxiEngine/javadoc/GalaxiAPI/)<br><br>

One way to use the GalaxiEngine is to run it in Standalone mode and make plugins for it. Standalone mode means that you launched GalaxiEngine.jar on it's own.<br><br>

### Creating your plugin
Plugin structure is pretty simple, all you need is a main class annotated with `@Plugin`:
```java
import net.ME1312.Galaxi.Event.GalaxiStartEvent;
import net.ME1312.Galaxi.Event.GalaxiStopEvent;
import net.ME1312.Galaxi.Plugin.Plugin;
import net.ME1312.Galaxi.Library.Event.Subscribe;

@Plugin(name = "ExamplePlugin", version = "1.0.0a", authors = "ME1312")
public class ExamplePlugin {
    
    @Subscribe
    public void onEnable(GalaxiStartEvent event) {
        // Write enable code here
    }
    
    @Subscribe
    public void onDisable(GalaxiStopEvent event) {
        // Write disable code here
    }
}
```
So, what happens here is:<br>
1. You've given GalaxiEngine info about your plugin through `@Plugin`<br>
2. You're subscribing to `GalaxiStartEvent` and `GalaxiStopEvent` to enable and disable your plugin respectively.<br><br>

## Writing an App
**Access Level:** `GalaxiEngine`<br>
**Documentation:** [https://dev.me1312.net/jenkins/job/GalaxiEngine/javadoc/GalaxiEngine/](https://dev.me1312.net/jenkins/job/GalaxiEngine/javadoc/GalaxiEngine/)<br><br>

The other way to use the GalaxiEngine is for your app to initialize the engine directly. You can do this by including it in your classpath or by bundling it within your jar. This method also makes your code available by default for use by any plugins you choose to load.<br><br>

### Bundling GalaxiEngine
To successfully distribute a build of GalaxiEngine with your code, you must specify one of the following two additional artifacts as a dependency with the `runtime` maven scope: `GalaxiRT`, which offers the code used at runtime; or `GalaxiUI`, which contains that same code with GUI functionality. With this in mind, your maven dependancies could look like this:
```xml
<dependencies>
    <dependency>
        <groupId>net.ME1312.Galaxi</groupId>
        <artifactId>GalaxiEngine</artifactId>
        <version>00w00a</version>
        <scope>compile</scope>
    </dependency>
    <dependency>
        <groupId>net.ME1312.Galaxi</groupId>
        <artifactId>GalaxiUI</artifactId>
        <version>00w00a</version>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```
<br>

### Initializing GalaxiEngine
GalaxiEngine was designed to take care of all the platform-level tasks for you, so you can spend that time actually writing code for your application. The end result is that you can initialize the platform in just a few simple steps:
* Have a class that represents your app annotated by `@App` (or `@Plugin`)
* Set the [`GalaxiOption`](https://github.com/ME1312/GalaxiEngine/wiki/Options) defaults for values you'd like to change
* Call to `GalaxiEngine.init(myapp)` to initialize the engine
* Initialize your app
* Use the PluginManager to load plugins if needed
* Once your app is ready to handle plugin api calls and user input, call to `engine.start()`
<br><br>