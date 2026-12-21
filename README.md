# Cyphers

Full-stack real-time chat application built with Node.js, Express, Socket.io, and MySQL — featuring multi-room conversations, direct messaging, live presence, file sharing, Google OAuth, and an integrated `@ai` assistant.

For a quick 5-minute setup walkthrough, see [QUICK_START.md](QUICK_START.md).

## Features

- **Authentication:** Email/password registration and login, Google OAuth via Passport.js, and JWT-based sessions.
- **Real-time Messaging:** Multi-room channels (General, Gaming, Music, Movies), private direct messaging, message replies, reactions, and live typing indicators.
- **Friends & Presence:** Friend requests (send, accept, decline), real-time online/offline status, and private friend threads.
- **File Sharing:** Uploads up to 50 MB with progress tracking and inline previews for images, video, audio, and documents.
- **AI Assistant (`@ai`):** Context-aware chatbot backed by OpenRouter free-tier models (Llama, Gemma, Phi, Mistral) configured server-side via `.env`. See [AI_SETUP.md](AI_SETUP.md).

## Tech Stack

- **Backend:** Node.js, Express, Socket.io, MySQL, Passport.js, JWT, Multer
- **Frontend:** Vanilla JavaScript, Tailwind CSS, Socket.io Client, Font Awesome

## Prerequisites

- Node.js (v14+)
- MySQL Server
- npm or yarn

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/MKhattab7050/cyphers.git
   cd cyphers
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Initialize the MySQL database**

   Create a database named `final-db` and apply [database-setup.sql](database-setup.sql) (or run `node setup-database.js`). See [DATABASE_README.md](DATABASE_README.md) for schema details.

4. **Configure environment variables**

   ```bash
   cp .env.example .env
   ```

   Set your credentials in `.env`:
   ```env
   # Database
   DB_HOST=localhost
   DB_USER=root
   DB_PASS=your_password
   DB_NAME=final-db

   # Auth
   JWT_SECRET_KEY=your_long_random_secret_key
   JWT_EXPIRES_IN=1d

   # Google OAuth (optional)
   GOOGLE_CLIENT_ID=your_google_client_id
   GOOGLE_CLIENT_SECRET=your_google_client_secret
   GOOGLE_CALLBACK_URL=http://localhost:5000/auth/google/callback

   # OpenRouter AI (optional, server-side)
   OPENROUTER_API_KEY=your_openrouter_api_key
   ```

5. **Run the server**
   ```bash
   npm start
   ```

   Open `http://localhost:5000`.

## Project Structure

```text
cyphers/
├── client/          # Frontend pages, scripts, styles, and static assets
├── Controllers/     # Request handlers
├── Models/          # Database models
├── Routes/          # Express route definitions
├── middleware/      # Auth, upload, and security middleware
├── config/          # Database and Passport configuration
├── server.js        # Express + Socket.io entrypoint
└── database-setup.sql
```

## Security Notes

- Keep `.env` out of version control and rotate default JWT / OAuth credentials before deploying.
- Terminate TLS (HTTPS) in front of the server in production.
- See [SECURITY_FIXES_APPLIED.md](SECURITY_FIXES_APPLIED.md) for applied hardening measures.

## License

MIT License.
