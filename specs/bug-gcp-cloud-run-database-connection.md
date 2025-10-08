# Bug: GCP Cloud Run Cannot Connect to Database

## Bug Description
The Cloud Run service `catalyst-newsletter-prod` deployed in GCP cannot connect to the Cloud SQL database `newsletter-db`. The service returns a health check error indicating database authentication failure:

```json
{
  "status": "unhealthy",
  "database": "disconnected",
  "error": "Authentication failed against database server, the provided database credentials for `newsletter_user` are not valid."
}
```

Multiple deployment attempts (revisions 00004-00009) with various DATABASE_URL formats have all failed with authentication or connection errors, despite the Cloud SQL instance connection being properly configured.

**Expected Behavior:** The Cloud Run service should successfully connect to the Cloud SQL database via Unix socket using the Cloud SQL connector.

**Actual Behavior:** All connection attempts fail with either authentication errors or connection string parsing errors.

## Problem Statement
The `catalyst-database-url-prod` secret contains an incorrect password that doesn't match the actual password set for the `newsletter_user` database user. Testing confirms:
- Password in `catalyst-database-url-prod`: `1qLoQ+Cau+laIowOaWXIdwAIx5+5Q4ZTVtOLw5dYAQI=` (INCORRECT)
- Password in `database-password` secret: `+g2818/6f+bBpEwdjlwJXPDuGYSaz5MvEm68fqdzBjQ=` (actual DB password)
- Direct connection tests with both passwords via Cloud SQL proxy confirm the password mismatch

Additionally, the password contains special characters (`+` and `=`) that require URL encoding in the PostgreSQL connection string.

## Solution Statement
1. **Update the `catalyst-database-url-prod` secret** with the correct password from `database-password` secret
2. **URL-encode the password** to handle special characters (`+` → `%2B`, `=` → `%3D`)
3. **Use the proper Prisma-compatible Cloud SQL socket connection format** for the DATABASE_URL
4. **Update deployment scripts** to ensure Cloud SQL instance connection is always included
5. **Verify the connection** before deploying new revisions

## Steps to Reproduce
1. Deploy the Cloud Run service with current `catalyst-database-url-prod` secret
2. Check health endpoint: `curl https://catalyst-newsletter-prod-1078437195105.europe-west1.run.app/api/health`
3. Observe authentication failure error
4. Test local connection via Cloud SQL proxy with password from `catalyst-database-url-prod`
5. Observe password authentication failure
6. Test local connection with password from `database-password` secret
7. Observe successful connection (once password is correctly set)

## Root Cause Analysis
The root cause is a **password mismatch** between the DATABASE_URL secret and the actual database user password. This occurred because:

1. **Secret Inconsistency**: The `catalyst-database-url-prod` secret was created or updated with a different password than what was actually set for the `newsletter_user` in Cloud SQL
2. **Lack of Validation**: No validation step was performed to verify the DATABASE_URL connects successfully before deployment
3. **Special Characters**: The password contains URL-reserved characters (`+`, `=`) that must be URL-encoded in connection strings, but this encoding was not applied consistently
4. **Migration Between Secrets**: The working `database-url` secret (from revision 00002) was replaced with `catalyst-database-url-prod`, and during this migration the password was changed to an incorrect value

**Secondary Issues Identified:**
- Deployment scripts don't include `--add-cloudsql-instances` flag automatically
- Connection string format confusion due to Prisma version differences in handling Cloud SQL sockets
- No automated validation of database connectivity in CI/CD pipeline

## Relevant Files
Use these files to fix the bug:

**GCP Secrets:**
- `catalyst-database-url-prod` - Contains incorrect DATABASE_URL with wrong password (needs update)
- `database-password` - Contains the correct database password: `+g2818/6f+bBpEwdjlwJXPDuGYSaz5MvEm68fqdzBjQ=`

**Deployment Configuration (in catalyst-newsletter repo):**
- `deploy/gcp-deploy.sh` - Deployment script that needs to include Cloud SQL instance connection flag and proper secret handling
- `.github/workflows/deploy.yml` - GitHub Actions workflow that needs Cloud SQL instance configuration
- `.env.prod` - Production environment file that may contain conflicting DATABASE_URL

