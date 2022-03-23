## Json file

```json

//en_EN.json
{
    "message": {
        "test": "this is a test",
        "testVariables" : "Hello {user}"
    }
}

//fr_FR.json
{
    "message": {
        "test": "ceci est un test",
        "testVariables" : "Bonjour {user}"
    }
}

```
Create a folder named lang and put your fr_FR and en_EN files there

## js

```js
const multiLang = YoyoLib.createMultiLang();

multiLang.add("fr_FR", "fr_FR");
multiLang.add("en_EN", "en_EN");

multiLang.set("fr_FR");

console.log(multiLang.use("message.test"));
//print ceci est un test

multiLang.set("en_EN");
console.log(multiLang.use("message.test"));
//print this is a test

console.log(multiLang.use("message.testVariables", {user: "yoyoazs"}));
//print Hello yoyoazs
```