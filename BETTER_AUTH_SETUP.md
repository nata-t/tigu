# Better Auth Setup Documentation

This document explains the Better Auth integration in your NestJS monorepo.

## Overview

Better Auth has been integrated into your monorepo with the following structure:

- **packages/auth**: Authentication package with Better Auth configuration
- **packages/database**: Prisma database package with Better Auth models
- **apps/api**: NestJS API with auth endpoints and guards

## Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Database
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/tigu
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=tigu
POSTGRES_PORT=5432

# Better Auth
BETTER_AUTH_SECRET=your-generated-secret-here
BETTER_AUTH_URL=http://localhost:3000
```

To generate a secure secret for `BETTER_AUTH_SECRET`, run:

```bash
npx @better-auth/cli@latest secret
```

## Database Management

The following scripts are available to manage your Docker PostgreSQL database:

```bash
# Start the database
bun run db:start

# Stop the database
bun run db:stop

# Restart the database
bun run db:restart

# Reset the database (WARNING: Deletes all data)
bun run db:reset

# View database logs
bun run db:logs

# Generate Prisma client
bun run db:generate

# Run database migrations
bun run db:migrate

# Open Prisma Studio
bun run db:studio
```

## Database Schema

The following Better Auth models are included in the Prisma schema:

- **User**: User account information
- **Session**: User sessions
- **Account**: OAuth and password authentication details
- **Verification**: Email verification and other verification flows

## Authentication Endpoints

All authentication endpoints are available at `/api/auth/*`:

- `POST /api/auth/sign-up/email` - Sign up with email and password
- `POST /api/auth/sign-in/email` - Sign in with email and password
- `POST /api/auth/sign-out` - Sign out
- `GET /api/auth/session` - Get current session
- And more...

## Route Protection

By default, all routes in the NestJS API are protected by the global `AuthGuard`. To allow anonymous access or make authentication optional, use decorators:

### Allow Anonymous Access

```typescript
import { Controller, Get } from '@nestjs/common';
import { AllowAnonymous } from '@repo/auth';

@Controller('public')
export class PublicController {
  @Get()
  @AllowAnonymous()
  publicRoute() {
    return { message: 'This route is public' };
  }
}
```

### Optional Authentication

```typescript
import { Controller, Get } from '@nestjs/common';
import { OptionalAuth, Session, UserSession } from '@repo/auth';

@Controller('content')
export class ContentController {
  @Get()
  @OptionalAuth()
  getContent(@Session() session: UserSession | null) {
    if (session) {
      return { message: 'Personalized content', user: session.user };
    }
    return { message: 'Generic content' };
  }
}
```

### Access Session Data

```typescript
import { Controller, Get } from '@nestjs/common';
import { Session, UserSession } from '@repo/auth';

@Controller('users')
export class UsersController {
  @Get('me')
  getProfile(@Session() session: UserSession) {
    return {
      id: session.user.id,
      email: session.user.email,
      name: session.user.name,
    };
  }
}
```

## Package Structure

### packages/auth

The auth package contains:

- `auth.config.ts` - Better Auth configuration
- `auth.module.ts` - NestJS module
- `auth.service.ts` - Service to access Better Auth instance
- `decorators/` - Route decorators (@Session, @AllowAnonymous, @OptionalAuth)
- `guards/` - Authentication guard

### packages/database

The database package exports:

- `prisma` - Prisma client instance
- `PrismaClient` - Prisma client class

## Development Workflow

1. **Start the database:**

   ```bash
   bun run db:start
   ```

2. **Generate Prisma client (after schema changes):**

   ```bash
   bun run db:generate
   ```

3. **Run migrations (after schema changes):**

   ```bash
   bun run db:migrate
   ```

4. **Start the API:**

   ```bash
   cd apps/api
   bun run dev
   ```

5. **Test authentication:**
   - Sign up: `POST http://localhost:3000/api/auth/sign-up/email`
   - Sign in: `POST http://localhost:3000/api/auth/sign-in/email`
   - Get session: `GET http://localhost:3000/api/auth/session`

## Troubleshooting

### Database Connection Issues

If you can't connect to the database:

1. Ensure Docker is running
2. Check if the database container is up: `docker ps`
3. Verify environment variables in `.env`
4. Restart the database: `bun run db:restart`

### Migration Issues

If migrations fail:

1. Check the database is running
2. Verify `DATABASE_URL` is correct
3. Try resetting the database: `bun run db:reset` (WARNING: Deletes all data)

### Authentication Not Working

1. Verify `BETTER_AUTH_SECRET` is set in `.env`
2. Check `BETTER_AUTH_URL` matches your API URL
3. Ensure the Prisma client is generated: `bun run db:generate`
4. Verify migrations are applied: `bun run db:migrate`

## Next Steps

- Add OAuth providers (Google, GitHub, etc.) to Better Auth configuration
- Implement password reset and email verification
- Add role-based access control
- Set up refresh tokens
- Configure CORS for your frontend application

## Additional Resources

- [Better Auth Documentation](https://www.better-auth.com/docs)
- [NestJS Better Auth Integration](https://www.npmjs.com/package/@thallesp/nestjs-better-auth)
- [Prisma Documentation](https://www.prisma.io/docs)
