# Deploy Catalyst Newsletter

Deploy the Catalyst Newsletter application to GCP using terraform, github actions, or quick script deployment.

## Usage

```
/deploy [method] [environment]
```

## Parameters

- **method** (required): Deployment method - `terraform`, `github`, or `script`
- **environment** (optional): Target environment - `prod` or `staging` (default: `prod`)

## Examples

```bash
/deploy terraform prod      # Deploy to production using Terraform
/deploy github              # Deploy via GitHub Actions (push to main)
/deploy script staging      # Quick script deployment to staging
```

## Instructions

You are deploying the Catalyst Newsletter application. Follow these steps based on the deployment method specified:

### Step 1: Validate Input

- Check that the method is one of: `terraform`, `github`, or `script`
- Check that the environment is one of: `prod` or `staging` (default to `prod` if not specified)
- If invalid inputs, explain valid options and stop

### Step 2: Change to Project Directory

```bash
cd /Users/clazz/Projects/Inovintell/catalyst-newsletter
```

### Step 3: Conditional Deployment Logic

#### IF method is "terraform":

1. **Run deployment**:
   ```bash
   cd deploy/gcp

   # Initialize if needed
   terraform init

   # Show plan first
   terraform plan -var environment={environment}

   # Apply without confirmation
   terraform apply -var environment={environment} -auto-approve
   ```

2. **Post-deployment**:
   ```bash
   # Get the Cloud Run URL
   terraform output cloud_run_url

   # Test health endpoint
   curl $(terraform output -raw cloud_run_url)/api/health
   ```

#### IF method is "github":

1. **Pre-deployment checks**:
   ```bash
   # Check current branch
   git branch --show-current

   # Check git status
   git status

   # Check if there are uncommitted changes
   git diff --stat
   ```

2. **If there are uncommitted changes**:
   - Automatically commit them with a timestamped message
   - Run: `git add .` and `git commit -m "Deploy: {timestamp}"`

3. **If not on main branch**:
   - Show current branch
   - Inform user: "Not on 'main' branch. Switching to main and merging {current_branch}."
   - Run: `git checkout main && git merge {current_branch}`

4. **Push to trigger deployment**:
   ```bash
   git push origin main
   ```

5. **Show GitHub Actions status**:
   ```bash
   # Show recent workflow runs
   gh run list --limit 3

   # Watch the latest run
   gh run watch
   ```

6. **If gh CLI not available**:
   - Provide GitHub Actions URL: `https://github.com/inovintell/catalyst-newsletter/actions`
   - Instruct user to monitor deployment progress there

#### IF method is "script":

1. **Pre-deployment checks**:
   ```bash
   # Verify gcloud is installed and authenticated
   gcloud auth list --filter=status:ACTIVE --format="value(account)"

   # Check if logged in
   if [ $? -ne 0 ]; then
     echo "❌ Not logged in to gcloud. Run: gcloud auth login"
     exit 1
   fi
   ```

2. **Load environment variables**:
   - Check if `.env.prod` or `.env.staging` exists
   - If not, show error and stop: "Environment file .env.{environment} not found. Create it from .env.sample and re-run deployment."

3. **Verify required environment variables**:
   ```bash
   # Check critical env vars are set
   echo "Checking required environment variables..."
   [ -z "$GCP_PROJECT_ID" ] && echo "❌ GCP_PROJECT_ID not set"
   [ -z "$ANTHROPIC_API_KEY" ] && echo "❌ ANTHROPIC_API_KEY not set"
   [ -z "$DATABASE_URL" ] && echo "❌ DATABASE_URL not set"
   [ -z "$ADMIN_PASSWORD" ] && echo "❌ ADMIN_PASSWORD not set"
   ```

4. **If any required vars missing**:
   - List missing variables
   - Show how to set them: `export VAR_NAME=value`
   - STOP and wait for user to set them

5. **Set deployment environment**:
   ```bash
   export GCP_PROJECT_ID="inovintell-catalyst-{environment}"
   export SERVICE_NAME="catalyst-newsletter-{environment}"
   export GCP_REGION="europe-west1"
   ```

6. **Show deployment summary**:
   - Show summary:
     ```
     Deploying to: {environment}
     Project: {GCP_PROJECT_ID}
     Region: {GCP_REGION}
     Service: {SERVICE_NAME}
     ```

7. **Rebuild Docker image**:
   ```bash
   # Always rebuild image to ensure latest code is deployed
   # Detect platform and build accordingly
   if [[ $(uname -m) == "arm64" ]]; then
     echo "🔨 Building Docker image for ARM64 Mac (linux/amd64 platform)..."
     docker build --platform linux/amd64 -t ${SERVICE_NAME}:latest .
   else
     echo "🔨 Building Docker image..."
     docker build -t ${SERVICE_NAME}:latest .
   fi
   ```

8. **Execute deployment script and validate**:
   ```bash
   chmod +x deploy/gcp-deploy.sh
   ./deploy/gcp-deploy.sh
   ```

9. **Post-deployment validation**:
   ```bash
   # Get service URL
   SERVICE_URL=$(gcloud run services describe ${SERVICE_NAME} \
     --platform managed \
     --region ${GCP_REGION} \
     --format 'value(status.url)')

   echo "🌐 Service URL: ${SERVICE_URL}"

   # Test health endpoint
   curl -f ${SERVICE_URL}/api/health || echo "⚠️ Health check failed"
   ```

