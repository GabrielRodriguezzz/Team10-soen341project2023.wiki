## https://www.youtube.com/watch?v=T8mqZZ0r-RA
1. Install VSCode
2. Install Node.js https://nodejs.org/en/
3. Install MySQL Server and Workbench  https://dev.mysql.com/downloads/mysql/  https://www.youtube.com/watch?v=u96rVINbAUI


## Front-End:
**In VSCode**

* Ctrl-Shift-P / Git: Clone / Get the most recent code
* Ctrl-Shift-P / new Terminal 
* In terminal:
* cd main
* cd client
* npx create-react-app | (Creates the main project files)
* **npm start** | Get a local server running. Don't forget to refresh your page if things don't update.

 > If you get a React error, write:
npm install react-scripts --save
* npm i axios | API to our own server

All of the front end app lives in client/app.js. You can write HTML-like code for the front-end
You can change look of the elements in app.css


## Back-End:
**In VSCode**

This uses a NodeJs Express Server with MySQL

* Ctrl-Shift-P / Git: Clone / Get the most recent code
* Ctrl-Shift-P / new Terminal (get a second terminal running)
* In terminal:
* cd main
* cd server
* npm init |(Press enter a bunch. This creates the files for the database). Json files store data.
* npm install express body-parser mysql
* npm install nodemon
* node index.js | This runs the server on your localhost. Go to browser: http://localhost:3001/
* **npm run devStart**

**In MySQL Workbench**

Part-2 explains this part well:

https://www.youtube.com/watch?v=3YrOOia3-mo

* Create localhost server
* Click Schemas on left (about 2/3rd down)
* Right click / Create Schema
* Name it
* Double click below Column to add elements to the table
* name: id , int , enable AI (auto increment)
* name: job_title , varchar(200) , disable PK (Primary Key) , enable NN (not null/can't write nothing)
* name: job_description , text(1000) , enable NN

**In VSCode**

* In Server/index.js, there is commented code to test if mysql works. 
* Go to browser http://localhost:3001/ and refresh page.
* You go into mysql workbench, soen_341_database / tables / right click on jobs / Select Rows / Click on the lightning button

I was getting an error in VSCode terminal and had to go back into mysql Workbench and add the following below "SELECT * FROM soen_341_database.jobs;"

`ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';`

`flush privileges;`
