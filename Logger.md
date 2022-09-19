## Simple use

```js
const YoyoLib = require('yoyolib');
const logger = YoyoLib.createLogger();

//Print a log on a console
logger.log("test log");
//Print a info on a console
logger.info("test info");
//Print a warn on a console
logger.warn("test warn");
//Print a error on a console
logger.error("test error");
```
## Experienced use

```js
logger.log({content: "test log", date: false, console: false, log: false});
```
date: allows to display the date or not<br>
console: allows to display in the console or not<br>
log : allows to save in the log file or not<br>

These three parameters are set to "true" by default

```js
logger.log({content: "%FRtest log"});
```
Allows to log in the console in red<br>

You can change the color of the font or the background with the letter F for the font and B for the background then add behind the letter of the color (B, R, G, Y, M, C, W ) and use UR to reset (don't forget the % in front)

```js
logger.log({content: "test log", name: "TEST"});
/*out
[19:08:20] [TEST/LOG] test log
*/
```

## Other use

### print a table

This is not save on the log file
```js
array = [1, 2, 3, 4 ,5];
logger.table(array);
/* out
┌─────────┬────────┐
│ (index) │ Values │
├─────────┼────────┤
│    0    │   1    │
│    1    │   2    │
│    2    │   3    │
│    3    │   4    │
└─────────┴────────┘*/

array = [[1, 2], [2, 2], [3, 2], [4, 2]];
logger.table(array);
/*out
┌─────────┬───┬───┐
│ (index) │ 0 │ 1 │
├─────────┼───┼───┤
│    0    │ 1 │ 2 │
│    1    │ 2 │ 2 │
│    2    │ 3 │ 2 │
│    3    │ 4 │ 2 │
└─────────┴───┴───┘*/
```

### print a file

This is not save on the log file
```js
logger.dir(file);
```

### timer

```js
logger.timerStart("test");
logger.timerEnd("test);
//out test:0.267ms
```