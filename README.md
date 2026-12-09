<h1 align="center">Strecklista Backend</h1>

<p align="center">
  REST API for the "strecklista" tab and stock system, built by [Cal](https://github.com/olillin/) and [Erik Persson](https://github.com/erikpersson0884/) and is intended for Chalmers student committees that need to track purchases, balances and inventory.
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#technology">Technology</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#docker">Docker</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#api">API</a> ·
  <a href="#testing">Testing</a>
</p>

<div align="center">

[![Version][version-shield]][version-url]
[![Last Commit][last-commit-shield]][last-commit-url]
[![Repo Size][repo-size-shield]][repo-size-url]
[![Build Status][build-shield]][build-url]
[![Author1][author-shield1]][author-url1]
[![Author2][author-shield2]][author-url2]

![Node.js][tech1-shield]
![TypeScript][tech6-shield]
![Express][tech2-shield]
![Prisma][tech3-shield]
![PostgreSQL][tech4-shield]
![JWT][tech5-shield]

![Docker][tool1-shield]
![GitHub Actions][tool2-shield]

</div>

Strecklista is developed by [P.R.I.T.](https://prit.chalmers.it), a committee at
[the Software Engineering Student Division (IT)](https://chalmers.it) of
[Chalmers Student Union](https://chalmersstudentkar.se). This repository contains the backend. The frontend lives in
[erikpersson0884/strecklista](https://github.com/erikpersson0884/strecklista).

## Features

- 🔐 Login through [Gamma](https://auth.chalmers.it), with short-lived JWTs for sessions
- 👥 Group-based access, restricted to members of configured Gamma super groups
- 🛒 Record purchases per member, with multiple price tiers per item (for example internal vs. external)
- 💰 Deposits and automatic balance tracking for every member
- 📦 Item catalog with icons, visibility, favorites and purchase counts
- 📊 Stock tracking, with relative or absolute stock updates
- 🧾 Transaction history with filtering, pagination, comments and soft removal (`removed`) that keeps history intact
- 🤖 Group clients using OAuth2 client credentials and scoped permissions, for integrations such as barcode scanners (via external IDs)

## Technology

<details>
<summary>Full tech stack</summary>

<br>

| Area     | Technologies                                              |
| -------- | --------------------------------------------------------- |
| Backend  | Node.js, TypeScript, Express, express-rate-limit          |
| Data     | PostgreSQL, Prisma                                        |
| Auth     | Gamma (OAuth2), JWT, client credentials for group clients |
| Delivery | Docker, Docker Compose, GitHub Actions, Rolldown          |

</details>

## Project structure

```text
.
├── docs/
│   ├── API.md                # Full API reference
│   └── DEPLOYMENT.md         # Hosting and configuration guide
├── prisma/
│   ├── migrations/           # SQL migrations
│   ├── schema.prisma         # Prisma schema
│   └── seed.ts               # Database seed script
├── src/
│   ├── lib/                  # Env, Prisma client, Gamma client, JWT, errors, responses
│   ├── middleware/           # Auth, headers, validation middleware
│   ├── routers/              # Express routers (api, oauth2, public)
│   ├── routes/               # Route handlers
│   ├── services/             # Business logic
│   ├── util/                 # Utilities
│   └── server.ts             # Entry point
├── test/                     # Test helpers
├── docker-compose.prod.yaml  # Production stack (backend + PostgreSQL)
├── docker-compose.yaml       # Local development compose setup
├── Dockerfile                # Container build definition
├── package.json              # Scripts and dependencies
└── pnpm-lock.yaml            # Locked dependency versions
```

---

## Getting started

For production hosting, jump to [Docker](#docker) or read [DEPLOYMENT.md](docs/DEPLOYMENT.md). This section covers running the backend locally.

### Prerequisites

- [Node.js](https://nodejs.org) (`^24.19.0`) and [pnpm](https://pnpm.io) (`^11.24.0`)
- A PostgreSQL database (a local install or Docker Compose via `docker-compose.yaml`)
- A [Gamma](https://auth.chalmers.it) account to create a client

### 1. Create a Gamma client

The backend needs a Gamma client to authenticate users and read profile and group information. Follow the
[Gamma docs](https://gamma-docs.olillin.com/website/#creating-a-user-client) and make sure that:

- _Generate api key_ is selected
- _Redirect url_ is the callback URL of your frontend. With the
  [Strecklista frontend](https://github.com/erikpersson0884/strecklista) this is `<HOST>/callback`

### 2. Install dependencies

```bash
pnpm install
```

### 3. Configure the environment

Create a `.env` file in the project root. See [Configuration](#configuration) for all options.

```bash
PORT=8080
DATABASE_URL=postgresql://postgres:<password>@localhost:5432/strecklista
JWT_SECRET=<long random string>
GAMMA_CLIENT_ID=<your client id>
GAMMA_CLIENT_SECRET=<your client secret>
GAMMA_API_AUTHORIZATION=pre-shared: <your api key>
GAMMA_REDIRECT_URI=http://localhost:5173/callback
```

> [!WARNING]
> Do not commit `.env` files or secrets to version control.

### 4. Initialize the database

```bash
pnpm exec prisma migrate dev
```

Optionally seed sample data with:

```bash
pnpm run prisma:seed
```

### 5. Run the server

For development (starts compose services if needed, runs migrations, and watches `src/server.ts`):

```bash
pnpm run dev
```

Or build and run the bundled output (`bundle/server.js`):

```bash
pnpm run build
pnpm start
```

The API is now available at <http://localhost:8080>. Check that it is up with `GET /health`.

If you intend to use it together with the Strecklista frontend, make sure that the `GAMMA_REDIRECT_URI` in your `.env` file matches the callback URL configured in your Gamma client and the frontend. To set up the frontend, go to the [Strecklista frontend repository](https://github.com/erikpersson0884/strecklista) and follow the instructions for configuring the Gamma client and redirect URI.

---

## Docker

The recommended way to host the backend is Docker Compose.

1. Download [`docker-compose.prod.yaml`](docker-compose.prod.yaml) and fill in `GAMMA_CLIENT_ID` and `GAMMA_REDIRECT_URI` from your Gamma client.
2. Create a `secrets/` directory next to the compose file with these files:

    | File                          | Content                                                         |
    | ----------------------------- | --------------------------------------------------------------- |
    | `gamma-client-secret.txt`     | Secret of your Gamma client                                     |
    | `gamma-api-authorization.txt` | Gamma API authorization header (`pre-shared: xxxx...`)          |
    | `jwt-secret.txt`              | Random string used to sign JWTs                                 |
    | `postgres-password.txt`       | Random database password                                        |
    | `database-url.txt`            | `postgresql://postgres:<DATABASE PASSWORD>@db:5432/strecklista` |

3. Start the stack:

    ```bash
    docker compose up -d
    ```

    The first start can take a while since images need to be pulled.

4. Initialize the database with Prisma.

> [!IMPORTANT]
> The password in `DATABASE_URL` must match the `POSTGRES_PASSWORD` of the `db` service.

See [DEPLOYMENT.md](docs/DEPLOYMENT.md) for the full walkthrough.

---

## Configuration

The server is configured with environment variables.

> [!TIP]
> Append `_FILE` to a variable name to read its value from a text file. For example, `GAMMA_CLIENT_SECRET_FILE=secrets/gamma-secret.txt` sets `GAMMA_CLIENT_SECRET` to the contents of that file (path relative to the project root). This is how Docker secrets are used.

<details>
<summary>All environment variables</summary>

<br>

**General**

| Name             | Default              | Description                                                                            |
| ---------------- | -------------------- | -------------------------------------------------------------------------------------- |
| `PORT`           | `8080`               | Port the server listens on                                                             |
| `SUPER_GROUP_ID` | P.R.I.T. super group | Comma-separated Gamma super group UUIDs allowed to use the service                     |
| `EXPOSE_CORS`    | `false`              | Allow CORS requests from all origins and disable CORS security (not recommended)       |
| `TRUST_PROXY`    | `false`              | Enable Express `trust proxy`, needed behind a reverse proxy to avoid rate-limit errors |

**JWT**

| Name             | Default       | Description                                     |
| ---------------- | ------------- | ----------------------------------------------- |
| `JWT_SECRET`     |               | Secret used to sign JWTs                        |
| `JWT_ISSUER`     | `strecklista` | Issuer of the JWT                               |
| `JWT_EXPIRES_IN` | `43200`       | Seconds a JWT is valid after signing (12 hours) |

**Gamma**

| Name                      | Default | Description                                                |
| ------------------------- | ------- | ---------------------------------------------------------- |
| `GAMMA_CLIENT_ID`         |         | Public identifier of your Gamma client                     |
| `GAMMA_CLIENT_SECRET`     |         | Secret of your Gamma client                                |
| `GAMMA_API_AUTHORIZATION` |         | Gamma API authorization header, like `pre-shared: xxxx...` |
| `GAMMA_REDIRECT_URI`      |         | Redirect URI of your Gamma client                          |

**Database**

| Name           | Default | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| `DATABASE_URL` |         | Connection URL Prisma uses to reach PostgreSQL |

</details>

---

## API

All endpoints are relative to <https://strecklista.chalmers.it/api>. Responses are JSON, wrapped in `{ "data": ... }` on success or `{ "error": { "code", "message" } }` on failure. Authenticated requests send `Authorization: Bearer <JWT>`.

| Method                 | Endpoint                         | Purpose                                              |
| ---------------------- | -------------------------------- | ---------------------------------------------------- |
| `GET`                  | `/oauth2/authorize`              | Redirect to the Gamma login page                     |
| `POST`                 | `/oauth2/token`                  | Get a JWT (authorization code or client credentials) |
| `GET`                  | `/user`                          | Current user, group and balance                      |
| `GET`                  | `/group`                         | Group info and members                               |
| `GET` `PUT`            | `/group/member/<id>`             | Get or update a group member                         |
| `GET`                  | `/group/member/by/external/<id>` | Find a member by external ID                         |
| `GET`                  | `/group/transaction`             | List transactions (paginated, filterable)            |
| `GET` `PATCH`          | `/group/transaction/<id>`        | Get a transaction or mark it removed                 |
| `POST`                 | `/group/purchase`                | Create a purchase                                    |
| `POST`                 | `/group/deposit`                 | Create a deposit                                     |
| `POST`                 | `/group/stock`                   | Create a stock update                                |
| `GET` `POST`           | `/group/item`                    | List or create items                                 |
| `GET` `PATCH` `DELETE` | `/group/item/<id>`               | Get, update or delete an item                        |
| `GET`                  | `/group/item/by/external/<id>`   | Find an item by external ID                          |
| `GET` `POST`           | `/group/client`                  | List or create group clients                         |
| `GET` `DELETE`         | `/group/client/<id>`             | Get or delete a group client                         |
| `GET`                  | `/meta`                          | Service version and supported client scopes          |
| `GET`                  | `/health`                        | Service health check                                 |

See [API.md](docs/API.md) for request bodies, response types, examples and error codes.

---

## Testing

Run typechecking, formatting checks, and linting:

```bash
pnpm run check
```

(`pnpm test` is currently not configured and exits with an error.) CI checks are run by GitHub Actions workflows (`.github/workflows/node-ci.yml`).

## See also

- [API.md](docs/API.md) for API documentation
- [DEPLOYMENT.md](docs/DEPLOYMENT.md) for hosting and configuration

## Acknowledgements

- [Erik Persson](https://github.com/erikpersson0884) for developing the frontend intended to be used with this service
  ([erikpersson0884/strecklista](https://github.com/erikpersson0884/strecklista)).

# Authors

<table align="center">
  <tr>
    <td align="center">
      <a href="https://github.com/olillin">
        <img src="https://github.com/olillin.png?size=100" alt="olillin" width="100" height="100" />
      </a>
      <br />
      <strong><a href="https://github.com/olillin">olillin</a></strong>
      <br />
      <sub>Backend</sub>
    </td>
    <td align="center">
      <a href="https://github.com/erikpersson0884">
        <img src="https://github.com/erikpersson0884.png?size=100" alt="Erik Persson" width="100" height="100" />
      </a>
      <br />
      <strong><a href="https://github.com/erikpersson0884">Erik Persson</a></strong>
      <br />
      <sub>Frontend</sub>
    </td>
  </tr>
</table>

<!-- Repo info shields -->

[version-shield]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Folillin%2Fstrecklista-backend%2Frefs%2Fheads%2Fmain%2Fpackage.json&query=%24.version&label=Version&labelColor=%23222&color=%2309cdda&style=for-the-badge
[version-url]: https://github.com/olillin/strecklista-backend/blob/main/package.json
[last-commit-shield]: https://img.shields.io/github/last-commit/olillin/strecklista-backend/main?style=for-the-badge&cacheSeconds=30
[last-commit-url]: https://github.com/olillin/strecklista-backend/commits/main
[repo-size-shield]: https://img.shields.io/github/repo-size/olillin/strecklista-backend?style=for-the-badge&cacheSeconds=60
[repo-size-url]: https://github.com/olillin/strecklista-backend
[build-shield]: https://img.shields.io/github/actions/workflow/status/olillin/strecklista-backend/node-ci.yml?branch=main&style=for-the-badge
[build-url]: https://github.com/olillin/strecklista-backend/actions

<!-- Authors -->

[author-shield1]: https://img.shields.io/badge/Author-olillin-purple?style=for-the-badge
[author-url1]: https://github.com/olillin
[author-shield2]: https://img.shields.io/badge/Author-Erik%20Persson-purple?style=for-the-badge
[author-url2]: https://github.com/erikpersson0884

<!-- Tech stack shields -->

[tech1-shield]: https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white&style=for-the-badge
[tech2-shield]: https://img.shields.io/badge/Express-000000?logo=express&logoColor=white&style=for-the-badge
[tech3-shield]: https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white&style=for-the-badge
[tech4-shield]: https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge
[tech5-shield]: https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white&style=for-the-badge
[tech6-shield]: https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge

<!-- Tooling & CI shields -->

[tool1-shield]: https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge
[tool2-shield]: https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white&style=for-the-badge
