#### [`IP.Chat_Pings.user.js`](../blob/master/IP.Chat/IP.Chat_Pings.user.js)
---

Adds IRC-style pings to IP.Chat, complete with audible bell.  

__\*\*<u>Notice</u>: Certain characters need to be escaped or they will break pings. See below.\*\*__ 
  
**_Full features:_**  
  
* Adds a notice to the page title when selected words are mentioned.  
* Plays an audible bell when selected words are mentioned.  
* Highlights the message with a style of your choosing when selected words are mentioned.  
* Pings when specific users join the chat (using User ID #).  
* Ping is set to your username by default.  
* Settings can be changed using the `Ping Settings` button to the bottom right of the IP.Chat window.  
  
**_Escapes:_**  
  
The following characters have functions and must be escaped to work normally: `. $ ^ { } [ ] ( ) | * + ? \ /`  
  
Escape special characters by prepending a backslash (`\`).  
  
Example: To escape Makaze? as a ping, use  `Makaze\?`  
  
Learn about Regular Expressions for more info.  
  
_**Options:**_   
   
>> **\*\*Use [`Makaze Scripts Options Menu`](./Miscellaneous:-Makaze-Scripts-Options-Menu) to edit options.\*\***   
  
>**Name:** `ipc_pings_script_delay`  
>**Type:** `Number`  
>**Description:** _Keeps the script from starting for Number milliseconds._  
>**Default:** `0`  
>  
>**Name:** `ipc_pings_in_title`  
>**Type:** `Boolean`  
>**Description:** _Change page title when pinged._  
>**Default:** `true`  
>  
>**Name:** `ipc_audible_ping`  
>**Type:** `Boolean`  
>**Description:** _Play a sound when pinged._  
>**Default:** `true`  
>  
>**Name:** `ipc_audible_ping_on_focus`  
>**Type:** `Boolean`  
>**Description:** _Play audible ping when the chat window has focus._  
>**Default:** `false`  
>  
>**Name:** `ipc_audible_ping_file`  
>**Type:** `String`  
>**Description:** _Sound file to play when audibly pinged._  
>**Default:** [`https://dl.dropboxusercontent.com/u/45569424/Saved_FE7.mp3`](https://dl.dropboxusercontent.com/u/45569424/Saved_FE7.mp3)
>  
>**Name:** `ipc_highlight_pings`  
>**Type:** `Boolean`  
>**Description:** _Highlight pinged words in the chat._  
>**Default:** `true`  
>  
>**Name:** `ipc_ping_style`  
>**Type:** `String`  
>**Description:** _CSS for highlighted messages._  
>**Default:**  
>```css  
>font-weight: bolder;  
>font-size: 120%;  
>color: #f24;  
>text-shadow: 0px 1px #222;  
>```  
>  
>**Name:** `ipc_pings`  
>**Type:** `Object`  
>**Description:** _List of pings. Can only be set from script menu._  
>**Default:** `empty`  
>  
>**Name:** `ipc_user_pings`  
>**Type:** `Object`  
>**Description:** _List of users to ping on join. Can only be set from script menu._  
>**Default:** `empty`  
    
**_Images:_**    
    
![Ping menu button](http://i.imgur.com/xj0ONeo.png)  