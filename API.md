# SIA101 Movie Management REST API

A REST API for managing movies, genres, directors, actors, casts and reviews. Built with **Node.js**, **Express** and **Firebase (Authentication + Cloud Firestore)**.

**Prepared by:** Minas, Rosselon Jr. L  
**Course / Section:** III-BSIT

> The API and the Movie Management website use the **same Firestore database** (`my-midterm-req`). Anything you add, edit or delete through the API also shows up on the website, and the other way around.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Authentication](#authentication)
- [Endpoints](#endpoints)
- [Request Fields](#request-fields)
- [Filters](#filters)
- [Editing and Deleting](#editing-and-deleting)
- [Record IDs](#record-ids)
- [Response Codes](#response-codes)
- [Testing in Postman](#testing-in-postman)
- [Troubleshooting](#troubleshooting)
- [Security Notes](#security-notes)

---

## Tech Stack

| Technology | Purpose |
|---|---|
| Node.js + Express 5 | Web server and routing |
| Firebase Admin SDK (v14) | Verifies tokens and talks to Firestore |
| Firebase Authentication | Register / log in with email and password |
| Cloud Firestore | Database |
| dotenv, cors | Environment variables and CORS |

---

## Project Structure

```
MINAS_IM_SIA/
├── configuration/
│   ├── firebaseConfig.js      # Initializes Firebase + Firestore (db)
│   └── firebaseAdmin.js       # Exports Firebase Auth (getAuth)
├── controllers/
│   ├── authController.js      # register / login
│   └── crudController.js      # generic CRUD handlers
├── middleware/
│   └── authMiddleware.js      # Bearer token check
├── routes/
│   ├── index.js               # Protected CRUD routes
│   └── authRoutes.js          # Public auth routes
├── utils/
│   ├── ApiError.js            # Error with HTTP status
│   ├── firestoreService.js    # Firestore logic (list, create, update, delete)
│   └── schemas.js             # Field rules and relationships
├── postman/                   # Postman collection
├── credentials/               # serviceAccountKey.json (NOT committed)
├── .env                       # FIREBASE_API_KEY (NOT committed)
├── server.js                  # App entry point
└── package.json
```

---

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Add your Firebase service account key

1. Open the [Firebase Console](https://console.firebase.google.com/) and select the **my-midterm-req** project.
2. Go to **Project settings → Service accounts → Generate new private key**.
3. Save the downloaded file as:

```
credentials/serviceAccountKey.json
```

When the server starts it prints `Firebase project: my-midterm-req`. If it shows a different project, you downloaded the wrong key.

### 3. Create the `.env` file

In the project root, create a file named `.env`:

```env
FIREBASE_API_KEY=your_web_api_key_here
PORT=3000
```

Find the Web API key in **Firebase Console → Project settings → General**. In **Authentication → Sign-in method**, make sure **Email/Password** is enabled.

### 4. Start the server

```bash
npm start
```

You should see:

```
Firebase project: my-midterm-req
Server running at http://localhost:3000
```

Keep this terminal open while you use the API. Check it in your browser at `http://localhost:3000`.

---

## Authentication

All `/api` data requests (including GET) need a Firebase **ID token**. Only the routes below are public.

| Route | Token needed? |
|---|---|
| `GET /` | No |
| `POST /api/auth/register` | No |
| `POST /api/auth/login` | No |
| Everything else under `/api/...` | **Yes** |

### Register

`POST /api/auth/register`

```json
{
  "email": "newuser@example.com",
  "password": "your-password"
}
```

The password must be at least 6 characters.

### Log in

`POST /api/auth/login`

```json
{
  "email": "youraccount@example.com",
  "password": "your-password"
}
```

Both return:

```json
{
  "message": "Authentication successful!",
  "uid": "abc123...",
  "email": "youraccount@example.com",
  "idToken": "eyJhbGciOi...",
  "refreshToken": "AMf-vB...",
  "expiresIn": "3600"
}
```

### Use the token

Send the `idToken` in the `Authorization` header:

```
Authorization: Bearer <idToken>
```

In Postman: **Authorization → Auth Type: Bearer Token**, then paste only the token value (no quotes, and do not type `Bearer` yourself).

Tokens expire after about **1 hour**. When requests start returning `401`, log in again. This API has no refresh endpoint.

### Account errors

| Error | Meaning |
|---|---|
| `Email and password are required.` | Missing `email` or `password` in the body |
| `INVALID_LOGIN_CREDENTIALS` | Wrong email or password, or the account does not exist |
| `EMAIL_EXISTS` | That email is already registered |
| `WEAK_PASSWORD` | Password is shorter than 6 characters |
| `INVALID_EMAIL` | Email format is not valid |

Account errors return status `400` as `{ "error": "..." }`.

---

## Endpoints

Base URL: `http://localhost:3000/api`

| Resource | Path |
|---|---|
| Genres | `/genres` |
| Directors | `/directors` |
| Actors | `/actors` |
| Movies | `/movies` |
| Movie-Actors (cast) | `/movie-actors` |
| Reviews | `/reviews` |

Every resource supports the same requests:

| Action | Request |
|---|---|
| Get all records | `GET /api/{resource}` |
| Get one record | `GET /api/{resource}/:id` |
| Add a record | `POST /api/{resource}` |
| Replace a record | `PUT /api/{resource}/:id` |
| Edit selected fields | `PATCH /api/{resource}/:id` |
| Delete a record | `DELETE /api/{resource}/:id` |

Extra request for movies:

| Action | Request |
|---|---|
| Movie with its genre, director, cast and reviews | `GET /api/movies/:id/details` |

---

## Request Fields

Do **not** send an ID in the body. The API assigns it automatically.

### Genres

| Field | Type | Required | Notes |
|---|---|---|---|
| `genreName` | string | Yes | |
| `description` | string | No | Default: empty |

```json
{
  "genreName": "Science Fiction",
  "description": "Stories about imagined science and technology."
}
```

### Directors and Actors

| Field | Type | Required | Notes |
|---|---|---|---|
| `firstName` | string | Yes | |
| `lastName` | string | Yes | |
| `nationality` | string | No | Default: empty |
| `birthyear` | whole number | No | 1800 to current year, or `null` |

```json
{
  "firstName": "Christopher",
  "lastName": "Nolan",
  "nationality": "British-American",
  "birthyear": 1970
}
```

### Movies

| Field | Type | Required | Notes |
|---|---|---|---|
| `title` | string | Yes | |
| `description` | string | No | Default: empty |
| `releaseYear` | whole number | Yes | 1888 up to 5 years from now |
| `genreId` | whole number | Yes | Must be an existing genre |
| `directorId` | whole number | Yes | Must be an existing director |
| `duration` | whole number | No | Minutes. Default: 0 |
| `rating` | number | No | 0 to 10, or `null` |
| `receivedOscar` | boolean | No | Default: `false` |
| `posterURL` | string | No | |
| `backdropUrl` | string | No | Note the lowercase `rl` |
| `trailerUrl` | string | No | |
| `status` | string | No | `playing` or `soon`. Default: `playing` |

```json
{
  "title": "Interstellar",
  "description": "A team travels through space to find a future for humanity.",
  "releaseYear": 2014,
  "genreId": 1,
  "directorId": 1,
  "duration": 169,
  "rating": 8.7,
  "receivedOscar": true,
  "posterURL": "https://example.com/poster.jpg",
  "backdropUrl": "https://example.com/backdrop.jpg",
  "trailerUrl": "https://example.com/trailer",
  "status": "playing"
}
```

### Movie-Actors

| Field | Type | Required | Notes |
|---|---|---|---|
| `movieId` | whole number | Yes | Must be an existing movie |
| `actorId` | whole number | Yes | Must be an existing actor |
| `characterName` | string | Yes | |

```json
{
  "movieId": 1,
  "actorId": 1,
  "characterName": "Cooper"
}
```

The same actor cannot be added to the same movie twice (`409`).

### Reviews

| Field | Type | Required | Notes |
|---|---|---|---|
| `movieId` | whole number | Yes | Must be an existing movie |
| `reviewerName` | string | Yes | |
| `rating` | whole number | Yes | 1 to 5 |
| `comment` | string | No | Default: empty |
| `reviewDate` | date string | No | Example: `2026-12-10`. Defaults to now |

```json
{
  "movieId": 1,
  "reviewerName": "Alex",
  "rating": 5,
  "comment": "A memorable science-fiction film.",
  "reviewDate": "2026-12-10"
}
```

### Order for adding data

Records point to other records, so add them in this order:

1. Genres and Directors
2. Actors
3. Movies
4. Movie-Actors and Reviews

---

## Filters

Add filters after `?` and combine them with `&`.

| Request | Result |
|---|---|
| `GET /api/movies?genreId=1` | Movies of one genre |
| `GET /api/movies?directorId=2` | Movies of one director |
| `GET /api/movies?status=playing` | Movies that are `playing` or `soon` |
| `GET /api/movies?receivedOscar=true` | Oscar-winning movies |
| `GET /api/movies?q=space` | Search title and description |
| `GET /api/movie-actors?movieId=1` | Cast of one movie |
| `GET /api/movie-actors?actorId=2` | Movies of one actor |
| `GET /api/reviews?movieId=1` | Reviews of one movie |

---

## Editing and Deleting

**PUT** replaces the record. Send all required fields.

```http
PUT /api/genres/1
```

```json
{
  "genreName": "Science Fiction",
  "description": "Updated genre description."
}
```

**PATCH** changes only the fields you send (at least one is needed).

```http
PATCH /api/movies/1
```

```json
{
  "rating": 9.1,
  "receivedOscar": true
}
```

**DELETE** removes a record.

```http
DELETE /api/movies/1
```

```json
{
  "message": "Movie deleted successfully",
  "data": { "id": 1, "title": "Interstellar" },
  "cascadeDeleted": { "movieActors": 2, "reviews": 1 }
}
```

### Rules for related records

| You delete | What happens |
|---|---|
| A **movie** | Its cast links and reviews are deleted too (shown in `cascadeDeleted`) |
| A **genre** | Blocked with `409` while any movie uses it |
| A **director** | Blocked with `409` while any movie uses it |
| An **actor** | Blocked with `409` while the actor is in any cast |

---

## Record IDs

IDs are whole numbers (`1`, `2`, `3`, ...) assigned by the server. Each resource counts separately.

| Resource | ID field |
|---|---|
| Movies | `movieId` |
| Genres | `genreId` |
| Directors | `directorId` |
| Actors | `actorId` |
| Movie-Actors | `movieActorId` |
| Reviews | `reviewId` |

IDs in a URL must be positive whole numbers. When linking records, send numbers (`1`), not text (`"1"`).

---

## Response Codes

| Code | Meaning |
|---|---|
| `200` | Request worked |
| `201` | Record created |
| `400` | Validation failed, wrong ID format, bad JSON, or an account error |
| `401` | Token missing, invalid or expired |
| `404` | Record or route not found |
| `409` | Conflict (duplicate cast member, or record still in use) |
| `500` | Server error |

Validation errors list every problem:

```json
{
  "error": "Validation failed.",
  "details": [
    "title is required.",
    "rating must be at most 10."
  ]
}
```

---

## Testing in Postman

1. Run `POST /api/auth/register`, then `POST /api/auth/login`.
2. In the login request, open **Scripts → Post-response** and add:

   ```javascript
   pm.environment.set("BearerToken", pm.response.json().idToken);
   ```

3. In your data requests, set **Authorization → Bearer Token** to `{{BearerToken}}`.
4. Make sure your environment is selected in the top-right corner of Postman.

A ready-made collection is in the `postman/` folder (**Import** it in Postman).

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `ECONNREFUSED 127.0.0.1:3000` | The server is not running. Run `npm start` and keep the terminal open. |
| `Invalid protocol: post http:` | The word `POST` was typed into the URL box. |
| `INVALID_LOGIN_CREDENTIALS` | Wrong credentials, or register the account first. |
| `401` on every request | Token is expired, has quotes or `Bearer` in it, or the wrong variable is used. Log in again. |
| `Cannot find module ...` | A file is in the wrong folder. Compare with [Project Structure](#project-structure). |
| `admin.auth is not a function` | Using the old Firebase Admin style. This project uses `getAuth()` from `firebase-admin/auth` (v14). |
| `400 ... does not exist in ...` | The linked genre, director, movie or actor has not been created yet. |

---

## Security Notes

- **Never commit** `credentials/serviceAccountKey.json` or `.env`. They are listed in `.gitignore`.
- If a key was ever pushed to GitHub, delete it in Firebase Console (**Service accounts**) and generate a new one.
- Keep your `idToken` and `refreshToken` private. Do not post them in screenshots.

---

## Author

**Minas, Rosselon Jr. L**  
III-BSIT
