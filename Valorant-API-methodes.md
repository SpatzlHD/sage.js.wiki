# A list of all methodes that are provided by the ValorantAPI class
_`api` is the declaration of the constructor so modify it with your own declaration_

***

## .getContent()
**Get content optionally filtered by locale**
```js
const content = await api.getContent()
```
You can also use
```js
const {Locale} = require("sage.js")
api.locale = Locale.de_DE
const localeizedContent = await api.getContent()
```
to only get the content with localized names. If you want to get all content again youst do
```js
api.locale = false
``` 
