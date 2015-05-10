## Hermes

Hermes is an intranet chat, for your office. The aim of the project is to improve communication, with your collages at work, give you the ability to rapidly know each other searching into the employee wiki, specially helpful when you need to find persons at the right place and it's your first day at work.

### Users
They are commonly employees, they are capable to do the following:

* Login: we set the status to is online, meaning they are available to be contacted
* Login: access the site via their email and password
* Login: make the program remembers them in a particular machine (new)
* Panel: have different sections
* Panel: Search: They are able to search other employees, to consult their email, online status, start a chat session, or simply see their profile info (such as phone, photo, etc).
* Panel: Search: They'll be available to search by Sector (HR, Finance, etc.), or office (City, Location, Branch, etc).
* Panel: Config: They'll be able to change their own password.
* Panel: Memos: They'll be able to edit and send memos also read the memos' Inbox. This kind of communicatino will be public for all company if necessary. When editing a memo they can select multiple people.
* Panel: Memos: They can search memos in their inbox, mark them as read, list sent memos, delete them, etc.
* Panel: Switch Off: Employees needs to be respectful and use the tool in a responsible way, or they can be switch off by the administrator.
* Logout: Erase session data, and leave the program fresh for another emplloyee to login in the same terminal.


### Services
Services are basically abstract operations users can do while using the platform.

* Chat: send chat: they can send chat messages by passing the `msg` and the `userTo` parameters. We do check they are not sending messages to themselves before saving the interaction in the chat history.
* Chat: read msg: anytime a message shows visible in the selected chat session, we do send a request indicating the chat was readed, for doing so we receive the message id and mark it as readed in the chat history.
* Chat: ask chat history: users can consult the chat history with a particular person by sending the `userId` of the person and the `period` they want to consult it can be `all`, `yearly`, `monthly`, `weekly`, `daily` (we are giving them options to reload what they see). They can also send the `msgid` we look for its date and bring the new ones. If the conversation is new by default we try to bring last 24hs.
* Chat: mark multiple chats as read: they can mark multiple notifications as read. By submitting notifications separated by commas in a CSV way: `msgid1,msgid2,msgid3`
* Chat: get pending chats: gets a resume of pending to read chats.
* Personal: search: they can search personal by entering `keywords`, `office` and/or `sector` as filters.
* Memos: send memo: they can send long text memos as `memobody` and they also need to specify the `usersTo` by giving as their ids separated by commas in a CSV way: `usrid1,usrid2,usrid3`
* Memos: count unread memos: they get a resume info about pending to read memos.
* Memos: mark memo as read: when opening the memo we automatically fire a call to this service that will receive as parameter the `idMemo` and mark it as read in MemosHistory.
* Session: set last activity: will store the last activity of a particular user everytime it does a transaction.
* Session: save minimized windows: every time users open a window we do save the minimized tag in the db in order to restore them plater
* Session: remove minimized windows: every time a user close a chat we do remove the minimized tag in the db.
* Session: get minimized windows: everytime user logs in, we do restore their last opened chats before closing session.
* ChatRoom: there will be a chat room system. Conversations will be consider private when the chat consists in only 2 users, otherwise they'll be considered groupal. 

### Administrators
Administrators are commonly managers or IT employees that run multiple tasks in the platform.

* Login: They can login as administrators acessing to `/admin`
* Panel: They can administer Sectors, Offices, Users (personal), Administrators CRUD's
* Panel: Users: They can force users to reset their passwords. When selected, next time user tries to access the site, they'll be consulted to choose a new password.
* Panel: Users: Managers can consult personal chat history, selecting an employee and choosing conversations with whom they want to review.
* Panel: Users: Upload photos [file uploads](http://howtonode.org/really-simple-file-uploads) / [multer](https://github.com/expressjs/multer) / [express 4.0](http://stackoverflow.com/questions/23114374/file-uploading-with-express-4-0-req-files-undefined)
* Panel: Users: Managers can access to a graph that show employee interactions on a network (new).
* Panel: Offices: They can create a map of the office and place the people in their real positions, they will be able also to add printers and another important assets of the facility (new) 
* Logout: Erase session data

### User Experience (UX)

* Chat: it may have temporal separators
* Panel: it may have soft scroll bars

### Other possible funtionalities

* Users can read a message from "birthday's calendar". This issue heps Human's resources staff avoing to remember to send a bored email.
* Users can read other types messages like "*The Company* announce a big prize for the best employed", "*The Company* add New Employee to the staff. Wellcome New Employee!" or "Company's news at week 43".
* Users can answer questions related at Organisation climate, or some test to know the user's knowleadge level.
* Users can set the vacational period that their prefer.
* Change address, log working hours, study days, payroll, organize events (like after offices), birthday presents, warn when someone brings cake/crossants/food/etc.

### Nice to have

- HMAC or RC4 auth
- Chrome Plugin
- Android app
- Performance Tests


### ChatRoom Performance

* [Why shouldn't I embed large arrays in my documents?](http://askasya.com/post/largeembeddedarrays)
* [Don’t worry about embedding large arrays in your MongoDB documents](http://www.tokutek.com/2014/02/dont-worry-about-embedding-large-arrays-in-your-mongodb-documents/)
* [How many bytes in a JavaScript string?](http://stackoverflow.com/questions/2219526/how-many-bytes-in-a-javascript-string)

The limit of the BSON document is 16MB, according to that:

```javascript
// See How many bytes in a JavaScript string?
// http://stackoverflow.com/a/2858850/467034
var byteAmount = unescape(encodeURIComponent("54d90db7e8f3fedc3a79feb9")).length; 
// Sample ObjectId("54d90db7e8f3fedc3a79feb9") => 24bytes

// 16MB = 16777216 bytes
// 16777216 bytes / 24 bytes per message = 699050.6~ messages
// Means 1 chatroom (between 2 users) can have an avg of 1915 messages per day
```

### Schedulled Jobs
- Jobs to check users connection, and disconnect them
- Automatic backups yearly, etc
- [node-schedule](https://github.com/mattpat/node-schedule)
- [node-cron](https://github.com/ncb000gt/node-cron)

### Office Map
- [HTML 5 Game Engine](http://html5gameengine.com/)
- [AdminGrid](http://impactjs.com/files/teaser/pong-tutorial.jpg) Admin drag-n-drop grid
- [Crafty IsoMetrics](http://craftyjs.com/demos/isometric/)
- [Crafty Tutorials](http://craftyjs.com/demos/tutorial/)
- [Crafty Sprite Example](http://craftyjs.com/demos/tutorial/sprite.png)
- [GameDev Story Gameplay Video](https://www.youtube.com/watch?v=DsMMnnOp7RU)
- [Face Your Manga](http://www.faceyourmanga.com/editmangatar.php) User edit avatar

### FE Assets
- [Slide](http://ascott1.github.io/bigSlide.js/)
- [Sidebar Navigation](http://jquery-plugins.net/tag/sidebar-navigation)
- [Bootstrap template admin](http://marketblog.envato.com/es/recursos/25-plantillas-bootstrap-para-tu-panel-de-administrador-gratuitas-y-premium/)
- [Inch](http://inch-ci.org/help/config_file_json)