# SMS-SURVEY-BackEnd: REST API for SMS-based surveys

**An Express + MySQL API for running surveys over SMS: create a survey from a question group, add participants by phone number, queue a message per participant, then read back responses.**

It is the backend for the [SMS-SURVEY-PORTAL](https://github.com/bereket-09/SMS-SURVEY-PORTAL) dashboard. Sending and receiving the SMS itself is left to a separate gateway process: this API writes `ScheduledMessage` rows and reads `Response` rows (the `smsController.js` receiver is a stub).

## What it does

- **Auth**: register and log in users (bcrypt-hashed passwords, JWT bearer tokens, `admin` and `user` roles).
- **Surveys**: create a survey with title, dates, sender ID, welcome and ending messages and a question group; list all surveys or the ones you created; get survey details.
- **Participants**: add participants in bulk; Ethiopian mobile numbers (`07…`, `7…`, `2517…`, `+2517…`) are validated and normalised to `2517XXXXXXXX`, duplicates and invalid numbers are reported back. Each participant gets a pending `ScheduledMessage`.
- **Responses**: responses per survey and per participant MSISDN, and participant progress.
- **Questions**: get a questionnaire with its questions and update a question.
- Input validation with `express-validator` and a consistent error body (`status`, `code`, `message`, `timestamp`).

## Endpoints

All routes except register and login need `Authorization: Bearer <token>`.

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/auth/register` | `firstName`, `lastName`, `email`, `phoneNumber`, `username`, `password`, `role` |
| `POST` | `/api/auth/login` | `email`, `password`; returns `token`, `userId`, `role` |
| `POST` | `/api/surveys/add-survey` | Create a survey (`title`, `description`, `startDate`, `endDate`, `senderId`, `QuestionGroupID`, `participants`, `welcomeMessage`, `endingMessage`) |
| `GET` | `/api/surveys/list-all` | All surveys |
| `GET` | `/api/surveys/list-created-by` | Surveys created by the logged-in user |
| `GET` | `/api/surveys/:id/details` | One survey |
| `GET` | `/api/surveys/responses/:survey_id` | Responses for a survey |
| `GET` | `/api/surveys/participants/:id` | Participants of a survey and their scheduled messages |
| `POST` | `/api/surveys/participants/add-new` | Add participants: `{ surveyId, participants: [{ msisdn }] }` |
| `DELETE` | `/api/surveys/participants/:surveyId` | Remove participants from a survey: `{ participantIds: [...] }` |
| `GET` | `/api/surveys/participant-responses/:msisdn` | All responses from one phone number |
| `GET` | `/api/surveys/questionnaires/:id/detail` | A question group with its questions |
| `PUT` | `/api/surveys/questionnaires/:id/update` | Update a question (`questionText`, `type`) |

## Tech stack

Node.js, Express 4, MySQL (`mysql2` connection pool, raw SQL), `jsonwebtoken`, `bcrypt`, `express-validator`.

## Run it locally

You need Node.js 18+ and MySQL with a `sms_testing` database that has the `User`, `Survey`, `QuestionGroup`, `Question`, `QuestionGroupMapping`, `Participant`, `ScheduledMessage` and `Response` tables (the schema is not included in this repo).

```bash
npm install
node index.js              # http://localhost:3000
PORT=4000 node index.js    # another port
```

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | HTTP port |

`dotenv` is installed but not loaded, so set `PORT` in your shell (see `.env.example`).

The MySQL connection (`db.js`) and the JWT signing key (`middlewares/middlewares.js` and `controllers/authController.js`) are set in code with development values. Change them before using this anywhere real.

## Project layout

```
index.js                         starts the server
app.js                           Express app and route mounting
db.js                            MySQL connection pool
controllers/authController.js    register and login
controllers/surveyController.js  surveys, participants, responses, questions
controllers/smsController.js     SMS receive stub
middlewares/                     JWT authentication and validation error handling
```
