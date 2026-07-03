# OpenAI Chat API

A simple REST API built with Express.js and OpenAI.

## Features

- Express.js REST API
- OpenAI Integration
- POST /chat endpoint
- Environment variables (.env)
- Error handling
- JSON request/response

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/openai-chat-api.git
```

Install dependencies:

```bash
npm install
```

Create a .env file:

```env
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
PORT=3000
```

Run the server:

```bash
node server.js
```

---

## API Endpoint

### POST /chat

Example Request

```json
{
  "message": "Hello"
}
```

Example Response

```json
{
  "answer": "Hello! How can I help you today?"
}
```

---

## Technologies

- Node.js
- Express.js
- OpenAI API
- dotenv
- CORS

---

## License

MIT