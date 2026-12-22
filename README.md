# Code Lumina API

## Summary

Code Lumina is an AI-assisted security auditor for Node.js code. This repository contains the backend REST API. It sends submitted code to Llama 3.3 70B (hosted on Groq), returns the vulnerabilities found with a rating and suggested fixes, and measures how accurate the model is against labelled samples.

## Who it is for

| Who | Why they would use it |
| --- | --- |
| Node.js developers | Get a quick security check on a snippet, with suggested fixes, before code review or release |
| Students and new developers | Learn to recognise common vulnerabilities, such as SQL injection and XSS, in their own code |
| Security researchers | Measure how reliably an LLM detects vulnerabilities, using labelled samples and standard metrics |
| Project administrators | Manage users, verify reviews and monitor results in one place |

Code Lumina supports manual review and dedicated security tools; it does not replace them. The model can miss real issues or report false ones. Submitted code is sent to Groq for analysis, so do not submit secrets or code you are not allowed to share.

## Features

- **AI security audits:** reports vulnerabilities, a security rating and suggestions for each snippet.
- **Accuracy metrics:** each submission is labelled `Safe` or `Vulnerable`, and the API calculates accuracy, precision, recall and F1 score from the results.
- **Review history:** search, filter, sort and paginate past audits. Resubmitting the same code is tracked as a new iteration.
- **Accounts:** email OTP verification, JWT access and refresh tokens, and `user` and `superAdmin` roles.
- **Administration:** approve, block and delete users, verify reviews, and manage the FAQ, About, Terms and Privacy content.

## Tech stack

| Area | Technology |
| --- | --- |
| Runtime | Node.js, TypeScript |
| Framework | Express 5 |
| Database | MongoDB with Mongoose |
| AI | Groq SDK, `llama-3.3-70b-versatile` |
| Validation | Zod |
| Images | Multer, Cloudinary |
| Email | Nodemailer (Gmail) |
| Hosting | Vercel |

## Getting started

### Prerequisites

