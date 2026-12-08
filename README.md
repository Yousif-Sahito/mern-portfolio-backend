# MERN Portfolio Backend

Node.js API service for a personal portfolio and project showcase. The source is organized into server, route, controller, model, middleware, and real-time modules.

## Stack

- Node.js and Express
- MongoDB through Mongoose
- JWT authentication and bcryptjs
- Multer-based file handling with Cloudinary integration packages
- Nodemailer and Socket.IO

## Requirements

- Node.js and npm
- MongoDB connection for the environment
- Any mail, upload, and authentication settings required by the configured features

## Run locally

```sh
npm install
npm run dev
```

For the production start script, use `npm start`. The repository also provides `npm run seed:admin` for its admin seed script. Configure a local environment file from the provided template and keep all credentials out of Git.

## Project structure

- `src/routes/` — API routes
- `src/controllers/` — request handlers
- `src/models/` — Mongoose models
- `src/middleware/` — request middleware
- `src/socket/` — Socket.IO integration

The companion client is [mern-portfolio-frontend](https://github.com/Yousif-Sahito/mern-portfolio-frontend). Review the API and deployment configuration before exposing the service publicly.
