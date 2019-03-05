Welcome to the abbreviation wiki! Here you can see some example combinations with explanations.

# How to Use

You can find a detailed description on how to use abbreviation in the [README](https://github.com/Chromecube/abbreviation/blob/master/README.md#how-to-use) file.

# Overview

Each combination consists of two parts: `:init` and `:run`. As the names may suggest, `:init` is called when the combination is loaded while code in `:run` is executed as the combination is started. You simply can leave out a part, then it will be empty. You can comment out lines using `//` at the _beginning_.

# Utils/Methods you can use in `:init`

The `:init` part is basically just to set up the combination. So the action you probably might want to take is `combination.setName("combination name here");`. There is not really another senseful purpose, but let your creativity run wild! `combination` is an instance of the class [Combination](https://github.com/Chromecube/abbreviation/blob/master/src/main/java/me/niklas/abbreviation/util/Combination.java), so you can use all methods from it.

**What you definitly should not do: `combination.executeInitScript();`. This causes an infinite loop!**

# Classes/Methods you can use in `:run`

You have got many possible utilities to make your combination perform a certain task for you! Here is a short list:

- Utils:
  - `void open(String uri)`: Opens an URI (e.g. a link to a website, or to an image)
  - `void copyToClipboard(String text)`: Copies some text to the clipboard.
  - `void execute(String command)`: Executes a command in the cmd/shell.
  - `Object executeJava(String code)`: Executes a piece of Java code. As you are already writing Java, you should not need it. Returns the returned object, or null if nothing was returned.
  - `void start(String programName)`: Starts an application. If not in the PATH variable, the absolute path is required here.
  - `String getInput(String question)`: Asks the user a question and returns the users answer.
  - `void exit()`: Closes the application.
  - `boolean isProcessRunning(String processName)`: Windows only. Checks whether a process with the specific name is running.
  - `void showMessage(String message)`: Displays a message in the center of the screen. Size and display time are based on the length of the String.
  - `void fire(EventType type, Object param)`: Fires an event of a specific type. The parameter can be anything, have a look at [Firing Events](#firing-events) for further details.
- Logger
  - info, warn, error, debug (String message): Prints out a message at the specified log level. Example: `Logger.warn("This is just an example!");`
- VersionInfo
  - `String getVersion()`: Returns the version number.
  - `String getBuildDate()`: Returns the build date. Format: `yyyy/MM/dd`
  - `String getBuildTime()`: Returns the built time. Format: `HH:mm:ss`
  - `boolean isDebug()`: Returns whether the application is in debug mode.
- Combinations
  - `void reload()`: Reloads the application.
- EventManager
  - `void fire(EventType type, Object param)`: Fires an event of a specific type. The parameter can be anything, have a look at [Firing Events](#firing-events) for further details.


# Firing Events

There are different [event types](https://github.com/Chromecube/abbreviation/blob/master/src/main/java/me/niklas/abbreviation/enums/EventType.java) which can be fired:
- `EDIT_COMBINATION` (param: Array of type GamepadInput)
  - Shows the editor so you can edit a combination.
  - Not really useful for combinations.
- `RUN_COMBINATION` (param: Array of type GamepadInput)
  - Runs a combination.
  - Not really useful for combinations.
- `RELOAD` (param: Directory path as String or null)
  - Reloads the application.
- `TYPED` (param: The typed GamepadInput)
  - Register the new gamepad input.
  - GamepadInput.START causes the event RUN_COMBINATION.
  - GamepadInput.SELECT causes the event EDIT_COMBINATION.
  - Not really useful for combinations.
- `SHOW_PREVIEW` (param: Array of type GamepadInput)
  - Shows a preview in the lower right corner.
  - The parameter is used in order to show the current combination and possible further options.
- `SHOW_MESSAGE` (param: The message as a String)
  - Displays a mesage in the center of the screen.
  - Better use `Utils.showMessage(String message)`.

# Examples

For examples, have a look at the sidebar! You can find various examples over there. Some of these may only work on windows as they are platform specific (e.g. using windows system files).