**Application Configuration (in catalyst-newsletter repo):**
- `scripts/start.sh` - Startup script that might be overriding DATABASE_URL
- `package.json` - Contains Prisma version (verify compatibility with Cloud SQL connection format)
- `prisma/schema.prisma` - Database schema configuration

### New Files
- `/Users/clazz/Projects/Inovintell/catalyst/specs/bug-gcp-cloud-run-database-connection.md` - This bug plan document

## Step by Step Tasks
IMPORTANT: Execute every step in order, top to bottom.

### Step 1: Verify Database Password and Update Secret
- Confirm the correct password from `database-password` secret: `+g2818/6f+bBpEwdjlwJXPDuGYSaz5MvEm68fqdzBjQ=`
- URL-encode the password properly: `%2Bg2818%2F6f%2BbBpEwdjlwJXPDuGYSaz5MvEm68fqdzBjQ%3D`
- Create the correct DATABASE_URL with Cloud SQL socket format and URL-encoded password:
  ```
  postgresql://newsletter_user:%2Bg2818%2F6f%2BbBpEwdjlwJXPDuGYSaz5MvEm68fqdzBjQ%3D@/catalyst_newsletter?host=/cloudsql/newsletter-1757943207:europe-west1:newsletter-db&schema=public
  ```
- Update the `catalyst-database-url-prod` secret with the corrected URL
- Verify the new secret version was created successfully

### Step 2: Test Database Connection Locally
- Install or verify Cloud SQL proxy is available
- Start Cloud SQL proxy: `cloud-sql-proxy newsletter-1757943207:europe-west1:newsletter-db --port 5433`
- Test connection with correct password:
  ```bash
  PGPASSWORD='+g2818/6f+bBpEwdjlwJXPDuGYSaz5MvEm68fqdzBjQ=' psql -h localhost -p 5433 -U newsletter_user -d catalyst_newsletter -c "SELECT current_database(), current_user;"
  ```
- Confirm successful connection before proceeding
- Stop the proxy

### Step 3: Update Cloud Run Service with Corrected Secret
- Deploy new revision with updated DATABASE_URL secret:
  ```bash
  gcloud run services update catalyst-newsletter-prod \
    --region europe-west1 \
    --project newsletter-1757943207 \
    --update-secrets="DATABASE_URL=catalyst-database-url-prod:latest" \
    --update-env-vars="DEPLOYED_AT=$(date +%s)"
  ```
- Verify the new revision is created and deployed
- Wait for service to stabilize

### Step 4: Verify Service Health
- Test the health endpoint: `curl https://catalyst-newsletter-prod-1078437195105.europe-west1.run.app/api/health`
- Confirm response shows `"status": "healthy"` and `"database": "connected"`
- Check service logs for any connection errors:
  ```bash
  gcloud run services logs read catalyst-newsletter-prod \
    --region=europe-west1 \
    --project=newsletter-1757943207 \
    --limit=20
  ```

### Step 5: Update Deployment Script (catalyst-newsletter repo)
- Update `deploy/gcp-deploy.sh` at line ~89-118 to always include Cloud SQL instance flag:
  ```bash
  gcloud run deploy ${SERVICE_NAME} \
    --image ${IMAGE_NAME} \
    --platform managed \
    --region ${REGION} \
    --project ${PROJECT_ID} \
    --add-cloudsql-instances ${PROJECT_ID}:${REGION}:newsletter-db \
    # ... rest of existing flags ...
  ```
- Add validation step before deployment to test DATABASE_URL format
- Update environment file check to use `ENVIRONMENT` variable properly

### Step 6: Update GitHub Actions Workflow (catalyst-newsletter repo)
- Edit `.github/workflows/deploy.yml` to include Cloud SQL instance connection:
  ```yaml
  --add-cloudsql-instances ${{ secrets.GCP_PROJECT_ID }}:europe-west1:newsletter-db \
  ```
- Ensure this flag is added to all `gcloud run deploy` commands in the workflow

### Step 7: Document the Fix
- Add note to deployment documentation about proper DATABASE_URL format for Cloud SQL
- Document URL encoding requirements for passwords with special characters
- Add troubleshooting section for database connection issues

### Step 8: Run Validation Commands
- Execute all validation commands listed below to ensure zero regressions
- Verify all tests pass
- Confirm service is fully operational