### Step 4: Post-Deployment Summary

Regardless of method, provide a summary:

```
✅ Deployment Complete!

Environment: {environment}
Method: {method}
Timestamp: {current_time}

Next Steps:
1. Verify health: curl {service_url}/api/health
2. Check logs: gcloud run logs tail --service=catalyst-newsletter-{environment}
3. Monitor metrics in GCP Console
4. Test admin login with credentials from Secret Manager

Secrets Management:
- View admin password: gcloud secrets versions access latest --secret=catalyst-admin-password-{environment}
- Rotate secrets: echo -n "new-value" | gcloud secrets versions add SECRET_NAME --data-file=-

Rollback (if needed):
- gcloud run revisions list --service=catalyst-newsletter-{environment}
- gcloud run services update-traffic catalyst-newsletter-{environment} --to-revisions=REVISION_ID=100
```

### Step 5: Error Handling

If any step fails:
1. Show the error message clearly
2. Provide troubleshooting steps:
   - Check GCP authentication: `gcloud auth list`
   - Verify project access: `gcloud projects describe {project_id}`
   - Check service status: `gcloud run services list`
   - Review logs: `gcloud run logs read --service=catalyst-newsletter-{environment} --limit=50`
3. Offer to retry or switch to a different deployment method
4. If critical failure, suggest checking:
   - DEPLOYMENT.md for detailed troubleshooting
   - GCP Console for service status
   - GitHub Actions logs (if applicable)

## Safety Checks

Before any deployment:
- ✅ Verify you're deploying to the correct environment
- ✅ Check that secrets are properly configured in Secret Manager
- ✅ Ensure database migrations are up to date
- ✅ Confirm no breaking changes in the deployment

## Troubleshooting Common Issues

### Issue 1: Architecture Mismatch (exec format error)
**Symptom**: Cloud Run error "Container manifest type must support amd64/linux"
**Cause**: Docker image built on Mac ARM64 without platform flag
**Solution**:
- The deployment script now automatically detects Mac ARM64 and adds `--platform linux/amd64`
- If building manually: `docker build --platform linux/amd64 -t IMAGE_NAME .`

### Issue 2: Database Connection Failed (localhost:5432)
**Symptom**: "Can't reach database server at localhost:5432" or "empty host in database URL"
**Cause**: Incorrect DATABASE_URL format for Cloud SQL
**Solution**:
DATABASE_URL must use this exact format:
```
postgresql://USER:PASS@localhost/DATABASE?host=/cloudsql/PROJECT:REGION:INSTANCE&schema=public
```
**NOT**:
- ❌ `postgresql://USER:PASS@/DATABASE?host=/cloudsql/...` (missing localhost)
- ❌ `postgresql://USER:PASS@localhost/DATABASE?socket=/cloudsql/...` (socket instead of host)

### Issue 3: Tables Don't Exist After Deployment
**Symptom**: "The table public.User does not exist in the current database"
**Cause**: Migrations failed during startup or schema is out of sync
**Solution**:
1. Check migration logs: `gcloud run services logs read SERVICE_NAME --region=REGION | grep migration`
2. Verify migrations succeeded (not "Warning: Migration failed, continuing anyway...")
3. If migrations are out of sync:
   - Create missing migration SQL
   - Add to `prisma/migrations/TIMESTAMP_description/migration.sql`
   - Rebuild and redeploy Docker image
4. For emergency fixes: Manually apply SQL via Cloud SQL admin

### Issue 4: Wrong GCP Project Selected
**Symptom**: "Project not found or permission denied"
**Cause**: `.env.prod` not loaded before setting PROJECT_ID defaults
**Solution**:
- The deployment script now loads `.env.prod` first (before line 10)
- Verify correct project: `gcloud config get-value project`
- Set manually if needed: `gcloud config set project PROJECT_ID`

### Issue 5: Secret Manager Permissions
**Symptom**: Cloud Run can't access secrets, "permission denied"
**Solution**:
1. Grant Cloud Run service account access:
```bash
gcloud secrets add-iam-policy-binding SECRET_NAME \
  --member="serviceAccount:PROJECT_NUMBER-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
```
2. Verify secrets exist: `gcloud secrets list`

### Issue 6: Migration Says "No pending migrations" But Tables Missing
**Symptom**: Prisma reports migrations applied but tables don't exist
**Cause**: Previous migrations failed silently due to connection issues
**Solution**:
1. Check `_prisma_migrations` table to see what's recorded
2. Force reset if needed (CAUTION - production data loss):
```bash
# Connect to DB and manually check
gcloud sql connect INSTANCE --user=USER --database=DATABASE
\dt  -- List tables
```
3. If safe, create new migration with missing tables and redeploy

## Notes

- **Terraform**: Best for infrastructure changes, version controlled state
- **GitHub Actions**: Best for regular code deployments, automated CI/CD
- **Script**: Best for quick deployments, testing, emergency fixes
- All methods use Secret Manager for sensitive data (never hardcoded)
- Production deployments should prefer terraform or github methods
- Script method is faster but less traceable than other methods
- **Docker**: Build with `--platform linux/amd64` on Mac ARM64 to avoid exec format errors
- **Database URL**: Must match exact Prisma + Cloud SQL format (see troubleshooting)
