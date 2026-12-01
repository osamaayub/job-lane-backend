# Job Lane API

REST API for **Job Lane** (also called HubHive), a full-stack job portal. Applicants sign up with an avatar and resume, browse and save jobs, and apply. Admins manage every user, job and application. Built with **Node.js, Express and MongoDB**, with files stored on **Cloudinary**, and deployed as a serverless function on **Vercel**.

![Node.js](https://img.shields.io/badge/Node.js-24-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_7-47A248?style=flat-square&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=flat-square&logo=jsonwebtokens)
![Cloudinary](https://img.shields.io/badge/Files-Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?style=flat-square&logo=vercel)

**Base URL:** `https://job-lane-backend.vercel.app/api/v1`
**Frontend:** [Job-lane-frontend](https://github.com/osamaayub/Job-lane-frontend) · **Full project:** [JobLane](https://github.com/osamaayub/JobLane)

---

## Features

- **JWT authentication.** Tokens are signed with `JWT_SECRET`, valid for 5 days, and sent as `Authorization: Bearer <token>`.
- **Role-based access.** Two roles, `applicant` and `admin`. Admin routes are guarded by an `authorizationRoles("admin")` middleware.
- **Password security.** Passwords are hashed with bcrypt (`bcryptjs`, 10 salt rounds) before they are stored.
- **File uploads.** Avatars, resumes and company logos are received with multer (10 MB limit; JPEG, PNG or PDF only) and stored on Cloudinary.
- **Job board.** Public job listing and detail endpoints, plus saved jobs for signed-in users.
- **Applications.** Applicants apply to a job and track status (`pending`, `accepted`, `rejected`). Admins review and update them.
- **Admin console API.** Full CRUD over users, jobs and applications.
- **Serverless-ready.** The Express app is exported for Vercel and still runs as a normal server locally.

## Architecture

```mermaid
flowchart LR
  C[React client] -->|JSON + Bearer token| V[Vercel function<br/>api/server.js]
  V --> R[Routes]
  R --> M[Middleware<br/>isAuthenticated, authorizationRoles, multer]
  M --> CT[Controllers]
  CT --> DB[(MongoDB<br/>Mongoose)]
  CT --> CL[Cloudinary]
```

### Data model

| Model | Key fields |
| --- | --- |
| `User` | name, email, hashed password, avatar, resume, role (`applicant` or `admin`), saved jobs, applied jobs |
| `Job` | title, description, company name and logo, location, skills required, category, salary, experience, employment type (`full-time`, `part-time`, `contract`, `internship`), status (`active` or `closed`) |
| `Application` | job, applicant, applicant's resume, status (`pending`, `accepted`, `rejected`) |

## API reference

All routes are prefixed with `/api/v1`. 🔒 needs a valid token, 👑 needs the `admin` role.

### Auth and profile

| Method | Route | Description |
| --- | --- | --- |
| POST | `/register` | Create an account. `multipart/form-data` with `avatar` and `resume` files |
| POST | `/login` | Sign in and receive a JWT |
| GET | `/isLogin` 🔒 | Check whether the token is valid |
| GET | `/me` 🔒 | Current user's profile |
| PUT | `/changePassword` 🔒 | Change password |
| PUT | `/updateProfile` 🔒 | Update profile, optionally with `newAvatar` and `newResume` files |
| DELETE | `/deleteAccount` 🔒 | Delete the account |

### Jobs

| Method | Route | Description |
| --- | --- | --- |
| GET | `/jobs` | List all jobs |
| GET | `/job/:id` | Job details |
| POST | `/create/job` 🔒 | Create a job with a `companyLogo` file |
| GET | `/saveJob/:id` 🔒 | Save or unsave a job |
| GET | `/getSavedJobs` 🔒 | The user's saved jobs |

### Applications

| Method | Route | Description |
| --- | --- | --- |
| POST | `/createApplication/:id` 🔒 | Apply to job `:id` |
| GET | `/getAllApplication` 🔒 | The user's applications |
| GET | `/singleApplication/:id` 🔒 | One application |
| DELETE | `/deleteApplication/:id` 🔒 | Withdraw an application |

### Admin 👑

| Method | Route | Description |
| --- | --- | --- |
| GET | `/admin/allUsers`, `/admin/allJobs`, `/admin/allApp` | List users, jobs or applications |
| GET, PUT, DELETE | `/admin/getUser/:id`, `/admin/updateUser/:id`, `/admin/deleteUser/:id` | Manage a user |
| GET, PUT, DELETE | `/admin/getJob/:id`, `/admin/updateJob/:id`, `/admin/deleteJob/:id` | Manage a job (replacing a logo also removes the old one from Cloudinary) |
| GET, PUT, DELETE | `/admin/getApplication/:id`, `/admin/updateApplication/:id`, `/admin/deleteApplication/:id` | Review and update applications |

**Example**

```bash
curl -X POST https://job-lane-backend.vercel.app/api/v1/login \
  -H "Content-Type: application/json" \
  -d '{"email":"you@example.com","password":"your-password"}'

curl https://job-lane-backend.vercel.app/api/v1/me \
  -H "Authorization: Bearer <token>"
```

## Getting started

**Requirements:** Node.js 20 or newer, a MongoDB database (local or Atlas) and a Cloudinary account.

```bash
git clone https://github.com/osamaayub/job-lane-backend.git
cd job-lane-backend
npm install
```

Create `config/config.env`, which is the file `api/server.js` loads:

```dotenv
MONGO_URI=mongodb+srv://USER:PASSWORD@cluster.mongodb.net/joblane
JWT_SECRET=a-long-random-string
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
PORT=5000
```

Run it:

```bash
npm run dev     # with nodemon
npm start       # plain node
```

The API listens on `http://localhost:5000`. `GET /` returns `"I am working"` as a health check.

## Project structure

```
api/server.js        App setup, middleware, routes; exported for Vercel
config/database.js   MongoDB connection
controllers/         User, Job, Application and Admin handlers
middlewares/         JWT auth, role checks, error handler
models/              User, Job and Application schemas
routes/              Route definitions
utils/               Password hashing helpers, multer upload config
vercel.json          Serverless build and rewrites
```

## Deployment

The API runs on Vercel through `vercel.json`, which builds `api/server.js` with `@vercel/node` and rewrites every path to it. Set the same environment variables in the Vercel project settings. Uploads are written to the OS temp folder before going to Cloudinary, because `/tmp` is the only writable path in a serverless function.

## Roadmap

- [ ] Add a test suite (Jest and Supertest) and a GitHub Actions workflow
- [ ] Exclude the password hash from user responses (`select: false` on the schema)
- [ ] Validate request bodies (for example with zod or express-validator)
- [ ] Add pagination and search query parameters to `GET /jobs`
- [ ] Restrict CORS to the frontend's domain instead of `*`
- [ ] Rate-limit `/login` and `/register`
- [ ] Use `POST` for the save-job toggle instead of `GET`

## Author

**Osama Ayub**, Full-Stack Software Engineer

[Portfolio](https://osamaayubdev.vercel.app) · [GitHub](https://github.com/osamaayub) · [LinkedIn](https://www.linkedin.com/in/osama-ayub/)
