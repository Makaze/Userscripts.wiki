#### [`IP.Board_Auto-Save_Posts.user.js`](../blob/master/IP.Board/IP.Board_Auto-Save_Posts.user.js)
---

Auto-saves your posts on the client side every fifteen seconds, ensuring that most of your posts will be saved in the event of a browser or system crash. Works independently from network activity, so it still works in Offline Mode.

Saved posts can be managed and deleted using the Menu link below every auto-saving post field. The management menu has two folders which are stored in separate files by your browser.

The first folder is the Default folder where all messages are saved by default. Think of it as a buffer for new content through which all of your posts flow.

The second folder is the Saved folder which can only gain messages when they are intentionally moved there from the Default folder. Once they have been moved to the Saved folder, they cannot be moved back. They can only be deleted.

This feature allows you to move important posts into the Saved folder and summarily mark all for deletion in the Default folder. This feature was added to avoid having to manually check each message to see if it is important before deleting it.

Messages in the Saved folder can be named and renamed at will.