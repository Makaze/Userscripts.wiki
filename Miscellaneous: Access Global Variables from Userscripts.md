#### [`GlobalVariableConstructor.user.js`](../blob/master/Miscellaneous/GlobalVariableConstructor.user.js)
---

Constructor/library to read and set globals from the content/userscript scope. Works in Google Chrome.

## Usage

#### Initialization

```javascript
var Globals = new GlobalHandler();
```

#### Get current variable value

```javascript
Globals.get(variablename);
````

#### Set new variable or value

```javascript
Globals.set(variablename, value);
```