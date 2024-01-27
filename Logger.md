Welcome to the Logger page of YoyoLib! The Logger is an essential feature of this library, facilitating log management in your Node.js applications.

## Key Features

- **Logger Instance Creation:** `createLogger(logday = false, date = false, args = undefined): Logger`
- Creates a Logger instance with optional configurations.
- **Customizable Log Formatting:** Configure the colors for different parts of log messages.
- **Customizing Log Colors:** Customize the colors for different log types using the `setColor` method.

## Usage Examples

Here's how you can use the Logger in different scenarios:

### 1. Print a log on the console:

```JS
const { createLogger } = require('yoyolib');
const logger = createLogger();
logger.log("This is a log message.");
```

### 2. Additional Options:

```JS
const { createLogger } = require('yoyolib');
const logger = createLogger();
logger.log({ content: "Message with options", name: "TEST", console: false, log: false});
```

### 3. Using Styles in Messages:

```JS
const { createLogger } = require('yoyolib');
const logger = createLogger();
logger.log("{%FBold}Bold{%FRS}Normal{%FB}Blue{%BR}Text blue and background red");
```
If you're eager to explore the available text and font colors, along with various styles that you can use in your log messages, head over to our [Text and Font Colors Reference](Logger_Style) guide. It provides a comprehensive list and examples of the colors and styles you can leverage to enhance the appearance of your log output

## Customizing Log Formatting

The Logger allows you to customize the formatting of log messages by configuring the colors for different parts. For example:
```JS
const { createLogger } = require('yoyolib');

// Create a logger instance with customized colors
const logger = createLogger({
  log_color: "%FG", // Green color for log messages
  info_color: "%FB", // Blue color for info messages
  warn_color: "%FY", // Yellow color for warning messages
  error_color: "%FR", // Red color for error messages
  time_color: "%FC", // Cyan color for timestamp
  name_color: "%FM", // Magenta color for log name
});

// Or use setColor method
logger.setColor("log", "%FG");

// Print a log with custom colors
logger.log("Customized log message.");
```

## Logger Configuration

The Logger offers optional configurations during its creation. Here are some of the available options:

- **logday (boolean):** If true, creates a daily log file.
- **date (boolean):** If true, logs both date and hours; otherwise, logs only hours.
- **args (object):** Additional configuration options for the Logger.

## Logger API

- `createLogger(logday = false, date = false, args = undefined): Logger`:
    - Creates a Logger instance with optional configurations.
- `logger.setColor(type, color)`:
    - Sets the color for a specified log type.
- `logger.getColor(type)`:
    - Get the color for a specified log type.