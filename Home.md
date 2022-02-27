# Welcome to the tcf4j wiki!
The most easiest and lightweight library for your telegram bot!

# Getting started
First of all, we need to add `jitpack.io` repository for our project. Let's do it:

For gradle:
```
repositories {
	maven { url 'https://jitpack.io' }
}
```

For maven:
```
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>
```

**Now, after we set up our repository, we need to add dependency. Here is how we do it:**

For gralde:
```
dependencies {
	implementation 'com.github.Nacharuvsko:tcf4j:[VERSION]'
}
```

For maven:
```
<dependency>
	<groupId>com.github.Nacharuvsko</groupId>
	<artifactId>tcf4j</artifactId>
	<version>[VERSION]</version>
</dependency>
```

Replace every [VERSION] with the latest version of library. You can get it [here](https://github.com/Nacharuvsko/tcf4j/releases)

# Using library

Okay, so after quick setup, we can start using it. Basically, where is [full example](https://github.com/Nacharuvsko/tcf4j/tree/master/example) of usage, but we can try to do it step-by-step. Let's start.

On our main bot class we need to initialize `CommandManager` in order to register commands and use it.
```
public final class Bot extends TelegramLongPollingBot {

    private final CommandLoader commandLoader;

    public Bot() {
        commandLoader = new CommandLoader(this, "/");
        commandLoader.registerCommand(new ZaluparioCommand(this));
    }

    // ...
}
```

Line `commandLoader = new CommandLoader(this, "/");` is registering new CommandLoader instance, with command prefix `/`.
Line `commandLoader.registerCommand(new ZaluparioCommand(this));` is registering command into the CommandLoader

After this, we need to add one more important line into `onUpdateReceived(...)` method.

```
@Override public void onUpdateReceived(final @NotNull Update update) {
    commandLoader.onUpdate(update);
}
```

This will execute commands, when some update happens.

That's it! Easy usage of easy library. 