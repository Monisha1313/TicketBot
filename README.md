# 🏛️ TicketBot (MuseBot)

A conversational AI ticketing assistant for a museum. Visitors can plan a visit, ask questions and book tickets by chatting, then receive a booking reference, a QR code and a suggested itinerary.

Built for Smart India Hackathon. The museum, prices and payments are demo data.

## Features

- **Chat-based booking** for individuals and school or organisation groups
- **Visit planning** with exhibit recommendations based on interests
- **Itinerary generation** using an LLM (Llama 3.3 70B via the Groq API)
- **Slot capacity check**: 100 visitors per time slot per day
- **QR code** generated for each booking reference
- **Sign-in** with Google or email and password (Firebase Authentication)
- **My Bookings** page with cancellation
- **Voice input** in browsers that support speech recognition (English, India)
- **Hindi and Kannada** replies when the visitor types in those languages
- **Analytics API** for total bookings, revenue, group bookings and top dates

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 18, Vite, React Router, Axios |
| Backend | Flask, Flask-SQLAlchemy |
| AI | Groq API (`llama-3.3-70b-versatile`) |
| Auth and cloud data | Firebase Authentication, Firestore |
| Database | SQLite |

## How it works

1. The React app sends the chat history to `POST /api/chat/message`.
2. Flask adds a system prompt and calls the Groq API.
3. When all booking details are collected, the model returns them as structured JSON.
4. The backend checks slot capacity, saves the booking in SQLite, creates a QR code and generates an itinerary.
5. The frontend saves a copy of the booking to Firestore.

## Getting started

### Prerequisites

- Python 3.11 or 3.12
- Node.js 18 or later
- A [Groq API key](https://console.groq.com/)
- A Firebase project with Authentication and Firestore enabled

### Backend

```bash
git clone https://github.com/Monisha1313/TicketBot.git
cd TicketBot/backend
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install groq
```

Create `backend/.env`:

```
GROQ_API_KEY=your_groq_api_key
SECRET_KEY=any_long_random_string
```

Start the server (runs on http://localhost:5000):

```bash
python app.py
```

### Frontend

Add your Firebase configuration in `frontend/src/firebase.js`, then:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/chat/message` | Chat with the assistant and create bookings |
| GET | `/api/bookings/` | List the 50 most recent bookings |
| GET | `/api/bookings/<ref>` | Get one booking |
| GET | `/api/bookings/my/<email>` | Get bookings for an email address |
| GET | `/api/bookings/availability/<date>` | Slot availability (`YYYY-MM-DD`) |
| PATCH | `/api/bookings/<ref>/cancel` | Cancel a booking |
| DELETE | `/api/bookings/clear` | Delete all bookings (development only) |
| GET | `/api/exhibits/` | List exhibits |
| GET | `/api/analytics/summary` | Booking summary |

## Project structure

```
backend/
  app.py          Flask app
  routes/         chat, bookings, exhibits, analytics
  services/       Groq chat, booking and itinerary logic
  models/         Booking model
  data/           Exhibit data
frontend/
  src/            pages, components, hooks, context, utils
```

## Limitations

- Payments are mocked; every booking is marked as confirmed.
- The backend charges ₹150 per ticket (20% off for group bookings). Child and student prices mentioned by the bot are not applied yet.
- API endpoints have no authentication, so this is not ready for production.

## Future improvements

- Protect the API with Firebase ID token verification
- Real payment gateway
- Category-based pricing
- Admin dashboard for analytics
