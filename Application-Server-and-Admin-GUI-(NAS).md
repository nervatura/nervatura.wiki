Receives and revises data sent by applications, passes them on to the client layer in charge. Data of usage rights/levels and proper database access settings are stored here. Further database independent, user or application level functions can also be implemented here.

The **NAS** doesn’t store data related to workflow management but information needed for accessing these data. The client databases, server databases can also be placed here but those can be located anywhere else in the world as well.

The **NAS** is based on the <a href="http://expressjs.com/" target="_blank">Express</a> web application framework technology and uses its security solutions. Through handling databases of <a href="https://nodejs.org/" target="_blank">Node.js</a> it supports numerous drivers such as SQLite, PostgreSQL, MySQL, MSSQL. Each of them can be chosen for data storage and the types can also be exchanged at any time. In Nervatura applications the data access is independent from the type of storage.

The Admin graphical user interface (NAS ADMIN) is part of **NAS** project. For instance it can be used for setting of certain user rights or database accesses. Remote access to this could be limited because of safety reasons.

#### For more information and examples:

<a href="https://rawgit.com/nervatura/nervatura/master/views/docs/nas.html" target="_blank"><b>Nervatura Admin Guide</b></a>
