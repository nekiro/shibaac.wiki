## Database
In order to use the website with full features, you need to set up database server.

To do so, you have two options:
1. https://www.apachefriends.org/index.html
2. https://www.wampserver.com/en/download-wampserver-64bits/

Steps to configure this project with one of the apps from above
- Install app of your choice and create new database, import schema.sql from [tfs schema]( https://github.com/otland/forgottenserver/blob/master/schema.sql)
- Additionally import schema.sql located in root of this project.
- Set up .env file to use your database credentials and you are good to go.


## Development

First clone repository:
```bash
git clone https://github.com/nekiro/shibaac.git
```

Download Node.js https://nodejs.org/en/download/

Install dependencies:
```bash
cd shibaac
npm i
```
Adjust .env located at root of the project and then run local development server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Production
Too early for that :)