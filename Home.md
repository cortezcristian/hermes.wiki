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
* Panel: Switch Off: Employees needs to be respectful and use the tool in a responsible way, or they can be switch off by the adminitrator.
* Logout: Erase session data, and leave the program fresh for another emplloyee to login in the same terminal.


### Services


### Administrators
Administrators are commonly managers or IT employees that run multiple tasks in the platform.

* Login: They can login as administrators acessing to `/admin`
* Panel: They can administer Sectors, Offices, Users (personal), Administrators CRUD's
* Panel: Users: They can force users to reset their passwords. When selected, next time user tries to access the site, they'll be consulted to choose a new password.
* Panel: Users: Managers can consult personal chat history, selecting an employee and choosing conversations with whom they want to review.
* Panel: Users: Managers can access to a graph that show employee interactions on a network (new).
* Panel: Offices: They can create a map of the office and place the people in their real positions, they will be able also to add printers and another important assets of the facility (new) 
* Logout: Erase session data

Nice to have

HMAC auth