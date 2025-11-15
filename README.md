# @tcs-network/shared

TC-S Network Shared Database Schema and Type Definitions

## Overview

This package provides the foundational database schema and TypeScript types used across all TC-S Network services. It includes comprehensive table definitions for:

- User Management (users, profiles, members, wallets)
- Solar Energy Tracking (solar clock, audit entries, regional data)
- Content Management (artifacts, songs, play events)
- Transactions & Entitlements
- AI Interactions (Kid Solar sessions, UIM handshakes)
- Geographic Analytics
- And 24+ additional tables

## Installation

```bash
npm install @tcs-network/shared
```

## Usage

```typescript
import { db, users, insertUserSchema } from '@tcs-network/shared';

// Query example
const allUsers = await db.select().from(users);

// Insert with validation
const newUser = insertUserSchema.parse({
  username: 'johndoe',
  email: 'john@example.com'
});

await db.insert(users).values(newUser);
```

## Environment Variables

Required:
- `DATABASE_URL` - Neon/PostgreSQL connection string with WebSocket support

Example:
```
DATABASE_URL=postgres://user:password@host/database?sslmode=require
```

## Dependencies

- Drizzle ORM - Database toolkit
- Neon Serverless - Serverless PostgreSQL driver
- Zod - Schema validation
- WebSocket support for real-time connections

## Development

```bash
# Install dependencies
npm install

# Build
npm run build

# Watch mode
npm run dev
```

## License

MIT License - TC-S Network Foundation
