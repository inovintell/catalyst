# Bug: Authentication Persistence - Users Lost on Server Restart

## Bug Description
The authentication system uses in-memory storage (JavaScript Map) for user data, causing all registered users to be lost when the server restarts. This results in legitimate users being unable to log in after server restarts, deployments, or crashes. Only the default admin user (re-initialized from environment variables) persists across restarts.

**Important:** Only admin users can register (add) normal user accounts via `/api/auth/register`. This is enforced in the registration endpoint which checks for an `auth-token` cookie before allowing user creation.

**Symptoms:**
- Admin can successfully register new users via `/api/auth/register` (requires admin authentication)
- Newly registered users can immediately log in after registration
- After server restart, registered users cannot log in (receive "Invalid email or password" error)
- Only the default admin user (`ADMIN_EMAIL` from `.env`) can log in after restart
- User registration must be repeated after every server restart
- The default admin is re-initialized from environment variables on each restart but should be migrated to database

**Expected Behavior:**
- Registered users should persist in the database
- Users should be able to log in after server restarts
- User data should survive deployments and application crashes

**Actual Behavior:**
- User data stored in memory is lost on server restart
- Only default admin from environment variables persists
- Authentication fails for previously registered users

## Problem Statement
The simple authentication module (`/lib/auth/simple-auth.ts`) stores user credentials and profile information in an in-memory Map structure (`const users = new Map<string, User>()`). This violates the principle of data persistence required for production authentication systems and creates a critical user experience issue where legitimate users are locked out after routine server operations. Additionally, the default admin user is recreated from environment variables on every restart instead of being persisted in the database, which is inefficient and could lead to inconsistencies.

## Solution Statement
Migrate the authentication system from in-memory storage to database-backed persistence using the existing Prisma ORM and PostgreSQL database infrastructure. This involves:

1. Creating a User model in the Prisma schema
2. Implementing database operations (CRUD) for user management
3. Updating the authentication module to use Prisma Client instead of Map
4. Migrating the default admin user to database storage (check if exists, create only once)
5. Maintaining backward compatibility with existing API contracts
6. Preserving admin-only user registration security model

## Steps to Reproduce
1. Start the application: `npm run dev`
2. Log in as admin using credentials from `.env` (`ADMIN_EMAIL` / `ADMIN_PASSWORD`)
3. As authenticated admin, register a new user via POST `/api/auth/register` with:
   ```json
   {
     "email": "anna.kapusniak@clever-access.com",
     "password": "SecurePass123",
     "displayName": "Anna Kapusniak"
   }
   ```
   Note: The `auth-token` cookie from admin login must be included in the request
4. Verify registration succeeds (HTTP 200)
5. Log out as admin and log in with the new user credentials via POST `/api/auth/login` - succeeds
6. Restart the server (Ctrl+C, then `npm run dev`)
7. Attempt to log in with the new user credentials - fails with "Invalid email or password"
8. Check that admin from `.env` (`ADMIN_EMAIL` / `ADMIN_PASSWORD`) can still log in (re-initialized from env vars)

## Root Cause Analysis
**File:** `/Users/clazz/Projects/Inovintell/catalyst-newsletter/lib/auth/simple-auth.ts:19`

```typescript
const users = new Map<string, User>();
```

This line creates an in-memory Map to store user objects. JavaScript Maps exist only in the Node.js process memory and are destroyed when:
- The server process terminates
- The application is restarted
- A deployment occurs
- The application crashes or is killed

**Why the default admin appears to persist:**
Lines 22-44 contain `initializeDefaultAdmin()` which runs on every module load, recreating the admin user from environment variables:
```typescript
const adminEmail = process.env.ADMIN_EMAIL || 'pli@inovintell.com';
const adminPassword = process.env.ADMIN_PASSWORD || 'admin123';
```
However, this is not true persistence - the admin is recreated on each restart from environment variables, not loaded from database. This needs to be migrated to proper database storage where the admin is created once and persists across restarts.

**Why registered users don't persist:**
The `createUser()` function (lines 49-79) stores new users only in the Map:
```typescript
users.set(userKey, user);
```

There is no database write operation, so when the Map is destroyed, user data is permanently lost.

**Impact on authentication flow:**
- `validatePassword()` (lines 101-114) calls `getUserByEmail()` (lines 81-87)
- `getUserByEmail()` searches the in-memory Map
- After restart, the Map only contains the default admin
- All other user lookups return `null`
- Authentication fails for registered users

## Relevant Files
Use these files to fix the bug:

- **`/Users/clazz/Projects/Inovintell/catalyst-newsletter/prisma/schema.prisma`**
  - Contains database schema definitions for NewsSource, Newsletter, and NewsletterGeneration
  - Need to add User model with fields for authentication (uid, email, passwordHash, role, permissions, tenantId, etc.)
  - Existing database is PostgreSQL, already configured and working

