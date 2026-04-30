# Backend (Node.js + MySQL)

## Setup
1. Create MySQL database and tables:
   - Run `backend/sql/schema.sql` in your MySQL client.
2. Configure env:
   -  `backend/.env` and update credentials.
3. Install deps:
   - `npm install`

## Run
- Dev: `npm run dev`
- Prod: `npm start`

Server listens on `http://localhost:8000` by default.

## Gmail SMTP alerts
Blood request details are emailed to matching available donors who have an email address.

Set these in `backend/.env`:

```env
MAIL_ENABLED=true
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=yourgmail@gmail.com
SMTP_PASS=your-gmail-app-password
MAIL_FROM=yourgmail@gmail.com
```

For Gmail, enable 2-step verification on the Google account, create an App Password, and use that app password as `SMTP_PASS`.

## API
- `POST /api/donors/register/`
- `GET /api/donors/:id/`
- `GET /api/donors/:id/donations/`
- `PATCH /api/donors/:id/toggle/`
- `POST /api/requests/`
- `GET /api/requests/:id/matches/`

## WebSocket
- `ws://localhost:8000/ws/donor/:donorId/`
  - Receives `blood_request_alert` and `request_update` events.
