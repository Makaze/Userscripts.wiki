#### [`Facebook_Content_Warning_Generator.user.js`](../blob/master/Miscellaneous/Facebook_Content_Warning_Generator.user.js)
---

Adds a content warning generator dropdown for posts.

###### Table of Contents
 * [Use](#use)
 * [Adding warnings](#adding-warnings)

## Use

1. Click the downwards arrow on the right of your Facebook Post options to open the menu.
2. Choose the desired prefix from the dropdown menu. The default is `TW:`.
3. Check the warning boxes that apply. (Some prefixes do not have warning boxes.)
4. Enter extra/custom text, if any.
5. Check or uncheck `Force "Show More"` as desired.
6. Click `Prepend`.

**_Images:_**  

**Posting Interface**  
![Posting Interface](http://i.imgur.com/QVvLZwW.png)

## Adding warnings

You can add or edit the default warnings by modifying the comma separated list appearing on line 18 of the script. It looks like this:  

```javascript
warnings = [
	'abuse',
	'alcohol',
	'blood',
	'drugs',
	'gore',
	'homophobia',
	'imprisonment',
	'incest',
	'misogyny',
	'pedophilia',
	'racism',
	'rape',
	'sexual assault',
	'slurs',
	'transmisogyny',
	'transphobia',
	'violence',
	'weapons'
],
```

Items in this list will show up as checkboxes in the Generator menu.