- **`/Users/clazz/Projects/Inovintell/catalyst-newsletter/lib/auth/simple-auth.ts`**
  - Currently implements in-memory user storage with Map
  - Contains all user management functions: createUser, getUserByEmail, getUserById, validatePassword, updateUserRole, deleteUser
  - Need to replace Map operations with Prisma database operations
  - Maintain existing function signatures for API compatibility

- **`/Users/clazz/Projects/Inovintell/catalyst-newsletter/app/api/auth/register/route.ts`**
  - Handles POST requests for user registration
  - Calls `createUser()` from simple-auth module
  - No changes needed if simple-auth API remains consistent

- **`/Users/clazz/Projects/Inovintell/catalyst-newsletter/app/api/auth/login/route.ts`**
  - Handles POST requests for user login
  - Calls `validatePassword()` from simple-auth module
  - No changes needed if simple-auth API remains consistent

- **`/Users/clazz/Projects/Inovintell/catalyst-newsletter/lib/db.ts`** (if exists)
  - May contain Prisma client initialization
  - Will be used to import Prisma client for user operations

### New Files
- **Migration file (auto-generated)**: `prisma/migrations/[timestamp]_add_user_model/migration.sql`
  - Will be created by `npx prisma migrate dev`
  - Contains SQL to create User table

## Step by Step Tasks

### 1. Add User Model to Prisma Schema
- Open `prisma/schema.prisma`
- Add User model with fields:
  - `id`: String @id @default(cuid())
  - `uid`: String @unique (for compatibility with existing auth system)
  - `email`: String
  - `passwordHash`: String (store hashed passwords securely)
  - `displayName`: String? (optional)
  - `emailVerified`: Boolean @default(false)
  - `tenantId`: String @default("default-tenant")
  - `role`: String @default("user")
  - `permissions`: Json @default("[]")
  - `createdAt`: DateTime @default(now())
  - `updatedAt`: DateTime @updatedAt
- Add compound unique constraint on `@@unique([tenantId, email])` to prevent duplicate emails per tenant
- Add indexes on `@@index([email])`, `@@index([tenantId])`, and `@@index([uid])`

### 2. Generate Prisma Migration and Client
- Run `npx prisma migrate dev --name add_user_model` to create migration and apply to database
- Verify migration creates User table with all fields
- Run `npx prisma generate` to regenerate Prisma Client with User model

### 3. Create Prisma Client Instance for Auth Module
- Create or update `lib/db.ts` to export Prisma client singleton
- Ensure proper Prisma client instantiation following best practices for Next.js
- Handle connection pooling and prevent multiple instances in development

### 4. Update simple-auth.ts to Use Database Storage
- Import Prisma client from `lib/db.ts`
- Remove the in-memory `users` Map completely
- Replace all Map operations with database operations:
  - `createUser()`: Use `prisma.user.create()` instead of `users.set()`
  - `getUserByEmail()`: Use `prisma.user.findUnique()` with `where: { tenantId_email: { tenantId, email } }`
  - `getUserById()`: Use `prisma.user.findUnique()` with `where: { uid }`
  - `updateUserRole()`: Use `prisma.user.update()` instead of manual Map updates
  - `deleteUser()`: Use `prisma.user.delete()` instead of `users.delete()`
- **Migrate admin initialization:** Update `initializeDefaultAdmin()` to:
  - First check if admin exists in database using `prisma.user.findUnique()`
  - Only create admin if not found (using `prisma.user.create()`)
  - This ensures admin is created once and persists in database
  - Admin should NOT be recreated on every restart
  - Use environment variables (`ADMIN_EMAIL`, `ADMIN_PASSWORD`) only for initial creation
- Add proper error handling for database operations (try/catch blocks)
- Ensure password hash is never returned in User objects (exclude from queries or delete from results)

### 5. Handle Data Migration for Existing In-Memory Users
- Document that existing in-memory users (if any) will not be migrated automatically
- Provide clear instructions that admin must re-register normal users after deployment
- **Admin migration:** The default admin will be automatically migrated to database on first run with the updated code
- After migration, admin password can only be changed via database or password reset flow (not from env vars)
- Alternatively, create a one-time migration script if there are important existing users to preserve (optional)

### 6. Update Environment Configuration
- Verify `.env` contains correct `DATABASE_URL` for Prisma
- Ensure `ADMIN_EMAIL` and `ADMIN_PASSWORD` are set for default admin initialization
- Document any new environment variables required

### 7. Write Integration Tests for Database Authentication
- Create test file `lib/auth/__tests__/simple-auth.test.ts`
- Test user creation with database persistence
- Test user retrieval by email and UID
- Test password validation
- Test user role updates
- Test user deletion
- Test default admin initialization
- Use test database to avoid polluting development data
- Clean up test data after each test (beforeEach/afterEach hooks)

