# Bug: Langfuse Environment Display Shows "default" Instead of "local"

## Bug Description
The Langfuse observability UI displays "Env: default" for all traces, even though the application is configured to run in a "local" environment via `APP_ENV: local` and `NODE_ENV: development` in docker-compose.yml. This makes it difficult to distinguish between environments (local, staging, production) when reviewing traces in the Langfuse dashboard.

**Symptoms:**
- Langfuse UI shows "Env: default" in trace details
- docker-compose.yml sets `NODE_ENV: development` and `APP_ENV: local`
- Comment in docker-compose.yml says "Set environment for Langfuse tracing" but doesn't actually set the correct variable
- The `LANGFUSE_TRACING_ENVIRONMENT` environment variable is missing from the configuration

**Expected Behavior:**
Langfuse UI should display "Env: local" (or "Env: development") to accurately reflect the environment where traces are generated.

**Actual Behavior:**
Langfuse UI displays "Env: default" because the `LANGFUSE_TRACING_ENVIRONMENT` environment variable is not set in the Docker container.

## Problem Statement
The Langfuse SDK uses the `LANGFUSE_TRACING_ENVIRONMENT` environment variable to populate the "Env:" field displayed in the Langfuse UI. While the application code in `lib/observability/langfuse.ts` attempts to track the environment by reading `NODE_ENV` and `APP_ENV` and adding it to trace metadata and tags, this does NOT affect what Langfuse displays in the "Env:" field in the UI. The docker-compose.yml file sets `NODE_ENV` and `APP_ENV` but fails to set `LANGFUSE_TRACING_ENVIRONMENT`, causing Langfuse to default to "default" as the environment name.

## Solution Statement
Add the `LANGFUSE_TRACING_ENVIRONMENT` environment variable to docker-compose.yml with the value "local" to match the intended local development environment. This will ensure that Langfuse correctly displays "Env: local" in the UI, making it easy to distinguish local traces from staging or production traces.

## Steps to Reproduce
1. Start the catalyst-newsletter application using `docker-compose up`
2. Ensure Langfuse credentials are configured (`LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`)
3. Navigate to the dashboard and initiate a newsletter generation
4. Open the Langfuse dashboard at https://cloud.langfuse.com (or your Langfuse host)
5. Find the trace for "Newsletter Generation Request" or "streaming_generation"
6. Observe the "Env:" field in the trace details shows "default" instead of "local"
7. Verify that docker-compose.yml has `APP_ENV: local` but NOT `LANGFUSE_TRACING_ENVIRONMENT`

## Root Cause Analysis
The root cause is a missing environment variable in the Docker configuration:

**docker-compose.yml (lines ~31-34):**
```yaml
environment:
  # Override database URL for Docker network
  DATABASE_URL: postgresql://newsletter_user:newsletter_pass@postgres:5432/catalyst_newsletter?schema=public
  # Set environment for Langfuse tracing
  NODE_ENV: development
  APP_ENV: local
```

The comment on line 33 states "Set environment for Langfuse tracing", but the actual Langfuse-specific environment variable `LANGFUSE_TRACING_ENVIRONMENT` is not set.

**How Langfuse determines the environment:**
According to the Langfuse SDK documentation, the "Env:" field displayed in the Langfuse UI is populated from the `LANGFUSE_TRACING_ENVIRONMENT` environment variable (or `LANGFUSE_RELEASE` in some SDK versions). This is separate from any metadata or tags added to traces.

**What the code currently does:**
- `lib/observability/langfuse.ts:86, 153, 272` - Reads `NODE_ENV || APP_ENV || 'local'` and adds it to trace metadata and tags
- This metadata/tags approach does NOT affect the "Env:" field in Langfuse UI
- The "Env:" field specifically requires `LANGFUSE_TRACING_ENVIRONMENT` to be set

**Why this was missed:**
The developer likely assumed that setting `NODE_ENV` and `APP_ENV` would be sufficient, or that the code reading these variables and adding them to metadata would control the UI display. However, Langfuse has a dedicated environment variable for this specific purpose.

## Relevant Files
Use these files to fix the bug:

- **`docker-compose.yml`** (lines ~31-34) - Contains the environment variables for the app container. This is where `LANGFUSE_TRACING_ENVIRONMENT` needs to be added. The comment on line 33 indicates the intention to set Langfuse environment, but the actual variable is missing.

- **`lib/observability/langfuse.ts`** (lines 86, 153, 272) - Contains code that reads environment from `NODE_ENV` and `APP_ENV` for adding to metadata/tags. This code is correct for internal tracking but doesn't affect the Langfuse UI "Env:" field. No changes needed here, but understanding this file helps confirm the root cause.

### New Files
No new files need to be created. This is a one-line configuration fix.

## Step by Step Tasks
IMPORTANT: Execute every step in order, top to bottom.

### 1. Add LANGFUSE_TRACING_ENVIRONMENT to docker-compose.yml
- Open `docker-compose.yml`
- Locate the `app` service's `environment` section (around line 31)
- After the line `APP_ENV: local`, add a new line: `LANGFUSE_TRACING_ENVIRONMENT: local`
- This sets the environment name that Langfuse will display in the UI
- The value "local" matches the `APP_ENV` value and clearly indicates this is a local development environment

