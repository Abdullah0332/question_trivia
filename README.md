# Question Trivia

A trivia game with a React client and an Express API. Players sign in with a name and email address, answer questions from the Open Trivia Database and collect points stored in MongoDB.

## Features

- Sign-in form with validation; a new email address creates a user
- One random question at a time from the Open Trivia Database API
- One point for each correct answer, saved to the user record
- Skip to the next question

## Built with

- Client: React (Create React App), React Router, Tailwind CSS, Headless UI, Formik, Yup, Axios
- Server: Node.js, Express, Mongoose, mongo-sanitize, cors, body-parser, dotenv
- Database: MongoDB

## Project structure

```
client/src/
  api/           API requests
  components/    SignIn and Card (question) pages
  routes.js      client routes
server/
  controllers/   sign-in, user and points handlers
  models/        User schema
  middlewares/   request sanitizing
  routes/        routes under /api/auth
```

## Getting started

Copy `.env.example` to `.env` in both `server` and `client`, and fill in the values.

```bash
cd server
npm install
npm start
```

In a second terminal:

```bash
cd client
npm install
npm start
```

`npm run dev` in `server` needs nodemon, which is not in its dependencies.

## Environment variables

| Folder | Name | Purpose |
| --- | --- | --- |
| server | `PORT` | API port, 5000 if not set |
| server | `MONGO_URI` | MongoDB connection string |
| server | `JWT_SECRET`, `JWT_EXPIRE_TIME` | Read by the config file but not used |
| client | `REACT_APP_API_BASE_URL` | Base address of the API, including `/api` |

## Status and limitations

- Learning project from 2023. It uses older library versions and is not actively developed.
- Sign-in has no password, and the user ID is passed in the page address, so accounts are not protected.
- The client sends the new score to the API, which does not check it.
- Answers are not shuffled: the correct one is always last.
