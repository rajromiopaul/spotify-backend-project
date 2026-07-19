# Spotify Backend Project

A Node.js/Express REST API that powers a Spotify-like music streaming service. It supports user and artist authentication, music/album uploads, and file storage via ImageKit, with data persisted in MongoDB.

## Features

- **Authentication** — Register, login, and logout with JWT stored in HTTP-only cookies, and passwords hashed with bcrypt.
- **Role-based access** — Users are either `user` or `artist`. Artists can upload music and create albums; regular users can browse music and albums.
- **Music uploads** — Audio files are uploaded via `multipart/form-data` and stored using ImageKit.
- **Albums** — Artists can group their tracks into albums.
- **MongoDB models** — Mongoose schemas for users, music, and albums with relational references (e.g. an album references its artist and tracks).

## Tech Stack

- [Express 5](https://expressjs.com/) — web framework
- [Mongoose](https://mongoosejs.com/) — MongoDB ODM
- [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) — authentication tokens
- [bcryptjs](https://github.com/dcodeIO/bcrypt.js) — password hashing
- [multer](https://github.com/expressjs/multer) — multipart form/file handling
- [@imagekit/nodejs](https://imagekit.io/) — media storage and delivery
- [cookie-parser](https://github.com/expressjs/cookie-parser) — cookie parsing
- [dotenv](https://github.com/motdotla/dotenv) — environment variable management

## Project Structure

```
spotify-backend-project/
├── server.js                      # App entry point, starts the server & connects to DB
└── src/
    ├── app.js                     # Express app setup and route mounting
    ├── db/
    │   └── db.js                  # MongoDB connection via Mongoose
    ├── controllers/
    │   ├── auth.controller.js     # Register / login / logout logic
    │   └── music.controller.js    # Music & album CRUD logic
    ├── middlewares/
    │   └── auth.middleware.js     # JWT verification & role-based guards
    ├── models/
    │   ├── user.model.js          # User schema
    │   ├── music.model.js         # Music schema
    │   └── album.model.js         # Album schema
    ├── routes/
    │   ├── auth.routes.js         # /api/auth routes
    │   └── music.route.js         # /api/music routes
    └── services/
        └── storage.service.js     # ImageKit upload integration
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- A MongoDB database (local or a hosted instance like MongoDB Atlas)
- An [ImageKit](https://imagekit.io/) account with a private API key

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/rajromiopaul/spotify-backend-project.git
   cd spotify-backend-project
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the project root with the following variables:
   ```env
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
   ```

4. Start the server:
   ```bash
   npm start
   ```

   The API will be available at `http://localhost:3000`.

## API Reference

### Auth — `/api/auth`

| Method | Endpoint    | Description                          | Body                                                    |
|--------|-------------|---------------------------------------|-----------------------------------------------------------|
| POST   | `/register` | Register a new user or artist         | `{ username, email, password, role? }` (`role`: `"user"` \| `"artist"`, defaults to `"user"`) |
| POST   | `/login`    | Log in with username/email + password | `{ username?, email?, password }`                       |
| POST   | `/logout`   | Log out and clear the auth cookie     | —                                                          |

Successful register/login responses set a `token` cookie (JWT) used to authenticate subsequent requests.

### Music — `/api/music`

| Method | Endpoint         | Description                       | Auth Required        | Body / Notes                                      |
|--------|-------------------|-------------------------------------|-----------------------|-----------------------------------------------------|
| POST   | `/upload`         | Upload a new track                  | Artist                | `multipart/form-data` — `title` (text), `music` (file) |
| POST   | `/album`          | Create a new album                  | Artist                | `{ title, musics: [musicId, ...] }`                |
| GET    | `/`               | List up to 20 tracks                | User                   | Returns tracks with populated artist info          |
| GET    | `/albums`         | List all albums                     | User                   | Returns album title + artist info                  |
| GET    | `/albums/:albumId`| Get a single album by ID            | User                   | Returns album with populated artist & track details |

Authenticated routes expect the `token` cookie set during login/registration. Artist-only routes reject users with role `"user"`, and vice versa.

## Data Models

**User**
- `username` (string, unique, required)
- `email` (string, unique, required)
- `password` (string, hashed, required)
- `role` (`"user"` | `"artist"`, default `"user"`)

**Music**
- `uri` (string, required) — URL of the uploaded audio file
- `title` (string, required)
- `artist` (ObjectId ref → `user`, required)

**Album**
- `title` (string, required)
- `musics` (array of ObjectId ref → `music`)
- `artist` (ObjectId ref → `user`, required)

## License

ISC
