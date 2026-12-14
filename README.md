# nodejs-hw

## Setup

Install dependencies and create a local `.env` file from `.env.example`. Set
`MONGO_URL` to your MongoDB connection string and `PORT` to the port to use.

```sh
npm install
npm run dev
```

The server connects to MongoDB before it starts listening. For Render, use
`npm start` as the start command and configure `MONGO_URL` and `PORT` as
environment variables in the service settings.

## Notes API

- `GET /notes` — list all notes
- `GET /notes/:noteId` — get a note
- `POST /notes` — create a note
- `PATCH /notes/:noteId` — update a note
- `DELETE /notes/:noteId` — delete a note