- Node.js 20.19 or later
- Yarn
- A MongoDB database
- A [Groq](https://console.groq.com) API key
- A Gmail account with an app password, for OTP and contact emails
- A Cloudinary account, for profile images

### Installation

```bash
git clone https://github.com/Rayhan108/Code-Lumina.git
cd Code-Lumina
yarn install
```

Create a `.env` file in the project root:

```env
NODE_ENV=development
PORT=5000
DATABASE_URL=mongodb://localhost:27017/code-lumina

# Authentication
BCRYPT_SALT_ROUNDS=12
JWT_ACCESS_SECRET=replace-with-a-long-random-string
JWT_REFRESH_SECRET=replace-with-a-different-random-string
JWT_ACCESS_EXPIRES_IN=1d
JWT_REFRESH_EXPIRES_IN=365d

# AI
GROQ_API_KEY=

# Email
SMTP_USER=you@gmail.com
SMTP_FROM=<you@gmail.com>
APP_PASSWARD=

# Cloudinary
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEYS=
CLOUDINARY_SECRET_KEYS=
```

Copy the variable names exactly as shown, including the spelling of `APP_PASSWARD`.

Start the development server:

```bash
yarn dev
```

With the settings above, the API is available at `http://localhost:5000/api/v1`. Opening `http://localhost:5000` should show `Server is Running...`.

If you call the API from a browser app, its origin must be in the CORS list in `src/app.ts`. Common localhost ports are already included.

### Scripts

| Command | Description |
| --- | --- |
| `yarn dev` | Start the server and reload on changes (does not type-check) |
| `yarn tsc --noEmit` | Type-check the project |
| `yarn build` | Compile to `dist/` |
| `yarn start:prod` | Run the compiled build |

## API reference

All paths are relative to `/api/v1`. For protected routes, send `Authorization: Bearer <accessToken>` or use the `accessToken` cookie set at login. "User" routes are also open to super admins.

### Authentication: `/auth`

| Method | Path | Access | Description |
| --- | --- | --- | --- |
| POST | `/register` | Public | Create an account and email an OTP |
| POST | `/regOtpVerify` | Public | Verify the registration OTP and sign in |
| POST | `/resendOtp` | Public | Send a new registration OTP |
| POST | `/login` | Public | Sign in |
| POST | `/admin/login` | Public | Sign in to the admin dashboard |
| POST | `/refresh-token` | Public | Exchange a refresh token for a new access token |
| POST | `/forgotPass` | Public | Email a password reset OTP |
| POST | `/verifyOtp` | Public | Verify a password reset OTP |
| POST | `/resetPass` | Public | Set a new password |
| POST | `/changePassword` | User | Change the current password |
| POST | `/logout` | User | Clear the auth cookies |

OTPs expire after one minute.

### Code reviews: `/review`

| Method | Path | Access | Description |
| --- | --- | --- | --- |
| POST | `/code` | User | Audit a code snippet |
| GET | `/my-history` | User | List your own reviews |
| GET | `/:id` | User | Get one review |
| GET | `/analytics` | Public | Get model accuracy metrics |
| GET | `/all-reviews` | Super admin | List all reviews |
| PATCH | `/verify/:id` | Super admin | Mark a review as verified |

### Users: `/user`

| Method | Path | Access | Description |
| --- | --- | --- | --- |
| GET | `/my-profile` | User | Get your profile |
| PATCH | `/edit-profile` | User | Update your profile and image |
| DELETE | `/delete-profile` | User | Delete your account |
| GET | `/all` | User | List users |
| GET | `/single/:id` | Public | Get a user's profile |
| PATCH | `/approve/:id` | Super admin | Approve a pending user |
| PATCH | `/block-user/:id` | Super admin | Set a user's status |
| DELETE | `/delete-user/:id` | Super admin | Delete a user |

`/auth/register` and `/user/edit-profile` accept `multipart/form-data`: put the JSON payload, as a string, in a field named `body`, and the optional picture in `image`.

### Content and contact

| Method | Path | Access | Description |
| --- | --- | --- | --- |
| GET | `/faq/allFaq` | Public | List FAQs |
| GET | `/faq/single-faq/:id` | Public | Get one FAQ |
| POST | `/faq/create-faq` | Super admin | Create an FAQ |
| PATCH | `/faq/update-faq/:id` | Public | Update an FAQ |
| DELETE | `/faq/delete-faq/:id` | Public | Delete an FAQ |
| GET | `/about/retrive`, `/terms/retrive`, `/privacy/retrive` | Public | Get page content |
| POST | `/about/create-or-update`, `/terms/create-or-update`, `/privacy/create-or-update` | Super admin | Create or update page content |
| POST | `/contact/send-message` | User | Email a message to the site owner |

### Query parameters

The review, user and FAQ lists accept `search`, `sort` (for example `-createdAt`), `page` and `limit` (default 10). Review lists also accept `fields` to choose which fields are returned. `/review/my-history` can be filtered by `isVerified`, `classification` and `severity`.

### Example: audit a snippet

```bash
curl -X POST http://localhost:5000/api/v1/review/code \
  -H "Authorization: Bearer <accessToken>" \
  -H "Content-Type: application/json" \
  -d '{
    "code": "app.get(\"/user\", (req, res) => db.query(\"SELECT * FROM users WHERE id = \" + req.query.id))",
    "groundTruth": "Vulnerable"
  }'
```

`groundTruth` is required and must be `Safe` or `Vulnerable`. An illustrative response, shortened (the fields inside each vulnerability can vary because the model writes them):

```json
{
  "success": true,
  "message": "Audit Success!",
  "statusCode": 200,
  "data": {
    "modelName": "Llama-3.3-70b (Groq)",
    "analysis": {
      "vulnerabilities": [
        { "type": "SQL Injection", "severity": "Critical", "description": "..." }
      ],
      "rating": 2,
      "suggestions": ["Use parameterized queries"]
    },
    "groundTruth": "Vulnerable",
    "classification": "TP",
    "iteration": 1,
    "isVerified": false
  }
}
```

Errors return `success: false` with a `message` and an `errorSources` array.

## How accuracy is measured

Each audit is classified by comparing the submitted label with whether the model reported any vulnerabilities:

| Label | Vulnerabilities reported | None reported |
| --- | --- | --- |
| `Vulnerable` | True positive (TP) | False negative (FN) |
| `Safe` | False positive (FP) | True negative (TN) |

`GET /review/analytics` returns these counts and the metrics calculated from them, across all users' submissions.

## Challenges and solutions

| Challenge | How it is handled |
| --- | --- |
| **False alarms:** a model asked to find problems may flag safe code | The prompt asks only for realistically exploitable issues, and for an empty list and a rating of 10 when code is secure |
| **Inconsistent output:** AI responses can vary in format or leave fields out | Groq's JSON mode is used, and missing fields get default values before saving |
| **Repeatability:** the same code can get different answers | Temperature is set to 0 to reduce variation, and repeat submissions are numbered so runs can be compared |
| **Proving accuracy:** an AI answer alone does not show whether it is right | Every submission carries a known label, which gives a confusion matrix and accuracy, precision, recall and F1 score |
| **Separate frontend and API domains:** browsers restrict cross-site cookies | Production cookies use `Secure` and `SameSite=None`, with an explicit list of allowed origins |

### Current limitations

- Audits are designed for Node.js code, one snippet at a time.
- The format of the model's response is not strictly validated, and a missing rating is saved as 10.
- There is no automated test suite yet.

## Project structure

```text
src/
├── server.ts          # Database connection and startup
├── app.ts             # Express setup, CORS and middleware
└── app/
    ├── builder/       # Search, filter, sort and pagination helper
    ├── config/        # Environment variables and Groq client
    ├── errors/        # Error class and error formatters
    ├── middleware/    # Auth, validation, uploads, error handling
    ├── modules/       # Features, one folder each
    ├── routes/        # Mounts module routes under /api/v1
    └── utils/         # Response, email and Cloudinary helpers
```

## Deployment

`vercel.json` is set up for Vercel and routes all requests to `src/server.ts`. Add the environment variables above to the Vercel project, set `NODE_ENV=production` so auth cookies are marked secure, and add your frontend's URL to the CORS list in `src/app.ts`.

## License

MIT
