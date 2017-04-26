**Getting Started**

If you've set up RocketMap, then you've most likely set up a database.  SQLite is not supported by this application. You will need to use MySQL (MariaDB).  This document assumes you can do this already.  Also, if any network changes are needed (port forwards, firewalls, etc) it is assumed you know how to handle this.

Clone the project:  
`https://github.com/jagauthier/whserver.git`

Install the requirements:  
`pip -r requirements.txt`

The WH server can be run now, and the database will be created, if it does not exist.
It you've pointed this to an existing database, and **it's the same schema**, your database will not be affected.

Note: If you're running a RocketMap schema older than this one, and connect this to that DB, this  will attempt to update your database.  This is not idiot proof. Quite simply, manage your software and add-on software appropriately.  

As it is, running it now will not be useful.  In order to send to the webhook, you must generate authorization tokens.

Please continue reading [Token Management](https://github.com/jagauthier/whserver/wiki/Token-Management).
