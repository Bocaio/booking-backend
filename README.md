# Meeting Room Booking API

The backend of a full stack meeting room booking app. I built it to learn how **role-based access control (RBAC)** works end to end: roles and permissions stored in the database, checked on the server, and editable by an admin while the app is running.

**[Live demo](https://booking-jade-two.vercel.app/)** · **[Frontend repo](https://github.com/Bocaio/booking-frontend)**

To try it, open the demo and pick a user. There is no password. Sign in as an Administrator, an Owner and a User to see how the app changes for each role. The demo server may be asleep, so the first load can take a while.

**Stack:** Node.js 22+, TypeScript, Express 5, MySQL 8 (Kysely), Redis, JWT, Zod

---

## Access Control

A role is a set of permissions, and every user has one role. The code checks **permissions**, not role names, so an admin can change what a role is allowed to do without a code change.

```
users >── roles ──< role_permissions >── permissions
```

### Default roles

| Permission           | What it allows                        | Admin | Owner | User |
| -------------------- | ------------------------------------- | :---: | :---: | :--: |
| `booking.view`       | View all bookings                     |  Yes  |  Yes  | Yes  |
| `booking.create`     | Create a booking                      |  Yes  |  Yes  | Yes  |
| `booking.delete.own` | Delete your own bookings              |  Yes  |  Yes  | Yes  |
| `booking.delete.any` | Delete anyone's booking               |  Yes  |  Yes  |      |
| `summary.view`       | View the usage summary                |  Yes  |  Yes  |      |
| `user.view`          | View all users                        |  Yes  |  Yes  |      |
| `role.view`          | View the list of permissions          |  Yes  |  Yes  |      |
| `user.create`        | Create a user                         |  Yes  |       |      |
| `user.delete`        | Delete a user                         |  Yes  |       |      |
| `user.update_role`   | Change a user's role                  |  Yes  |       |      |
| `role.mutate`        | View roles and edit their permissions |  Yes  |       |      |

### How a request is checked

1. **`authMiddleware`** verifies the JWT in the `accessToken` cookie. If it is missing or invalid, the answer is `401`.
2. **`permissionMiddleware`** loads the user's current permissions from MySQL.
3. **`requirePermission("<code>")`** answers `403` if the permission is missing.
4. **Ownership** is checked in the service. Deleting a booking needs `booking.delete.any`, or `booking.delete.own` on your own booking.

Permissions are loaded on every request and are not stored in the token, so a change applies to the user's next request without a new login.

The admin role is locked: its permissions can't be edited, so an admin can't remove their own access by mistake. Users also can't delete themselves.

---

## Booking Rules

**Creating a booking**

- It must start before it ends, and it can't start in the past (`400`).
- It can't be longer than 6 hours (`400`).
- It can't overlap another booking (`409`). Back-to-back bookings are allowed: one can start at 11:00 when another ends at 11:00.

**Deleting a booking**

- A booking that is in progress or already finished can't be deleted by anyone, including admins (`409`).

Deleting a user also deletes their bookings.

---

## API

All bodies are JSON. Local base URL: `http://localhost:8000`.

### Auth

| Method | Path                  | Description                                          |
| ------ | --------------------- | ---------------------------------------------------- |
| GET    | `/auth/login/roster`  | List the users you can sign in as                    |
| POST   | `/auth/login`         | Sign in with `{ id }` and set the auth cookies       |
| POST   | `/auth/login/refresh` | Replace both tokens, using the refresh token cookie  |
| POST   | `/auth/logout`        | Revoke the refresh token and clear the cookies       |
| GET    | `/auth/me`            | The signed-in user                                   |

The access token lasts 15 minutes and the refresh token 7 days. Both are JWTs in `httpOnly` cookies. Refresh tokens are also kept in Redis, so they can be revoked, and each one works only once.

### Protected endpoints

| Method | Path                     | Permission                                   | Body or query                |
| ------ | ------------------------ | -------------------------------------------- | ---------------------------- |
| GET    | `/booking`               | `booking.view`                               | `?page=1&limit=20`           |
| POST   | `/booking`               | `booking.create`                             | `{ startTime, endTime }`     |
| DELETE | `/booking`               | `booking.delete.own` or `booking.delete.any` | `{ id }`                     |
| GET    | `/summary`               | `summary.view`                               |                              |
| GET    | `/user`                  | `user.view`                                  |                              |
| POST   | `/user`                  | `user.create`                                | `{ name, roleId }`           |
| DELETE | `/user`                  | `user.delete`                                | `{ id }`                     |
| PUT    | `/user/role`             | `user.update_role`                           | `{ userId, roleId }`         |
| GET    | `/permission`            | `role.view`                                  |                              |
| GET    | `/role`                  | `role.mutate`                                |                              |
| GET    | `/role/with-permissions` | `role.mutate`                                |                              |
| POST   | `/role/permission`       | `role.mutate`                                | `{ roleId, permissionId }`   |
| DELETE | `/role/permission`       | `role.mutate`                                | `{ roleId, permissionId }`   |

Times are ISO 8601 with an offset, for example `2026-08-01T09:00:00+07:00`, and are stored in UTC.

`GET /health` answers `200` when the server is up.

### Response format

```json
{ "success": true, "data": {}, "message": "optional" }
```

```json
{
  "success": false,
  "message": "Time slot conflicts with an existing booking",
  "error": { "code": "BAD_REQUEST" }
}
```

Use the HTTP status and `message` to tell errors apart. Broken business rules, including `403` and `409`, all use the code `BAD_REQUEST`. Validation errors use `VALIDATION_ERROR` and add `fieldErrors`, a list of `{ field, message }`.

---

## Architecture

```
routes → middlewares → controllers → services → repositories → MySQL / Redis
```

| Folder                     | What it does                                                  |
| -------------------------- | ------------------------------------------------------------- |
| `src/routes`               | Endpoints, with their validation and permission checks        |
| `src/middlewares`          | JWT check, permission check, global error handler             |
| `src/controller`           | Reads the request, calls a service, sends the response        |
| `src/service`              | Business rules: overlaps, ownership, role checks              |
| `src/repository`           | MySQL queries (Kysely) and the Redis refresh token store      |
| `src/dependency-injection` | Creates and connects repositories, services and controllers   |
| `src/validation`           | Zod schemas for request bodies and queries                    |
| `src/database/migrations`  | Tables, plus the default roles, permissions and demo users    |

---

## Run It Locally

You need **Node.js 22+**, **Redis**, and a **MySQL 8** server with TLS (I use Aiven).

**1. Install the packages**

```bash
npm install
```

**2. Create `.env`**

```
NODE_ENV=development
PORT=8000
JWT_SECRET_KEY=<long random string>
CORS_ORIGIN=http://localhost:3000

DB_HOST=<host>
DB_PORT=<port>
DB_USER=<user>
DB_PASSWORD=<password>
DB_NAME=<database>
DB_CA_CERT="-----BEGIN CERTIFICATE-----
...
-----END CERTIFICATE-----"

REDIS_URL=
```

- `DB_CA_CERT` is your MySQL server's CA certificate. Keep the double quotes, because it covers several lines.
- Leave `REDIS_URL` empty to use Redis on `localhost:6379`.
- `CORS_ORIGIN` is the frontend's address. Separate several with commas.
- Don't use `NODE_ENV=production` locally: the cookies would then need HTTPS.

**3. Create the tables and demo users**

```bash
npm run migrate:latest
```

**4. Start the server**

```bash
npm run dev
```

### Scripts

| Script                             | Description                         |
| ---------------------------------- | ----------------------------------- |
| `npm run dev`                      | Start with hot reload               |
| `npm run build`                    | Compile TypeScript to `dist/`       |
| `npm start`                        | Run the compiled server             |
| `npm run migrate:latest`           | Apply all pending migrations        |
| `npm run migrate:down`             | Roll back the last migration        |
| `npm run migrate:create -- <name>` | Create a new migration file         |

---

## Known Limits

- **Sign-in has no password.** You pick a user from a list, because this project is about access control (what you can do), not authentication (who you are).
- **The overlap check and the insert are two separate steps.** Two requests at the same moment could both book the same slot. A lock or a transaction would close that gap.
