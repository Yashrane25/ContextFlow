# ContextFlow - AI Conversation Platform

<div align="center">

[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter-6E56CF?style=flat-square)](https://openrouter.ai/)

**A full stack platform for secure, persistent conversations with large language models.**

Authenticated users · Saved conversation threads · Markdown and code rendering · LLM access via OpenRouter

**Live Demo:** [ContextFlow](https://promptgpt-frontend.onrender.com/#/chat)

</div>

---

## Overview

ContextFlow is a full stack web application that lets users hold conversations with large language models through a clean and responsive interface. Users create an account, start conversations and come back to them later: every conversation is stored as a thread in MongoDB and tied to the user who created it.

The backend is a REST API built with Node.js and Express. It handles authentication with JSON Web Tokens, stores users and conversations in MongoDB and forwards prompts to the OpenRouter API which provides access to Meta's Llama 3.1 8B Instruct model. The React frontend renders AI responses as Markdown including tables and syntax highlighted code blocks.

---

## Features

### Authentication and Security
- User registration and login with email and password
- Passwords hashed with bcrypt before they are stored 
- Stateless JWT authentication with a 7 day token expiry
- Auth middleware that protects all thread endpoints
- Every thread query is scoped to the logged in user, so users can only read or delete their own conversations

### Conversations
- Start a new conversation at any time
- Every conversation is saved as a thread with its full message history
- Thread titles are generated from the opening message
- Reopen any past thread from the sidebar or delete it
- Threads are sorted by most recent activity

### Interface
- Markdown rendering of AI responses (`react-markdown` with `remark-gfm`) including lists, tables and task lists
- Syntax highlighted code blocks (`rehype-highlight` with `highlight.js`)
- Typing animation for the latest response
- Loading indicator while the model is generating a reply
- Clear visual separation between user messages and AI responses
- Sidebar with conversation history, new chat button and delete controls
- Login and registration pages, with the logged in username shown in the navbar

---

## Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React 19 | UI library |
| Vite 7 | Dev server and build tool |
| React Router | Client side routing |
| React Context API | Auth state and chat state |
| react markdown + remark gfm | Rendering AI responses as GitHub flavored Markdown |
| rehype-highlight + highlight.js | Syntax highlighting for code blocks |
| react spinners | Loading indicator |
| uuid | Generating thread IDs on the client |
| CSS3 | Styling |

### Backend
| Technology | Purpose |
|---|---|
| Node.js + Express 5 | REST API server |
| MongoDB + Mongoose | Database and data modelling |
| jsonwebtoken | JWT creation and verification |
| bcrypt / bcryptjs | Password hashing |
| cors | Cross origin requests from the frontend |
| dotenv | Environment variable management |

### AI / LLM
| Service | Purpose |
|---|---|
| OpenRouter API | Gateway to Meta Llama 3.1 8B Instruct (`meta-llama/llama-3.1-8b-instruct`) |

### Deployment
| Service | Purpose |
|---|---|
| Render | Hosts the frontend and the backend |
| MongoDB (hosted) | Database |

---

## Architecture

```text
                        +---------------------------+
                        |        React UI           |
                        |---------------------------|
                        | - Login / Register        |
                        | - Chat interface          |
                        | - Thread sidebar          |
                        | - Markdown + code render  |
                        +------------+--------------+
                                     |
                                     | HTTPS / REST (JWT in Authorization header)
                                     v
                    +--------------------------------------+
                    |        Express.js Backend            |
                    |--------------------------------------|
                    | - Auth routes (register / login)     |
                    | - JWT auth middleware                |
                    | - Thread routes (list / get / delete)|
                    | - Chat route                         |
                    | - OpenRouter integration             |
                    +-----------+--------------+-----------+
                                |              |
                     Users and threads     Prompt in,
                                |          reply out
                                v              v
                  +------------------+   +----------------------+
                  |     MongoDB      |   |    OpenRouter API    |
                  |------------------|   |----------------------|
                  | - users          |   | - Llama 3.1 8B       |
                  | - threads        |   |   Instruct           |
                  +------------------+   +----------------------+
```

### Request flow for a chat message
1. The user sends a prompt from the React UI. The frontend attaches the JWT from `localStorage` to the request.
2. The backend verifies the token and finds or creates the thread for that `threadId` and user.
3. The prompt is stored in the thread and sent to the model through OpenRouter.
4. The model's reply is stored in the same thread and returned to the frontend.
5. The frontend renders the reply as Markdown with a typing animation.

---

## Data Model

**User**
| Field | Type | Notes |
|---|---|---|
| username | String | Required |
| email | String | Required, unique, stored lowercase |
| password | String | Required, bcrypt hash |
| createdAt / updatedAt | Date | Added automatically |

**Thread**
| Field | Type | Notes |
|---|---|---|
| userId | ObjectId | Owner of the thread |
| threadId | String | Required, unique, generated on the client |
| title | String | Defaults to "New Chat", set from the first message |
| messages | Array | Embedded documents: `role` (`user` or `assistant`), `content`, `timestamp` |
| createdAt / updatedAt | Date | Used to sort history by recent activity |

---

## API Reference

Base path: `/api`

### Authentication

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/api/auth/register` | Create an account. Body: `username`, `email`, `password`. Returns user info and a JWT. | No |
| POST | `/api/auth/login` | Log in. Body: `email`, `password`. Returns user info and a JWT. | No |

### Chat and threads

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/api/chat` | Send a message. Body: `message`, `threadId`. Returns `{ reply }`. When a valid token is sent, the exchange is saved to the thread. | Token for saving |
| GET | `/api/thread` | List all threads for the logged-in user, newest first. | Required |
| GET | `/api/thread/:threadId` | Get the messages of one thread. | Required |
| DELETE | `/api/thread/:threadId` | Delete one thread. | Required |

---

## Project Structure

```text
ContextFlow/
├── Backend/
│   ├── middleware/
│   │   └── authMiddleware.js     # Verifies JWT, attaches user to the request
│   ├── models/
│   │   ├── User.js               # User schema, password hashing, password check
│   │   └── Thread.js             # Thread and embedded message schemas
│   ├── routes/
│   │   ├── auth.routes.js        # Register and login
│   │   └── chat.js               # Chat and thread endpoints
│   ├── utils/
│   │   ├── generateToken.js      # JWT creation
│   │   └── OpenRouter.js         # OpenRouter API call
│   ├── server.js                 # App entry point, middleware, DB connection
│   └── package.json
├── Frontend/
│   ├── public/                   # Static assets
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   └── Style.css
│   │   ├── App.jsx               # Routes
│   │   ├── main.jsx              # Providers and router setup
│   │   ├── MyContext.jsx         # Auth state (user, token, login, register)
│   │   ├── ChatContext.jsx       # Chat state (prompt, reply, threads)
│   │   ├── ChatWindow.jsx        # Navbar, input box, sends prompts
│   │   ├── Chat.jsx              # Message list, Markdown rendering
│   │   ├── Sidebar.jsx           # Thread history, new chat, delete
│   │   └── auth.js               # Token helpers and authenticated fetch
│   ├── index.html
│   └── package.json
└── README.md
```

---

## Getting Started

### Prerequisites
- Node.js 18 or higher and npm
- Git
- A MongoDB database (local or MongoDB Atlas)
- An [OpenRouter](https://openrouter.ai/) API key

### 1. Clone the repository

```bash
git clone https://github.com/Yashrane25/ContextFlow.git
cd ContextFlow
```

### 2. Set up the backend

```bash
cd Backend
npm install
```

Create a `.env` file inside the `Backend` folder:

```env
PORT=8080
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
OPENROUTER_API_KEY=your_openrouter_api_key
```

Start the server:

```bash
node server.js
```

### 3. Set up the frontend

```bash
cd ../Frontend
npm install
```

The frontend currently calls the deployed backend URL directly. To use your local backend, replace the base URL in these files with `http://localhost:8080`:

- `src/MyContext.jsx` (login and register)
- `src/ChatWindow.jsx` (chat)
- `src/Sidebar.jsx` (thread list, load and delete)

Start the dev server:

```bash
npm run dev
```

---

## Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Port for the Express server |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign and verify JWTs |
| `OPENROUTER_API_KEY` | API key from openrouter.ai |

Never commit your `.env` file.

---

## Contact

**Yash Rane**
- GitHub: [Yashrane25](https://github.com/Yashrane25)
- LinkedIn: [yashrane25](https://www.linkedin.com/in/yashrane25/)

---

<div align="center">

If you found this project useful, consider giving it a star.

</div>