### 2. Verify the environment variable is correctly formatted
- Ensure proper YAML indentation (should match the indentation of `APP_ENV` and `NODE_ENV`)
- Ensure there's a colon and space between the key and value: `LANGFUSE_TRACING_ENVIRONMENT: local`
- Save the file

### 3. Restart the Docker container to apply changes
- Run `docker-compose down` to stop the current container
- Run `docker-compose up -d` to start with the new environment configuration
- Verify the container starts successfully without errors

### 4. Generate a new trace to test the fix
- Navigate to the application dashboard
- Initiate a newsletter generation request
- Wait for the generation to complete or at least start (so a trace is created)

### 5. Verify the fix in Langfuse UI
- Open the Langfuse dashboard (https://cloud.langfuse.com or your configured host)
- Find the newly created trace for the newsletter generation
- Confirm that the "Env:" field now displays "local" instead of "default"
- Check both the main trace and any generation spans to ensure consistency

### 6. Run validation commands to ensure no regressions
- Verify the application still functions correctly with the new environment variable
- Check that all other Langfuse functionality (tracing, generation spans, metadata) still works
- Confirm that container logs don't show any Langfuse-related errors

## Validation Commands
Execute every command to validate the bug is fixed with zero regressions.

```bash
# 1. Verify the LANGFUSE_TRACING_ENVIRONMENT variable is in docker-compose.yml
cd /Users/clazz/Projects/Inovintell/catalyst-newsletter
grep "LANGFUSE_TRACING_ENVIRONMENT" docker-compose.yml
# Expected: Should show the line with LANGFUSE_TRACING_ENVIRONMENT: local

# 2. Stop the current container
docker-compose down
# Expected: Container stops gracefully

# 3. Start the container with the new configuration
docker-compose up -d
# Expected: Container starts successfully

# 4. Check container logs for successful Langfuse initialization
docker-compose logs app | grep -i "langfuse"
# Expected: Should show "Langfuse observability initialized successfully" without errors

# 5. Verify environment variable is available in the container
docker-compose exec app printenv | grep LANGFUSE
# Expected: Should show LANGFUSE_TRACING_ENVIRONMENT=local (along with other LANGFUSE vars)

# 6. Manual validation in Langfuse UI:
# - Navigate to http://localhost:3000
# - Generate a newsletter (Dashboard -> Generate)
# - Open Langfuse dashboard at https://cloud.langfuse.com
# - Find the latest trace for "Newsletter Generation Request" or "streaming_generation"
# - Verify "Env:" field shows "local" instead of "default"

# 7. Check that application still functions correctly
# - Visit http://localhost:3000
# - Test newsletter generation end-to-end
# - Verify no errors in docker logs
docker-compose logs app | tail -50
# Expected: No Langfuse-related errors, generation completes successfully
```

## Notes

### Why LANGFUSE_TRACING_ENVIRONMENT and not NODE_ENV?
The Langfuse SDK is designed to work across multiple frameworks and languages, so it uses its own dedicated environment variable (`LANGFUSE_TRACING_ENVIRONMENT`) rather than relying on framework-specific variables like `NODE_ENV`. This allows developers to:
- Use different environment names for Langfuse than for Node.js (e.g., "staging" in Langfuse but "production" in NODE_ENV)
- Maintain consistency across polyglot services (Python, Node.js, etc.)
- Have fine-grained control over observability environment labeling

### Alternative Environment Values
While this fix uses "local" to match `APP_ENV`, you could use other values depending on your preference:
- "local" - Clear indication of local development
- "development" - Matches `NODE_ENV: development`
- "docker-local" - More specific if you have multiple local environments

Choose the value that best matches your team's environment naming conventions.

### Code in langfuse.ts Still Useful
The code in `lib/observability/langfuse.ts` that reads `NODE_ENV` and `APP_ENV` and adds them to metadata/tags is still valuable because:
- Metadata can be used for custom filtering and analysis within Langfuse
- Tags enable programmatic filtering via the Langfuse API
- It provides a fallback/redundant environment indicator in trace details
- The "Env:" field and metadata serve different purposes (UI label vs. searchable data)

### Production and Staging Configurations
When deploying to staging or production:
- Add `LANGFUSE_TRACING_ENVIRONMENT: staging` or `LANGFUSE_TRACING_ENVIRONMENT: production` to those environment configs
- This will allow you to easily filter traces by environment in the Langfuse dashboard
- Consider using different Langfuse projects for different environments if you need stronger isolation

### Documentation Impact
This fix resolves the misleading comment in docker-compose.yml that claims to "Set environment for Langfuse tracing" but doesn't actually set the Langfuse-specific variable. After this fix, the comment becomes accurate.

### Minimal Change Philosophy
This is a one-line addition that:
- Fixes the bug completely
- Requires no code changes
- Doesn't affect any other functionality
- Can be safely deployed to all environments
- Has zero risk of regression
