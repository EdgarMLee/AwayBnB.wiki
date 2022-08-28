# Welcome to AwayBnB, my project clone of AirBnB!
AwayBnB allows people to create homes to rent around the world. 

## This project was developed utilizing:

* ####  Backend: Express/Sequelize

* #### Frontend: React/Redux/JS

* ####  Hosted on Heroku

***

## Wiki Links:

* [Database Schema](https://github.com/EdgarMLee/AwayBnB/wiki/Database-Schema)
* [Features](https://github.com/EdgarMLee/AwayBnB/wiki/Features)
* [API Routes](https://github.com/EdgarMLee/AwayBnB/wiki/API-Routes)
* [Redux State Shape](https://github.com/EdgarMLee/AwayBnB/wiki/Redux-State-Shape)

***

## How to run AwayBnB Locally:
* Clone the repository in your terminal: ```git clone https://github.com/EdgarMLee/AwayBnB.git```
* Run ```npm install``` then open two terminal paths for both backend and frontend.
* Run ```npm start``` for backend first then frontend folder.
* Create a ```.env``` file under the root of the backend folder with the following contents:
```
PORT=8000
DB_FILE=db/dev.db
JWT_SECRET=74yUZH5u7wkF0g==
JWT_EXPIRES_IN=604800
```
* In your terminal under the backend folder, migrate and seed the files as follows:
```
npx dotenv sequelize db:migrate
npx dotenv sequelzie db:seed:all
```
### Your local host should be running with full functionality now!

***