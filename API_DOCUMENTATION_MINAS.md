# Movie Shelf: Movie Management System

### Technical Documentation (Website + REST API + Firestore)

**Prepared by:** Minas, Rosselon Jr. L  
**Course / Section:** III-BSIT  
**Subject:** SIA101 / IM101 Final Requirement  
**Firebase project:** `my-midterm-req`

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [System Architecture](#2-system-architecture)
3. [Technology Stack](#3-technology-stack)
4. [Project Structure](#4-project-structure)
5. [Installation and Setup](#5-installation-and-setup)
6. [Database Design](#6-database-design)
7. [Website Documentation](#7-website-documentation)
8. [REST API Documentation](#8-rest-api-documentation)
9. [How the Website and the API Work Together](#9-how-the-website-and-the-api-work-together)
10. [Security](#10-security)
11. [Testing Guide](#11-testing-guide)
12. [Troubleshooting](#12-troubleshooting)
13. [Known Differences and Limitations](#13-known-differences-and-limitations)

---

## 1. System Overview

**Movie Shelf** is a movie management system made of two applications that share **one Firestore database**:

| Part | What it is | Who uses it |
|---|---|---|
| **Website** (`my-midterm-req`) | A React single-page app where people browse movies, search, watch trailers, read reviews, and (when signed in) add, edit and delete data. | Viewers and signed-in editors |
| **REST API** (`MINAS_IM_SIA`) | A Node.js / Express server that exposes the same data over HTTP so it can be tested in Postman or used by other programs. | Developers and testers |

Because both use the same Firestore project, **anything created, edited or deleted in one appears in the other**. For example, a movie added in Postman shows up on the website immediately, without refreshing.

### What the system manages

The database has six data sections plus a helper collection:

- **Movies**: the films shown on the website
- **Genres**: categories such as Action or Sci-Fi
- **Directors** and **Actors**: people records
- **Movie Actors**: the cast list that links actors to movies, with a character name
- **Reviews**: ratings (1 to 5) and comments for movies
- **Counters**: a helper collection that produces auto-incrementing IDs (1, 2, 3, ...)

---

## 2. System Architecture

```mermaid
flowchart LR
    subgraph Clients
        U[Viewer / Editor<br/>Web browser]
        P[Developer<br/>Postman]
    end

    subgraph Website["Website: React + Vite"]
        W[App.jsx + components<br/>Firebase client SDK]
    end

    subgraph API["REST API: Node.js + Express"]
        M[authMiddleware<br/>verifies ID token]
        C[crudController +<br/>firestoreService]
    end

    subgraph Firebase["Firebase project: my-midterm-req"]
        A[(Authentication)]
        F[(Cloud Firestore)]
        S[(Storage<br/>trailer videos)]
    end

    U --> W
    W -- sign in / sign up --> A
    W -- read live + write --> F
    W -- upload video --> S

    P -- "POST /api/auth/login" --> API
    API -- REST sign-in --> A
    P -- "Bearer idToken" --> M
    M --> C
    C -- Admin SDK --> F
```

### How a request flows

**Website:** The browser talks to Firebase directly using the Firebase client SDK. **Firestore security rules** decide who may read and write.

**API:** Postman talks to the Express server. The server checks the Bearer token (`authMiddleware.js`), validates the data (`schemas.js`), then reads or writes Firestore using the **Admin SDK**. The Admin SDK ignores security rules, so the API performs its own validation and reference checks in code.

---

## 3. Technology Stack

### Website

| Technology | Version | Purpose |
|---|---|---|
| React | 19 | User interface |
| Vite | 8 | Dev server and build tool |
| Firebase JS SDK | 13 | Authentication, Firestore, Storage |
| oxlint | 1.x | Code linting |

### REST API

| Technology | Version | Purpose |
|---|---|---|
| Node.js | **22 or newer** | Runtime (required by firebase-admin v14) |
| Express | 5 | Web server and routing |
| firebase-admin | 14 | Verifies tokens, reads and writes Firestore |
| dotenv | 18 | Loads `.env` variables |
| cors | 2 | Allows cross-origin requests |

### Shared services

| Service | Use |
|---|---|
| Firebase Authentication | Email/Password and Google sign-in (website). Email/Password (API). |
| Cloud Firestore | The single database for both apps |
| Firebase Storage | Trailer video uploads from the website (up to 50 MB) |

---

## 4. Project Structure

### Website: `my-midterm-req/`

```
my-midterm-req/
├── index.html
├── vite.config.js
├── firestore.rules              # Security rules (public read, signed-in write)
├── package.json
└── src/
    ├── main.jsx                 # App entry point
    ├── App.jsx                  # Main UI: home, movie modal, add movie, database page
    ├── App.css / index.css      # Styles
    ├── configuration/
    │   └── config.jsx           # Firebase setup (auth, db, storage)
    ├── components/
    │   ├── auth.jsx             # Sign in / sign up / Google login screen
    │   └── EntityManager.jsx    # CRUD tables for genres, directors, actors, cast, reviews
    └── services/
        ├── firestore.js         # Auto-increment IDs, reference checks, safe delete
        └── seedDatabase.js      # "Setup / Update Database" sample data tool
```

### REST API: `MINAS_IM_SIA/`

```
MINAS_IM_SIA/
├── server.js                    # Express app entry point (port 3000)
├── package.json
├── .env                         # FIREBASE_API_KEY (never commit)
├── credentials/
│   └── serviceAccountKey.json   # Admin key (never commit)
├── configuration/
│   ├── firebaseConfig.js        # Initializes Admin SDK + Firestore (db)
│   └── firebaseAdmin.js         # Exports getAuth() for token checks
├── controllers/
│   ├── authController.js        # register and login (Firebase REST)
│   └── crudController.js        # Generic CRUD handlers
├── middleware/
│   └── authMiddleware.js        # Verifies the Bearer ID token
├── routes/
│   ├── index.js                 # Protected CRUD routes
│   └── authRoutes.js            # Public /auth routes
├── utils/
│   ├── schemas.js               # Field rules, foreign keys, delete rules
│   ├── firestoreService.js      # list / create / update / remove / movieDetails
│   └── ApiError.js              # Error with an HTTP status
├── postman/
│   └── IM101_Movie_API.postman_collection.json
└── testFirestore.js             # Connection test
```

---

## 5. Installation and Setup

Set up Firebase first, then the website, then the API.

### 5.1 Prerequisites

| Requirement | Version | Check with |
|---|---|---|
| Node.js | 22 or newer | `node -v` |
| npm | Comes with Node.js | `npm -v` |
| Git | Any recent version | `git --version` |
| Postman | Any recent version | For testing the API |

### 5.2 Firebase setup (one time)

1. Open the [Firebase Console](https://console.firebase.google.com/) and select the project **my-midterm-req**.
2. **Authentication → Sign-in method:** enable **Email/Password** and **Google**.
3. **Firestore Database → Rules:** paste the contents of `firestore.rules` and click **Publish**.
4. **Storage:** make sure Storage is enabled (needed for trailer video uploads).
5. **Project settings → Service accounts → Generate new private key:** keep the downloaded file for the API (Section 5.4).
6. **Project settings → General:** copy the **Web API Key** for the API's `.env` file.

### 5.3 Run the website

```bash
cd my-midterm-req
npm install
npm run dev
```

Vite prints a local address, usually `http://localhost:5173`. Open it in your browser.

| Command | What it does |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build in `dist/` |
| `npm run preview` | Previews the production build |
| `npm run lint` | Checks the code with oxlint |

The Firebase connection is set in `src/configuration/config.jsx`. It must point to the project `my-midterm-req`.

**First-time data setup:**

1. Click **Sign in** and log in (the nav bar shows your name when signed in).
2. Open **Database → ⚙ Setup / Update Database**.

This converts old midterm movies to numeric IDs and adds sample genres, directors, actors, movies, cast and reviews. It is safe to run many times because it only adds what is missing.

### 5.4 Run the REST API

```bash
cd MINAS_IM_SIA
npm install
```

1. Create the folder `credentials` and save the service account key as `credentials/serviceAccountKey.json`.
2. Create a `.env` file in the project root:

   ```env
   FIREBASE_API_KEY=your_web_api_key_here
   PORT=3000
   ```

3. (Optional) Test the database connection:

   ```bash
   node testFirestore.js
   ```

4. Start the server:

   ```bash
   npm start
   ```

A working start prints:

```
Firebase project: my-midterm-req
API ROUTER LOADED
AUTH ROUTES LOADED
Server running at http://localhost:3000
```

Keep this terminal open while you use the API. Opening `http://localhost:3000` in a browser should show `"SIA101 REST API Server is running!"`.

The server prints a warning if the service account key belongs to a different project than `my-midterm-req`. Both apps **must** use the same project, or they will read different databases.

---

## 6. Database Design

### 6.1 Entity relationship diagram

```mermaid
erDiagram
    GENRES ||--o{ MOVIES : "genreId"
    DIRECTORS ||--o{ MOVIES : "directorId"
    MOVIES ||--o{ MOVIE_ACTORS : "movieId"
    ACTORS ||--o{ MOVIE_ACTORS : "actorId"
    MOVIES ||--o{ REVIEWS : "movieId"

    GENRES {
        int genreId PK
        string genreName
        string description
    }
    DIRECTORS {
        int directorId PK
        string firstName
        string lastName
        string nationality
        int birthyear
    }
    ACTORS {
        int actorId PK
        string firstName
        string lastName
        string nationality
        int birthyear
    }
    MOVIES {
        int movieId PK
        string title
        string description
        int releaseYear
        int genreId FK
        int directorId FK
        int duration
        number rating
        boolean receivedOscar
        string posterURL
        string backdropUrl
        string trailerUrl
        string status
    }
    MOVIE_ACTORS {
        int movieActorId PK
        int movieId FK
        int actorId FK
        string characterName
    }
    REVIEWS {
        int reviewId PK
        int movieId FK
        string reviewerName
        int rating
        string comment
        timestamp reviewDate
    }
```

### 6.2 Collections

| Collection | Primary key | Foreign keys | Label |
|---|---|---|---|
| `movies` | `movieId` | `genreId`, `directorId` | Movie |
| `genres` | `genreId` | none | Genre |
| `directors` | `directorId` | none | Director |
| `actors` | `actorId` | none | Actor |
| `movieActors` | `movieActorId` | `movieId`, `actorId` | Movie Actor |
| `reviews` | `reviewId` | `movieId` | Review |
| `counters` | collection name | none | Helper: `{ lastId: number }` |

### 6.3 Field reference

**genres**

| Field | Type | Required | Notes |
|---|---|---|---|
| `genreName` | string | Yes | |
| `description` | string | No | |

**directors** and **actors**

| Field | Type | Required | Notes |
|---|---|---|---|
| `firstName` | string | Yes | |
| `lastName` | string | Yes | |
| `nationality` | string | No | |
| `birthyear` | whole number | No | Between 1800 and the current year (API) |

**movies**

| Field | Type | Required | Notes |
|---|---|---|---|
| `title` | string | Yes | |
| `description` | string | No | |
| `releaseYear` | whole number | Yes | 1888 up to 5 years from now (API) |
| `genreId` | whole number | Yes | Must exist in `genres` |
| `directorId` | whole number | Yes | Must exist in `directors` |
| `duration` | whole number | No | Minutes |
| `rating` | number | No | 0 to 10 |
| `receivedOscar` | boolean | No | Default `false` |
| `posterURL` | string | No | Image link or image data |
| `backdropUrl` | string | No | Note the lowercase `rl` |
| `trailerUrl` | string | No | YouTube link or uploaded video link |
| `status` | string | No | `playing` or `soon` |

**movieActors**

| Field | Type | Required | Notes |
|---|---|---|---|
| `movieId` | whole number | Yes | Must exist in `movies` |
| `actorId` | whole number | Yes | Must exist in `actors` |
| `characterName` | string | Yes | |

**reviews**

| Field | Type | Required | Notes |
|---|---|---|---|
| `movieId` | whole number | Yes | Must exist in `movies` |
| `reviewerName` | string | Yes | |
| `rating` | whole number | Yes | 1 to 5 |
| `comment` | string | No | |
| `reviewDate` | timestamp | Yes on the website, optional in the API | The API uses the current time if you leave it out |

### 6.4 Numeric auto-increment IDs

Firestore does not auto-number documents, so both apps do it the same way:

1. A document `counters/<collection>` stores `{ lastId: N }`.
2. To create a record, a **transaction** reads the counter and adds 1 to get the new ID.
3. If that ID is already taken (for example, added by hand in the console), it skips ahead.
4. The transaction saves the new counter and the new record together (all or nothing).

The **document ID equals the ID field**. For example, the document `movies/5` has `movieId: 5`. Both apps share the same counters, so IDs never collide.

Every new record also gets a `createdAt` timestamp, and edited records get `updatedAt`.

### 6.5 Relationships and delete rules

Firestore has no foreign keys, so both apps check them in code:

- **On create or update:** the referenced record must exist (for example, a movie's `genreId` must be a real genre).
- **On delete:**

| You delete | What happens |
|---|---|
| A **movie** | Its cast links (`movieActors`) and reviews are **deleted too** (cascade) |
| A **genre** | **Blocked** while any movie uses it |
| A **director** | **Blocked** while any movie uses it |
| An **actor** | **Blocked** while the actor is in any movie's cast |

The same actor cannot be added to the same movie twice (the API returns `409`).

---

## 7. Website Documentation

### 7.1 User modes

| Mode | How you get it | What you can do |
|---|---|---|
| **Viewer** | Open the site without signing in | Browse, search, open movie details, watch trailers, read cast and reviews |
| **Editor** | Click **Sign in** and log in | Everything a viewer can do, plus add, edit and delete data |

A banner at the top tells viewers: *"You are a viewer. You can browse and search, but you need to sign in to add, edit or delete."* In the code, `canEdit = !!user`, so the **+ Add Movie** and **Database** buttons only appear after sign-in.

### 7.2 Signing in (`components/auth.jsx`)

- Email and password **sign in**
- **Create account** (sign up)
- **Continue with Google**
- Friendly error messages, for example *"Wrong email or password."* and *"Password must be at least 6 characters."*
- **← Back to browsing** returns to viewer mode

The same accounts work for the REST API, because both use the same Firebase Authentication project. An account created on the website can log in through `POST /api/auth/login`, and the other way around (Google accounts have no password, so they can't use the API login).

### 7.3 Pages

#### Home

- **Hero banner:** rotates through up to 8 recent movies that have artwork, with the title, a **Watch Now** button and a details button. A trailer can play quietly in the background (turned off if the device prefers reduced motion).
- **Tabs:** *Now Playing*, *Coming Soon* and *Oscar Winners*.
- **All Movies** shelf of poster cards. Cards show badges such as *Coming Soon* and Oscar.
- **Search** (the magnifier in the nav bar): matches **title, genre, director, actor, character name and release year**, and shows why each result matched (for example, *Actor: Leonardo DiCaprio*). Search covers all movies, not just the open tab.

#### Movie details window

Opens when you click a poster. It shows:

- Title, star rating, year, genre, duration, *Oscar Winner* and *Now Playing / Coming Soon* badges
- Description and the director
- **Cast** tab: each actor with the character they play
- **Reviews** tab: reviews with an average score
- **Watch Trailer** button (YouTube embed or an uploaded video file)
- Review form for signed-in users (they can also delete reviews); viewers are asked to sign in
- **Edit Movie** and **Delete movie** options for signed-in users

#### + Add Movie (editors only)

A form with: title, release year, description, genre, director, duration, rating, poster, backdrop, trailer, status (*Now Playing* or *Coming Soon*), Oscar checkbox, and a **cast** list (actor + character name). The poster and backdrop images are resized in the browser before saving. Trailer videos can be uploaded to Firebase Storage (maximum **50 MB**) or entered as a link.

#### Database (editors only)

- **⚙ Setup / Update Database:** loads sample data and converts old records (see Section 5.3).
- Tabs to manage every section: **Movies, Genres, Directors, Actors, Movie Actors, Reviews**, each with a table plus add, edit and delete.
- Reference fields (such as *Movie* or *Actor*) are dropdowns, so you cannot enter an ID that doesn't exist.

A banner warns editors if old midterm movies still have random IDs and need the setup tool.

### 7.4 How data loads (real time)

`listenToCollection()` in `services/firestore.js` uses Firestore `onSnapshot` on all six collections. Whenever data changes, whether from the website itself or from the REST API in Postman, **the page updates by itself**. No refresh is needed.

The website then joins the data in the browser (`useMemo` in `App.jsx`): each movie is combined with its genre name, director name, cast and reviews. This is the same result the API returns from `GET /api/movies/:id/details`.

### 7.5 Key source files

| File | Responsibility |
|---|---|
| `src/configuration/config.jsx` | Creates `auth`, `googleProvider`, `db` and `storage` |
| `src/services/firestore.js` | `createRecord`, `updateRecord`, `deleteRecord`, `listenToCollection`, reference checks, ID helpers |
| `src/services/seedDatabase.js` | `setupDatabase()`: converts old movies, adds 9 genres, 16 directors, actors, 20 sample movies, cast and reviews |
| `src/components/EntityManager.jsx` | Generic table + form for genres, directors, actors, movie actors and reviews |
| `src/components/auth.jsx` | Login and sign-up screen |
| `src/App.jsx` | Layout, search, hero, movie modal, add/edit movie forms, image and video fields |
| `firestore.rules` | Server-side security rules |

### 7.6 Tolerant field names

`canonicalize()` in `services/firestore.js` accepts alternative spellings of some fields (for example `GenreName`, `first_name`, `birthYear`). This keeps tables and dropdowns from showing blanks if someone typed a field name differently in the Firebase console. Old midterm movie fields (such as `ReceivedOscar`) are also accepted through `normalizeMovie()`.

---

## 8. REST API Documentation

**Base URL:** `http://localhost:3000`  
**Data prefix:** `/api`  
**Format:** JSON

### 8.1 Which requests need a token?

| Request | Token needed? |
|---|---|
| `GET /` (server check) | No |
| `POST /api/auth/register` | No |
| `POST /api/auth/login` | No |
| **Every other `/api/...` request, including GET** | **Yes** |

### 8.2 Authentication

**Register:** `POST /api/auth/register`  
**Log in:** `POST /api/auth/login`

```json
{
  "email": "youraccount@example.com",
  "password": "your-password"
}
```

Success response (`200`):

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

Send the `idToken` on every protected request:

```
Authorization: Bearer <idToken>
```

Tokens last about **1 hour**. When you get a `401`, log in again. In Postman, add this to the login request's **Scripts → Post-response** to save the token automatically:

```javascript
pm.environment.set("BearerToken", pm.response.json().idToken);
```

Then set **Authorization → Bearer Token** to `{{BearerToken}}`.

**Account errors** (status `400`, format `{ "error": "..." }`):

| Error | Meaning |
|---|---|
| `Email and password are required.` | Missing field in the body |
| `INVALID_LOGIN_CREDENTIALS` | Wrong credentials, or the account doesn't exist |
| `EMAIL_EXISTS` | Email already registered |
| `WEAK_PASSWORD` | Fewer than 6 characters |
| `INVALID_EMAIL` | Email format is not valid |

### 8.3 Endpoints

| Resource | Path | Website equivalent |
|---|---|---|
| Genres | `/api/genres` | Database → Genres |
| Directors | `/api/directors` | Database → Directors |
| Actors | `/api/actors` | Database → Actors |
| Movies | `/api/movies` | Home shelf, Add Movie, Database → Movies |
| Movie-Actors | `/api/movie-actors` | Cast list, Database → Movie Actors |
| Reviews | `/api/reviews` | Reviews tab, Database → Reviews |

Every resource supports:

| Action | Request |
|---|---|
| Get all records | `GET /api/{resource}` |
| Get one record | `GET /api/{resource}/:id` |
| Add a record | `POST /api/{resource}` |
| Replace a record | `PUT /api/{resource}/:id` |
| Edit selected fields | `PATCH /api/{resource}/:id` |
| Delete a record | `DELETE /api/{resource}/:id` |

Extra request:

| Action | Request |
|---|---|
| Movie with genre, director, cast and reviews | `GET /api/movies/:id/details` |

### 8.4 Filters

| Request | Result |
|---|---|
| `GET /api/movies?genreId=1` | Movies of one genre |
| `GET /api/movies?directorId=2` | Movies of one director |
| `GET /api/movies?status=playing` | Now Playing (`playing`) or Coming Soon (`soon`) |
| `GET /api/movies?receivedOscar=true` | Oscar-winning movies (the same query the website logs in the console) |
| `GET /api/movies?q=space` | Search in title and description |
| `GET /api/movie-actors?movieId=1` | Cast of one movie |
| `GET /api/movie-actors?actorId=2` | Movies of one actor |
| `GET /api/reviews?movieId=1` | Reviews of one movie |

### 8.5 Examples

**Add a genre:** `POST /api/genres`

```json
{
  "genreName": "Science Fiction",
  "description": "Stories about imagined science and technology."
}
```

**Add a movie:** `POST /api/movies`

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

**Add a cast member:** `POST /api/movie-actors`

```json
{
  "movieId": 1,
  "actorId": 1,
  "characterName": "Cooper"
}
```

**Add a review:** `POST /api/reviews`

```json
{
  "movieId": 1,
  "reviewerName": "Alex",
  "rating": 5,
  "comment": "A memorable science-fiction film.",
  "reviewDate": "2026-12-10"
}
```

**Edit only some fields:** `PATCH /api/movies/1`

```json
{
  "rating": 9.1,
  "receivedOscar": true
}
```

**Delete a movie:** `DELETE /api/movies/1`

```json
{
  "message": "Movie deleted successfully",
  "data": { "id": 1, "title": "Interstellar" },
  "cascadeDeleted": { "movieActors": 2, "reviews": 1 }
}
```

Do **not** send an ID in the body; the server assigns it. Add data in this order: genres and directors, then actors, then movies, then movie-actors and reviews.

### 8.6 Response codes and errors

| Code | Meaning |
|---|---|
| `200` | Request worked |
| `201` | Record created |
| `400` | Validation failed, wrong ID format, bad JSON, or account error |
| `401` | Token missing, invalid or expired |
| `404` | Record or route not found |
| `409` | Duplicate cast member, or record still in use |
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

Other examples:

| Situation | Status | Response |
|---|---|---|
| No token | `401` | `{ "message": "Please sign up or log in to access this resource." }` |
| Bad or expired token | `401` | `{ "message": "Your login is invalid or has expired. Please log in again." }` |
| Missing linked record | `400` | `{ "error": "genreId 99 does not exist in \"genres\"." }` |
| Record not found | `404` | `{ "error": "Movie 99 not found." }` |
| Actor already in cast | `409` | `{ "error": "This actor is already in the cast of this movie." }` |
| Genre still used | `409` | `{ "error": "Cannot delete genre 1: it is still used by 3 record(s) in \"movies\"." }` |

---

## 9. How the Website and the API Work Together

Both apps use the same Firestore project, the same collection names, the same numeric IDs and the same counters.

### 9.1 Example: create in Postman, see it on the website

1. Open the website in a browser and sign in.
2. In Postman, log in, then send `POST /api/genres` with a new genre.
3. On the website, open **Database → Genres**. The new genre is already in the table, because the page listens to Firestore in real time.
4. Now add a genre on the website and send `GET /api/genres` in Postman. The new genre is in the response.

### 9.2 Comparison

| Topic | Website | REST API |
|---|---|---|
| Technology | React + Firebase client SDK | Express + Firebase Admin SDK |
| Talks to Firestore | Directly from the browser | Through the server |
| Who can read | **Everyone** (public read rule) | **Signed-in users only** (token required, even for GET) |
| Who can write | Signed-in users (enforced by `firestore.rules`) | Users with a valid Bearer token (enforced by `authMiddleware.js`) |
| Sign-in methods | Email/Password and Google | Email/Password |
| ID generation | `counters/<collection>` in a transaction | `counters/<collection>` in a transaction (same method) |
| Reference checks | In `services/firestore.js` and in security rules | In `utils/firestoreService.js` |
| Delete rules | Cascade movies, block genre / director / actor | Same |
| Data checks | Form validation + security rules | `utils/schemas.js` |
| Live updates | Yes (`onSnapshot`) | No (each request returns the current data) |
| Movie join (genre, director, cast, reviews) | Built in the browser | `GET /api/movies/:id/details` |

### 9.3 Matching actions

| Task | Website | API |
|---|---|---|
| Browse movies | Home → All Movies | `GET /api/movies` |
| Search | Search box | `GET /api/movies?q=text` |
| Oscar winners | Oscar Winners tab | `GET /api/movies?receivedOscar=true` |
| Movie with cast and reviews | Click a poster | `GET /api/movies/:id/details` |
| Add a movie | + Add Movie | `POST /api/movies` |
| Edit a movie | Edit Movie in the movie window | `PUT` or `PATCH /api/movies/:id` |
| Delete a movie | Delete movie in the movie window | `DELETE /api/movies/:id` |
| Add cast | Cast section in the movie form | `POST /api/movie-actors` |
| Add a review | Reviews tab | `POST /api/reviews` |

---

## 10. Security

### 10.1 Website: Firestore security rules (`firestore.rules`)

| Rule | Details |
|---|---|
| **Read** | Public for all collections (that is what lets viewers browse without signing in) |
| **Write** | Only signed-in users |
| **ID check** | The ID field must be a whole number equal to the document ID (`movies/5` has `movieId: 5`) |
| **Type checks** | For example `title` must be a non-empty string, `releaseYear` an integer, `receivedOscar` a boolean |
| **Reference checks** | `genreId`, `directorId`, `movieId` and `actorId` must point to documents that exist |
| **Review rating** | Whole number from 1 to 5, and `reviewDate` must be a timestamp |
| **Counters** | Writes only by signed-in users, and `lastId` must be an integer |

Remember to **publish** the rules in the Firebase Console after changing the file, otherwise the website shows *"Unable to load data. Publish the new firestore.rules."*

### 10.2 REST API

- Every data route passes through `authMiddleware.js`, which verifies the Firebase ID token with `getAuth().verifyIdToken()`.
- The Admin SDK **bypasses** Firestore rules, so `schemas.js` and `firestoreService.js` repeat the same checks (types, ranges, references, delete rules).
- `cors()` is enabled so browsers may call the API.
- Error responses for invalid tokens may include debugging fields (`reason`, `detail`, `tokenInfo`). Remove them before a public deployment.

### 10.3 Keep these private

| Item | Why |
|---|---|
| `credentials/serviceAccountKey.json` | Full admin access to the Firebase project |
| `.env` | Contains the API key used by the server |
| `idToken` and `refreshToken` | Anyone holding a token can act as that user |

Both are listed in `.gitignore`. If a key was ever pushed to GitHub, delete it in **Firebase Console → Project settings → Service accounts** and generate a new one.

The Firebase web config in `src/configuration/config.jsx` (API key, project ID) is designed to be public in browser apps. What protects the data is the Firestore rules, so keep them published and correct.

---

## 11. Testing Guide

### 11.1 REST API (Postman)

1. Import `postman/IM101_Movie_API.postman_collection.json`.
2. Create an environment with a `BearerToken` variable and select it.
3. Register and log in, and make sure `BearerToken` is filled (see Section 8.2).
4. Run the whole collection: right-click it, choose **Run collection**, then **Run**. The collection creates its own test data and deletes it at the end.

The collection checks success cases and these error cases:

| Test | Expected |
|---|---|
| Movie without a title | `400` |
| Movie with the wrong data type | `400` |
| Movie with a genre that does not exist | `400` |
| Movie with a director that does not exist | `400` |
| Review rating above 5 | `400` |
| Review for a movie that does not exist | `400` |
| Same actor twice in one movie | `409` |
| Get a movie that does not exist | `404` |
| Get a movie with an invalid ID | `400` |
| Delete a genre, director or actor that is still used | `409` |
| Delete a movie (also removes its cast and reviews) | `200`, then `404` on the next GET |

### 11.2 Website (manual checklist)

| # | Test | Expected result |
|---|---|---|
| 1 | Open the site without signing in | Viewer banner appears; no Add Movie or Database buttons |
| 2 | Search for a title, genre, actor and director | Matching movies appear with the reason for the match |
| 3 | Open a movie | Details, cast and reviews show |
| 4 | Sign in with a wrong password | "Wrong email or password." |
| 5 | Sign in correctly | Your name appears; Add Movie and Database appear |
| 6 | Add a movie with a cast | The movie appears on the shelf with the next numeric ID |
| 7 | Edit the movie | Changes show immediately |
| 8 | Try to delete a genre used by a movie | Blocked with an explanation |
| 9 | Delete the movie | Its cast and reviews are removed too |
| 10 | Log out | Back to viewer mode |

### 11.3 Cross-check (website and API)

1. Add a record in Postman, then confirm it on the website.
2. Edit it on the website, then `GET` it in Postman and confirm the change.
3. Delete it in Postman, then confirm it disappears from the website.

---

## 12. Troubleshooting

### Website

| Problem | Fix |
|---|---|
| "Unable to load data. Publish the new firestore.rules" | Publish `firestore.rules` in Firebase Console → Firestore → Rules |
| Banner about old midterm movies | Database → **Setup / Update Database** |
| Can't sign in with Google | Enable **Google** in Authentication → Sign-in method |
| Trailer upload fails | Video must be under 50 MB and Storage must be enabled |
| Blank page after `npm run dev` | Run `npm install` first and check the browser console |

### REST API

| Problem | Fix |
|---|---|
| `ECONNREFUSED 127.0.0.1:3000` in Postman | The server isn't running. Run `npm start` and keep the terminal open |
| `Cannot find module '../configuration/firebaseAdmin'` | The file is missing from the `configuration` folder |
| `admin.auth is not a function` | Code uses the old Firebase Admin style. Use `getAuth()` from `firebase-admin/auth` (v14) |
| `Invalid protocol: post http:` | The word `POST` was typed in the URL box |
| `INVALID_LOGIN_CREDENTIALS` | Wrong credentials, or register the account first |
| `401` on every request | Token expired, has quotes or `Bearer` in it, or the wrong variable is used. Log in again |
| Server prints a different project than `my-midterm-req` | The service account key is from the wrong project |
| `FIREBASE_API_KEY is missing from .env` | Create the `.env` file in the project root |
| `EADDRINUSE` | Port 3000 is in use. Close the other program or change `PORT` |
| `400 ... does not exist in ...` | Create the linked genre, director, movie or actor first |

---

## 13. Known Differences and Limitations

These are honest notes about how the two apps differ, useful for a defense or a demo.

1. **Read access differs.** The website lets anyone read data. The API requires a token even for GET requests.
2. **Google sign-in is website-only.** Google accounts have no password, so they cannot use `POST /api/auth/login`.
3. **No token refresh endpoint.** The API doesn't expose one, so log in again when the token expires (about 1 hour).
4. **Slightly different limits.** The API accepts `birthyear` from 1800, while the website form allows from 1850. The website requires `reviewDate` on reviews, while the API fills in the current time if it's missing.
5. **No bulk endpoints.** Records are added one at a time through the API. The website's **Setup / Update Database** tool is the bulk loader.
6. **No pagination.** `GET /api/{resource}` returns every record.
7. **Debug fields in 401 responses.** The auth middleware adds `reason`, `detail` and `tokenInfo` to help with debugging. Remove them for production.
8. **Local only.** The API runs on `localhost:3000`; deploying it needs a host and an environment-based configuration for credentials.

---

**Prepared by:** Minas, Rosselon Jr. L  
**III-BSIT**
