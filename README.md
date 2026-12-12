# full-stack-software-engineering

NestJS API with a Communities module (`src/core/communities`).

## Run
```bash
npm install
npm run start:dev   # http://localhost:3000/api/communities
```

## Test
```bash
npm run test:e2e
```

## Endpoints
- `GET /api/communities?search=<name>`
- `GET /api/communities/:id` (404 if missing)
- `POST /api/communities` body: `{ "name", "description", "type": "public" | "private" }`

See `docs/design.md` for the full design.
