Application is live on the web hosted via [Fly.io](https://fly.io/). Visit the website at [Ecves](https://ecves.fly.dev/).

## Account creation and login

To create new account, visit [the register page](https://ecves.fly.dev/register) and fill in the form with correct information.

After creating your account you are ready to log in to the platform by visiting [the login page](https://ecves.fly.dev/login).

## Dashboard

After logging in to the platform visit your personal [dashboard page](https://ecves.fly.dev/dashboard).

Ecves user dashboard is where you can view your profile, create Ecv's and also to view, update and delete them.
You can navigate on the dashboard using the tabs.

### Ecvs tab
On Ecvs tab you can view and delete your ecv‘s.
Double click on the id # of the ecv to rename the ecv as you like. Press enter to apply changes or press cancel to return.
Ecv name will be shown when applying to job postings. If no name is given, ecvs are identified with their automatically generated id numbers.

### Applications tab
On the Applications tab you can view job postings that you have applied to.

Start by creating a new Ecv for yourself or maybe update your old ones!

## Postings
On [the postings page](https://ecves.fly.dev/postings) are all the currently open job openings. Feel free to filter the postings as you like.
Users are able to contact the poster directly or apply through the platform.

Authenticated users can view these postings in detail and use their Ecv's to apply.

Visitors are able to view the headings of the job openings, but they are unable to view them in detail or apply.

# Running locally

To run Ecves locally clone the [git repository](https://github.com/HRemonen/ecvs).

```bash
git@github.com:HRemonen/ecvs.git
```

## Setup

Setup your env file with the following information

**`ecvs/src/server/.env`**
```env
MONGODB_URI={YOUR MONGO DB ADDRESS}
TEST_MONGODB_URI={YOUR TEST MONGO DB ADDRESS}

SECRET={YOUR SECRET KEY}

PORT=3001
```

Setup your eslint, tsconfig etc. configuration files as you like.

Remember to setup their ignore files as well.

## Installing 

Install the backend 

**`ecvs/src/server/`**
```bash
npm install
```

Install the frontend 

**`ecvs/src/client/`**
```bash
npm install
```

## Running in dev mode

### Server

Start the server in dev mode

**`ecvs/src/server/`**
```bash
npm run dev
```

If the env file is correctly setup, you should see following input
```bash
Server running on port 3001
connected to MongoDB
```

Now you can access the API endpoints at http://localhost:3001/api/*

#### API endpoints

Currently Ecves has these API end points in use

* Ecves JSON data @ /api/ecvs
* Users JSON data @ /api/users
* Postings JSON data @ /api/postings

### Client

Start the frontend in dev mode

**`ecvs/src/client/`**
```bash
npm run dev
```

Now you can access the website at http://localhost:5173

## Serving files to the backend

### Building & copying frontend to the backend

To server frontend to the backend run the following command at the of the project.

**`ecvs/`**
```bash
npm run build:frontend
```

This script builds the frontend and copies the dist/ to the server folder at **`ecvs/src/server/dist`**

### Building the backend

To build the backend run the following command at the root of the project.

**`ecvs/`**
```bash
npm run build:server
```

This scriot builds the backend and creates a folder named build at **`ecvs/src/server/build`**

## Testing and quality

Ecves has been tested with unit and integration tests on the backend. Also lots of manual testing has been conducted by various users
on various devices and operating systems.

E2e testing has been also utilized to assert the functionality in production.

With testing the goal has been to assert the quality of the code and also to protect against regression while on development.

### Testing the backend

To run the backend tests run the following command at the server folder.

**`ecvs/server`**
```bash
npm run test
```

This will start the automated tests.

To create coverage report run the following command

**`ecvs/server`**
```bash
npm run coverage
```

### Testing the frontend (e2e testing)

To run the e2e and integration tests will be little tricky.

Open terminal at the root of the project and run the following commands to build and copy the latest version and to start the test build.

**`ecvs/`**
```bash
npm run build:frontend
npm run build:server
npm run test:server
```

Open another terminal at the same folder and run the following command to start automatic cypress tests.

**`ecvs/`**
```bash
npm run cypress:e2e
```

You could also open cypress and do the testing on your own in the browser.

**`ecvs/`**
```bash
npm run cypress:open
```
