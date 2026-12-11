# SIA101 Movie Management REST API

A REST API for managing movies, genres, directors, actors, casts and reviews. Built with **Node.js**, **Express** and **Firebase (Authentication + Cloud Firestore)**.

**Prepared by:** Minas, Rosselon Jr. L  
**Course / Section:** III-BSIT

> The API and the Movie Management website use the **same Firestore database** (`my-midterm-req`). Anything you add, edit or delete through the API also shows up on the website, and the other way around.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation Guide](#installation-guide)
- [Authentication](#authentication)
- [Endpoints](#endpoints)
- [Request Fields](#request-fields)
- [GET Query Parameters](#get-query-parameters)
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

## Installation Guide

Follow these steps in order. Commands are shown for **Windows PowerShell**; they also work on macOS and Linux unless noted.

### Prerequisites

| Requirement | Version | Check with |
|---|---|---|
| [Node.js](https://nodejs.org/) | **22 or newer** (required by firebase-admin v14) | `node -v` |
| npm | Comes with Node.js | `npm -v` |
| [Git](https://git-scm.com/) | Any recent version | `git --version` |
| [Postman](https://www.postman.com/downloads/) | Any recent version | Used to test the API |
| A Firebase project | `my-midterm-req` | [Firebase Console](https://console.firebase.google.com/) |

If `node -v` shows a version lower than 22, install the latest LTS from nodejs.org, then reopen your terminal.

### Step 1: Get the project

Clone the repository:

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

Or download the ZIP from GitHub (**Code → Download ZIP**), extract it, and open a terminal inside the folder that contains `package.json` and `server.js`.

Check that you are in the right folder:

```powershell
dir
```

You should see `server.js`, `package.json`, and the folders `configuration`, `controllers`, `middleware`, `routes` and `utils`.

### Step 2: Install the packages

```bash
npm install
```

This installs `express`, `cors`, `dotenv` and `firebase-admin`, and creates the `node_modules` folder.

### Step 3: Add the Firebase service account key

This file lets the server connect to your Firestore database. It is **not** included in the repository for security reasons.

1. Open the [Firebase Console](https://console.firebase.google.com/) and select the project **my-midterm-req**.
2. Click the gear icon, then **Project settings**.
3. Open the **Service accounts** tab.
4. Click **Generate new private key**, then confirm.
5. Create a folder named `credentials` in the project root (next to `server.js`).
6. Move the downloaded file into it and rename it exactly:

```
credentials/serviceAccountKey.json
```

### Step 4: Create the `.env` file

1. In the Firebase Console, go to **Project settings → General**.
2. Copy the **Web API Key**.
3. In the project root, create a file named `.env` (no other extension):

```env
FIREBASE_API_KEY=paste_your_web_api_key_here
PORT=3000
```

On Windows, make sure the file is not saved as `.env.txt`. You can create it from PowerShell:

```powershell
@"
FIREBASE_API_KEY=paste_your_web_api_key_here
PORT=3000
"@ | Set-Content -Encoding utf8 .env
```

### Step 5: Turn on Email/Password sign-in

1. In the Firebase Console, open **Authentication → Sign-in method**.
2. Enable **Email/Password** and save.

Without this, register and login return an error.

### Step 6: Check the database connection (optional)

```bash
node testFirestore.js
```

A working setup prints `Successfully connected to Firestore!` and lists your collections.

### Step 7: Start the server

```bash
npm start
```

A working server prints:

```
Firebase project: my-midterm-req
API ROUTER LOADED
AUTH ROUTES LOADED
Server running at http://localhost:3000
```

**Keep this terminal open.** Closing it stops the server. To stop it yourself, press `Ctrl + C`.

Open `http://localhost:3000` in your browser. You should see:

```json
{
  "message": "SIA101 REST API Server is running!",
  "status": "Online"
}
```

### Step 8: Set up Postman

1. Open Postman and click **Import**.
2. Choose `postman/IM101_Movie_API.postman_collection.json`.
3. Create an **Environment** (for example `SIA_FINALS_Environment`) with a variable named `BearerToken`, and select that environment in the top-right corner.
4. Send `POST http://localhost:3000/api/auth/register` with your email and password, then `POST http://localhost:3000/api/auth/login`.
5. Copy the `idToken` from the response into `BearerToken` (or use the script in [Testing in Postman](#testing-in-postman)).
6. Send `GET http://localhost:3000/api/movies`. A `200` response means everything works.

### Installation problems

| Problem | Fix |
|---|---|
| `'node' is not recognized` | Node.js is not installed, or the terminal was open before installing it. Reinstall and reopen the terminal. |
| `npm install` fails with an engine warning | Your Node.js is older than 22. Update it. |
| `Cannot find module '../credentials/serviceAccountKey.json'` | The key is missing or in the wrong place. See Step 3. |
| `FIREBASE_API_KEY is missing from .env` | The `.env` file is missing, misnamed, or in the wrong folder. See Step 4. |
| Server prints a different project than `my-midterm-req` | You downloaded a key from the wrong Firebase project. |
| `EADDRINUSE: address already in use :::3000` | Another program uses port 3000. Close it, or change `PORT` in `.env`. |
| `ECONNREFUSED` in Postman | The server is not running. Repeat Step 7. |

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

## GET Query Parameters

Query parameters are options added to the end of a **GET** URL, after a `?`. They narrow down the list that comes back. Join several with `&`:

```
GET /api/movies?genreId=1&status=playing&receivedOscar=true
```

They only work on the **list request** (`GET /api/{resource}`). They do nothing on `GET /api/{resource}/:id` or `GET /api/movies/:id/details`. Like every other API request, they need the Bearer token.

### Parameters per resource

| Resource | Parameter | Type | What it does |
|---|---|---|---|
| `/api/movies` | `genreId` | whole number | Only movies of this genre |
| `/api/movies` | `directorId` | whole number | Only movies by this director |
| `/api/movies` | `status` | text | Only movies with this status: `playing` (Now Playing) or `soon` (Coming Soon) |
| `/api/movies` | `receivedOscar` | `true` or `false` | `true` returns Oscar winners; anything else returns movies without an Oscar |
| `/api/movies` | `q` | text | Search for words in the **title or description** (not case sensitive) |
| `/api/movie-actors` | `movieId` | whole number | The cast of one movie |
| `/api/movie-actors` | `actorId` | whole number | Every movie one actor appears in |
| `/api/reviews` | `movieId` | whole number | Reviews of one movie |
| `/api/genres` | none | | Returns all genres |
| `/api/directors` | none | | Returns all directors |
| `/api/actors` | none | | Returns all actors |

Path parameters are different: `:id` in `GET /api/movies/:id` is part of the URL path (for example `/api/movies/5`), not a query parameter, and must be a positive whole number.

### Examples

| Goal | Request |
|---|---|
| All Sci-Fi movies (genre 2) | `GET /api/movies?genreId=2` |
| All movies by director 3 | `GET /api/movies?directorId=3` |
| Movies that are Coming Soon | `GET /api/movies?status=soon` |
| Oscar winners | `GET /api/movies?receivedOscar=true` |
| Search for the word "space" | `GET /api/movies?q=space` |
| Oscar winners in genre 1 that are Now Playing | `GET /api/movies?genreId=1&status=playing&receivedOscar=true` |
| Search inside one genre | `GET /api/movies?genreId=2&q=dream` |
| Cast of movie 1 | `GET /api/movie-actors?movieId=1` |
| Movies of actor 4 | `GET /api/movie-actors?actorId=4` |
| One actor in one movie | `GET /api/movie-actors?movieId=1&actorId=4` |
| Reviews of movie 1 | `GET /api/reviews?movieId=1` |

**Sample response** for `GET /api/movies?status=soon` (an array, sorted by ID):

```json
[
  {
    "id": 12,
    "movieId": 12,
    "title": "Example Movie",
    "releaseYear": 2027,
    "genreId": 2,
    "directorId": 3,
    "status": "soon",
    "receivedOscar": false
  }
]
```

If nothing matches, the response is an empty array: `[]`.

### How filters behave

- **Combining:** all parameters are joined with AND. A movie must match every one to appear.
- **Exact match:** `genreId`, `directorId`, `movieId`, `actorId` and `status` must match exactly. `q` is the only partial, case-insensitive search.
- **`receivedOscar`:** only the text `true` means true. Any other value (including `false` or `yes`) is treated as false.
- **Unknown parameters** (for example `?color=red`) are ignored, and the full list is returned.
- **Sorting:** results are always returned in ID order (1, 2, 3, ...).

### Errors

| Request | Status | Response |
|---|---|---|
| `GET /api/movies?genreId=abc` | `400` | `{ "error": "genreId must be a whole number." }` |
| `GET /api/movie-actors?movieId=1.5` | `400` | `{ "error": "movieId must be a whole number." }` |
| No Bearer token | `401` | `{ "message": "Please sign up or log in to access this resource." }` |

### Using query parameters in Postman

1. Create a **GET** request, for example `http://localhost:3000/api/movies`.
2. Open the **Params** tab.
3. Type the parameter name in the **Key** column (for example `genreId`) and the value in **Value** (for example `2`). Postman adds `?genreId=2` to the URL for you.
4. Add more rows for more filters. Untick a row to turn that filter off without deleting it.
5. Make sure **Authorization** is set to Bearer Token with `{{BearerToken}}`, then click **Send**.

### Website equivalents

| Website feature | API query |
|---|---|
| Search box (title) | `?q=text` (the website also searches genre, director, actor, character and year in the browser) |
| Now Playing tab | `?status=playing` |
| Coming Soon tab | `?status=soon` |
| Oscar Winners tab | `?receivedOscar=true` |
| Cast list of a movie | `/api/movie-actors?movieId=` |
| Reviews tab of a movie | `/api/reviews?movieId=` |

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
