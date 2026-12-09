
# Tweezak — Full-Stack Social Media Platform

### Connect. Share. Engage.

**A full-stack social networking application built with Next.js, React, Express and MongoDB.**

Tweezak brings together user authentication, personalised feeds, social interactions and profile management in a single application.

Built around a custom Express server, server-rendered Next.js pages, REST APIs and MongoDB persistence.

---

## ✨ Features

| Area | Capabilities |
|---|---|
| **Authentication** | Registration, login, JWT-based sessions and password hashing |
| **Social Feed** | Personalised posts, pagination and infinite scrolling |
| **Posts** | Create and delete posts, add images and share locations |
| **Engagement** | Like and unlike posts, comment and manage comments |
| **Profiles** | User profiles, biographies, profile pictures and social links |
| **Connections** | Follow and unfollow users; view followers and following |
| **Discovery** | Search for users by name |
| **Account Management** | Edit profile information and change passwords |

## 🏗️ Architecture

```mermaid
flowchart TD
    U[Browser] --> N[Next.js / React]
    N --> E[Express REST API]
    E --> A[JWT Authentication]
    E --> P[Posts & Comments]
    E --> F[Profiles & Connections]
    E --> S[User Search]
    A --> M[(MongoDB)]
    P --> M
    F --> M
    S --> M
    N --> C[Cloudinary Image Uploads]
```

The application uses a custom Node.js server to serve Next.js and mount Express API routes within the same application process.

### Engineering Highlights

- **Full-stack integration** — React components, server-rendered pages and REST endpoints.
- **Authentication** — JWT verification middleware, bcrypt password hashing and authenticated API routes.
- **Social graph** — MongoDB models representing follower and following relationships.
- **Feed retrieval** — Paginated database queries with an infinite-scroll interface.
- **Content management** — Post creation, image attachments, likes and nested comment data.
- **Media integration** — Cloudinary uploads for profile pictures and post images.
- **Responsive interface** — Semantic UI components, profile navigation and loading states.

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 10, React 16 |
| Backend | Node.js, Express |
| Language | JavaScript |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt |
| Image Hosting | Cloudinary |
| UI | Semantic UI React |
| HTTP Client | Axios |
| Feed Pagination | React Infinite Scroll Component |

## 📂 Project Structure

```text
social-media-app-v3/
├── api/
│   ├── auth.js
│   ├── posts.js
│   ├── profile.js
│   ├── search.js
│   └── signup.js
├── components/
│   ├── Common/
│   ├── Layout/
│   ├── Post/
│   └── Profile/
├── middleware/
│   └── authMiddleware.js
├── models/
│   ├── FollowerModel.js
│   ├── PostModel.js
│   ├── ProfileModel.js
│   └── UserModel.js
├── pages/
├── public/
├── utils/
├── utilsServer/
├── next.config.js
└── server.js
```

## ⚙️ Local Development

### Prerequisites

- Node.js and npm
- MongoDB instance
- Cloudinary account for image uploads

Clone the repository:

```bash
git clone https://github.com/aravindkdev/social-media-app-v3.git
cd social-media-app-v3
npm install
```

Create `config.env` in the project root:

```dotenv
PORT=3000
MONGO_URI=your-mongodb-connection-string
jwtSecret=your-local-development-secret
```

The development script uses Nodemon, which may need to be installed separately:

```bash
npm install --no-save nodemon
npm run dev
```

Open `http://localhost:3000`.

**Media uploads:** The current Cloudinary configuration references the original project's cloud and upload preset. Update `next.config.js` and the upload utility to use your own Cloudinary configuration.

## 🔌 API Overview

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/signup` | Register an account |
| POST | `/api/auth` | Log in |
| GET | `/api/auth` | Retrieve authenticated user |
| GET | `/api/posts` | Retrieve paginated feed |
| POST | `/api/posts` | Create a post |
| DELETE | `/api/posts/:postId` | Delete a post |
| POST | `/api/posts/like/:postId` | Like a post |
| PUT | `/api/posts/unlike/:postId` | Unlike a post |
| POST | `/api/posts/comment/:postId` | Add a comment |
| GET | `/api/profile/:username` | Retrieve a user profile |
| POST | `/api/profile/follow/:userId` | Follow a user |
| PUT | `/api/profile/unfollow/:userId` | Unfollow a user |
| GET | `/api/search/:searchText` | Search for users |

Most application endpoints use JWT authentication.

## 📌 Project Status

**Portfolio project · Original implementation: 2021**

Tweezak demonstrates full-stack application development, social data modelling, authenticated API workflows and a user-facing interactive product.

The repository uses a legacy Next.js/React stack and is preserved as an engineering portfolio project rather than a maintained production social network.

Modern deployment would require dependency, configuration and compatibility updates.

---

### 👨‍💻 Author

**Aravind Kumar** — Software Engineer

[GitHub](https://github.com/aravindkdev) · [LinkedIn](https://www.linkedin.com/in/aravind-dev/) · [X / @AravindSecTech](https://x.com/AravindSecTech)