## Validation Commands
Execute every command to validate the bug is fixed with zero regressions.

### Pre-Deployment Validation
```bash
# 1. Verify the updated secret contains correct password
gcloud secrets versions access latest --secret=catalyst-database-url-prod --project=newsletter-1757943207

# 2. Test local connection via Cloud SQL proxy
cloud-sql-proxy newsletter-1757943207:europe-west1:newsletter-db --port 5433 &
PROXY_PID=$!
sleep 3
PGPASSWORD='+g2818/6f+bBpEwdjlwJXPDuGYSaz5MvEm68fqdzBjQ=' psql -h localhost -p 5433 -U newsletter_user -d catalyst_newsletter -c "SELECT current_database(), current_user, version();"
kill $PROXY_PID
```

### Post-Deployment Validation
```bash
# 3. Test database health endpoint
curl -s https://catalyst-newsletter-prod-1078437195105.europe-west1.run.app/api/health | jq '.'

# Expected output:
# {
#   "status": "healthy",
#   "database": "connected",
#   "timestamp": "..."
# }

# 4. Check service logs for successful connection
gcloud run services logs read catalyst-newsletter-prod \
  --region=europe-west1 \
  --project=newsletter-1757943207 \
  --limit=50 | grep -i database

# 5. Verify latest revision is serving traffic
gcloud run revisions list \
  --service=catalyst-newsletter-prod \
  --region=europe-west1 \
  --project=newsletter-1757943207 \
  --limit=3

# 6. Test actual application endpoint
curl -s https://catalyst-newsletter-prod-1078437195105.europe-west1.run.app/ -I

# 7. Verify Cloud SQL instance connection is configured
gcloud run services describe catalyst-newsletter-prod \
  --region=europe-west1 \
  --project=newsletter-1757943207 \
  --format="yaml(spec.template.metadata.annotations)"

# Should show: run.googleapis.com/cloudsql-instances: newsletter-1757943207:europe-west1:newsletter-db
```

### Regression Testing
```bash
# 8. Run integration tests if available (from catalyst-newsletter repo)
# cd /Users/clazz/Projects/Inovintell/catalyst-newsletter
# npm test

# 9. Verify environment variables are correct
gcloud run services describe catalyst-newsletter-prod \
  --region=europe-west1 \
  --project=newsletter-1757943207 \
  --format="yaml(spec.template.spec.containers[0].env)"
```

## Notes

### Password URL Encoding Reference
When passwords contain special characters, they must be URL-encoded in connection strings:
- `+` → `%2B`
- `=` → `%3D`
- `/` → `%2F`

Original password: `+g2818/6f+bBpEwdjlwJXPDuGYSaz5MvEm68fqdzBjQ=`
Encoded password: `%2Bg2818%2F6f%2BbBpEwdjlwJXPDuGYSaz5MvEm68fqdzBjQ%3D`

### Prisma Cloud SQL Connection Format
For Prisma with Cloud SQL Unix sockets:
```
postgresql://USER:PASSWORD@/DATABASE?host=/cloudsql/INSTANCE_CONNECTION_NAME&schema=public
```

Key points:
- Host section (`@/DATABASE`) must have empty host (just `/`)
- Socket path goes in `host` query parameter
- Password must be URL-encoded if it contains special characters
- Include `schema=public` for proper schema resolution

### Cloud SQL Instance Connection
The `--add-cloudsql-instances` flag in `gcloud run deploy` creates a Unix socket at:
```
/cloudsql/newsletter-1757943207:europe-west1:newsletter-db
```

This socket is used by the application to connect to Cloud SQL without needing external IPs or additional authentication.

### Prevention Measures
1. Always validate DATABASE_URL connects successfully before updating secrets
2. Use consistent password management across all secrets (consider using the same secret for both `database-password` and embedding in `DATABASE_URL`)
3. Add automated database connectivity tests in CI/CD pipeline
4. Document the correct connection string format for team reference
5. Consider using a password without special characters for simpler connection string management in future

### Alternative Solution Considered
If URL encoding continues to cause issues with Prisma, consider:
1. Resetting the `newsletter_user` password to one without special characters
2. Using Cloud SQL built-in IAM authentication instead of password authentication
3. Using the older `database-url` secret name if application code specifically looks for it
