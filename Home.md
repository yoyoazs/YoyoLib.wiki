# Home

Welcome to the documentation for YoyoLib, a lightweight library designed for logging and multilingual support in your Node.js applications.

## Installation

To start using YoyoLib in your project, follow these installation steps:

```bash
npm install yoyolib
```

## Key Features

YoyoLib offers several useful features to simplify the development of your application:

- **Logging:** Manage your application logs with the `Logger`. Customize the log format and save them to files if needed.

- **Multi-language Support:** Use the `LangManager` to support multiple languages in your application. Easily manage language files and access messages in the active language.

## Usage Examples

### Logger

```javascript
// Import YoyoLib
const { createLogger } = require('yoyolib');

// Create a logger instance
const logger = createLogger();

// Print a log on the console
logger.log("test log");

// Print an info on the console
logger.info("test info");

// Print a warn on the console
logger.warn("test warn");

// Print an error on the console
logger.error("test error");

// Print a log with additional options
logger.log({ content: "test log", name: "TEST" });

// Print a log with options to control console and log writing
logger.log({ content: "test log", console: false, log: false });
