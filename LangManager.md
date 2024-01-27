The `LangManager` class in YoyoLib allows you to easily implement multi-language support in your Node.js applications. With `LangManager`, you can manage different languages and retrieve language-specific messages.

## Usage Example

### JSON Language Files

Create language files for each supported language. For example:

#### `en_US.json`

```json
{
  "greeting": "Hello, {name}!",
  "farewell": "Goodbye, {name}!"
}
```
#### `fr_FR.json`
```
{
  "greeting": "Bonjour, {name}!",
  "farewell": "Au revoir, {name}!"
}
```

### JavaScript Usage

```JS
// Import the yoyolib
const { createLangManager } = require('yoyolib');

// Create a multi-language support handler
const langManager = createLangManager();
let message;

// Add languages
langManager.add('en', 'en_US');
langManager.add('fr', 'fr_FR');

// Set the active language
langManager.set('en');

// Use a multi-language system
message = langManager.use('greeting', { name: 'Alice' });
console.log(message); // Output: Hello, Alice!

// Set the active language
langManager.set('fr');

// Use a multi-language system
message = langManager.use('farewell', { name: 'Bob' });
console.log(message); // Output: Au revoir, Bob!
```