### 8. Update Authentication Documentation
- Update `README.md` to document database-backed authentication
- Document the User model schema
- Explain default admin initialization process
- Add troubleshooting section for database connection issues
- Document that users must re-register after this migration

### 9. Run Validation Commands
- Execute every validation command listed below to ensure zero regressions
- Fix any issues that arise before considering the bug resolved
- Verify all existing API endpoints still function correctly

## Validation Commands
Execute every command to validate the bug is fixed with zero regressions.

### Database and Migration Validation
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npx prisma migrate status` - Verify migration is applied
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npx prisma db pull` - Verify database schema matches Prisma schema
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npx prisma validate` - Validate Prisma schema syntax

### Application Build and Type Check
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npm run build` - Verify application builds without errors
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npx tsc --noEmit` - Run TypeScript type checking

### Authentication Tests
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && npm test` - Run test suite (if configured)
- Manual test: Start server with `npm run dev`
- Manual test: Verify default admin is created in database on first run: `npx prisma studio` → check User table for admin
- Manual test: Log in as admin with `ADMIN_EMAIL` and `ADMIN_PASSWORD` from `.env` - should succeed
- Manual test: As authenticated admin, register a new user via API or UI
- Manual test: Verify new user appears in database: `npx prisma studio` → check User table
- Manual test: Log out as admin and log in with the new user - should succeed
- Manual test: Restart server (Ctrl+C, then `npm run dev`)
- Manual test: Log in with the same user credentials - should succeed (this was failing before the fix)
- Manual test: Verify admin can still log in after restart
- Manual test: Check that admin exists as ONE record in database (not duplicated on each restart)
- Manual test: Verify admin record in database persists across multiple restarts

### Regression Testing
- Manual test: Verify existing sources management still works (`/sources`)
- Manual test: Verify newsletter generation still works (`/dashboard`)
- Manual test: Verify newsletter archive still works (`/newsletters`)
- Manual test: Verify no breaking changes to existing API endpoints

## Notes

### Admin-Only User Registration
- **Important:** Only admin users can register (add) normal user accounts
- The `/api/auth/register` endpoint requires authentication (checks for `auth-token` cookie)
- This security model must be preserved after migrating to database storage
- Admin must log in first before being able to register new users
- See `/Users/clazz/Projects/Inovintell/catalyst-newsletter/app/api/auth/register/route.ts:16-24` for implementation

### Admin User Migration to Database
- The default admin user must be migrated from in-memory recreation to database persistence
- Admin should be created in database on first application run using `ADMIN_EMAIL` and `ADMIN_PASSWORD` from env vars
- On subsequent restarts, admin should be loaded from database (not recreated)
- Use `prisma.user.findUnique()` to check if admin exists before creating
- Prevents duplicate admin records on each restart
- Ensures admin data (role, permissions) persists across restarts and isn't reset from env vars

### Database Setup
- The project already has PostgreSQL configured via Docker (`docker-compose.yml`)
- Prisma is already installed and configured
- Database connection string is in `.env` as `DATABASE_URL`
- Existing models (NewsSource, Newsletter, NewsletterGeneration) will remain unchanged

### Security Considerations
- Passwords are already hashed using bcrypt in the current implementation
- Continue using bcrypt with salt rounds of 10 or higher
- Never store plain text passwords
- Never return `passwordHash` field in API responses
- Ensure JWT_SECRET is properly configured for token generation

### Backward Compatibility
- Maintain existing function signatures in `simple-auth.ts`
- Keep the same User interface structure
- Ensure API endpoints (`/api/auth/login`, `/api/auth/register`) continue to work identically
- No breaking changes to authentication flow

### Performance Considerations
- Add database indexes on frequently queried fields (email, uid, tenantId)
- Use Prisma's connection pooling for efficient database access
- Consider adding caching layer if authentication queries become bottleneck (future optimization)

### Future Enhancements (Out of Scope for This Bug)
- Email verification workflow
- Password reset functionality
- Multi-factor authentication
- Session management and token refresh
- Audit logging for authentication events
- Rate limiting for login attempts

### Testing Strategy
- Focus on integration tests that verify database persistence
- Test the complete authentication flow end-to-end
- Validate that server restarts don't affect user authentication
- **Test admin migration:** Ensure default admin is created once and persists across restarts
- Ensure admin initialization is idempotent (safe to run multiple times without creating duplicates)
- Test admin-only user registration flow (non-admin cannot register users)
- Verify registered users persist across multiple server restarts

### Deployment Notes
- Run `npx prisma migrate deploy` in production before deployment
- Ensure database connection is stable in production environment (check GCP Cloud SQL settings)
- Monitor authentication error rates after deployment
- Have rollback plan ready if issues occur

### Dependencies Required
- `@prisma/client` - already installed
- `prisma` - already installed as dev dependency
- `bcryptjs` - already installed
- No new dependencies needed
