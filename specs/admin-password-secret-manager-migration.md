# Bug: Admin Password Exposed in Plain Text Environment Variables

## Bug Description

The `ADMIN_PASSWORD` environment variable is currently hardcoded as plain text ("admin123") in the Terraform configuration (`deploy/gcp/modules/cloud-run/main.tf` lines 24-27) and deployment script (`deploy/gcp-deploy.sh` line 96). This violates security best practices for Google Cloud Run deployments.

**Expected Behavior**: Sensitive credentials like admin passwords should be stored in Google Cloud Secret Manager and referenced as secrets, not exposed as plain text environment variables.

**Actual Behavior**: The admin password is visible to anyone with Project Viewer or Cloud Run Developer IAM roles, making it easy to compromise and difficult to rotate.

## Problem Statement

Storing passwords in plain text environment variables creates multiple security risks:
1. **Excessive Visibility**: Anyone with Project Viewer or Cloud Run Developer IAM role can view the password
2. **Difficult Rotation**: Changing the password requires redeploying the entire service
3. **Audit Trail Issues**: No tracking of who accessed the password value
4. **Compliance Violations**: Fails security compliance requirements for sensitive credential storage
5. **Version Control Risk**: Passwords may accidentally be committed to version control

## Solution Statement

Migrate the `ADMIN_PASSWORD` from a plain text environment variable to Google Cloud Secret Manager. This involves:
1. Creating a new Secret Manager secret for `admin-password`
2. Updating Terraform configuration to reference the secret instead of hardcoded value
3. Updating deployment scripts to create/manage the admin password secret
4. Ensuring the Cloud Run service account has `roles/secretmanager.secretAccessor` permission (already configured)
5. Updating environment sample files to document the secret-based approach

## Steps to Reproduce

### Before Fix (Current Insecure Behavior)
1. Deploy the application using Terraform: `cd deploy/gcp && terraform apply`
2. Navigate to GCP Console → Cloud Run → catalyst-newsletter-prod service
3. Click "Edit & Deploy New Revision"
4. Scroll to "Variables & Secrets" section
5. Observe `ADMIN_PASSWORD` is visible as plain text: "admin123"
6. Anyone with Project Viewer role can see this password

### Verification After Fix
1. Deploy using updated Terraform
2. Navigate to same Cloud Run service configuration
3. Verify `ADMIN_PASSWORD` shows as "Reference to secret: catalyst-admin-password-{env}"
4. Attempt to view secret value - should require `secretmanager.versions.access` permission
5. Verify only service account and secret admins can access the actual value

## Root Cause Analysis

The root cause is found in `deploy/gcp/modules/cloud-run/main.tf` lines 24-27:

```terraform
env {
  name  = "ADMIN_PASSWORD"
  value = "admin123"
}
```

This uses a direct `value` assignment instead of `value_from.secret_key_ref`, which is the secure pattern used for other sensitive variables like `JWT_SECRET`, `DATABASE_URL`, and `ANTHROPIC_API_KEY`.

The pattern was likely copied from `ADMIN_EMAIL` (line 20-22) which is **not** sensitive and can safely be a plain text environment variable. However, passwords must never be stored this way.

**Why this happened**: The developer likely treated `ADMIN_EMAIL` and `ADMIN_PASSWORD` as similar configuration values, not recognizing that passwords require secret storage while email addresses do not.

**Comparison with correct implementation**:
```terraform
# CORRECT (used for JWT_SECRET, DATABASE_URL, etc.)
env {
  name = "JWT_SECRET"
  value_from {
    secret_key_ref {
      name = google_secret_manager_secret.jwt_secret.secret_id
      key  = "latest"
    }
  }
}

# INCORRECT (current ADMIN_PASSWORD implementation)
env {
  name  = "ADMIN_PASSWORD"
  value = "admin123"
}
```

## Relevant Files

Use these files to fix the bug:

- **deploy/gcp/modules/cloud-run/main.tf** (Lines 24-27, 157-220)
  - Contains hardcoded `ADMIN_PASSWORD` environment variable
  - Already has Secret Manager secret definitions for other sensitive values
  - Need to add new secret resource for admin password
  - Need to convert env block from `value` to `value_from.secret_key_ref`

- **deploy/gcp/modules/cloud-run/variables.tf**
  - Need to add `admin_password` variable definition
  - Must mark as `sensitive = true`
  - Will be passed from parent module

- **deploy/gcp/main.tf**
  - Need to pass `admin_password` variable to cloud_run module
  - Should read from `var.admin_password` (defined in root variables)

- **deploy/gcp-deploy.sh** (Lines 96, 82-84)
  - Line 96 hardcodes ADMIN_EMAIL but doesn't handle ADMIN_PASSWORD securely
  - Lines 82-84 show correct pattern for creating secrets
  - Need to add `create_secret_if_not_exists` call for admin password
  - Need to remove `--set-env-vars` for ADMIN_PASSWORD and add `--set-secrets`

- **.env.sample** (Line 22)
  - Documents ADMIN_EMAIL but not ADMIN_PASSWORD
  - Should add ADMIN_PASSWORD with clear documentation about secret storage
  - Should note this value gets stored in Secret Manager during deployment

### New Files

- **deploy/gcp/variables.tf** (if it doesn't exist)
  - Define root-level `admin_password` variable
  - Mark as sensitive
  - Provide description about Secret Manager storage

## Step by Step Tasks

IMPORTANT: Execute every step in order, top to bottom.

### 1. Add Admin Password Variable to Cloud Run Module
- Open `deploy/gcp/modules/cloud-run/variables.tf`
- Add new variable definition for `admin_password` after line 46
- Set type to `string` and `sensitive = true`
- Add description: "Admin user password (stored in Secret Manager)"

### 2. Create Secret Manager Resources for Admin Password
- Open `deploy/gcp/modules/cloud-run/main.tf`
- After line 220 (after `anthropic_api_key_version` resource), add new Secret Manager resources
- Create `google_secret_manager_secret` resource named `admin_password`
- Set secret_id to `"catalyst-admin-password-${var.environment}"`
- Configure automatic replication
- Add dependency on `google_project_service.secret_manager`
- Create `google_secret_manager_secret_version` resource named `admin_password_version`
- Reference the secret from previous resource
- Set `secret_data = var.admin_password`

### 3. Update Cloud Run Service Environment Configuration
- In same file `deploy/gcp/modules/cloud-run/main.tf`
- Replace lines 24-27 (hardcoded ADMIN_PASSWORD env block)
- Change from plain `value` to `value_from.secret_key_ref` pattern
- Reference `google_secret_manager_secret.admin_password.secret_id`
- Use key `"latest"`
- Follow exact same pattern as JWT_SECRET (lines 49-57)

### 4. Update Cloud Run Dependencies
- In same file, line 114 shows `depends_on` block
- Add `google_secret_manager_secret_version.admin_password_version` to dependencies
- Ensures secret is created before Cloud Run service deploys

### 5. Add Admin Password Variable to Root Terraform Configuration
- Check if `deploy/gcp/variables.tf` exists, create if needed
- Define `admin_password` variable at root level
- Mark as `sensitive = true`
- Add description about Secret Manager storage
- No default value (must be provided at deployment)

### 6. Pass Admin Password to Cloud Run Module
- Open `deploy/gcp/main.tf`
- Find where `cloud_run` module is called
- Add `admin_password = var.admin_password` to module parameters
- Should be alongside other sensitive variables like `database_url`, `anthropic_api_key`

### 7. Update Deployment Script for Secret Creation
- Open `deploy/gcp-deploy.sh`
- After line 84 (last `create_secret_if_not_exists` call)
- Add new secret creation: `create_secret_if_not_exists "admin-password" "${ADMIN_PASSWORD:-admin123}"`
- Update line 96-99 to remove ADMIN_EMAIL env var and add ADMIN_PASSWORD secret
- Change `--set-env-vars="ADMIN_EMAIL=${ADMIN_EMAIL:-admin@inovintell.com}"` to just be env var
- Add new line: `--set-secrets="ADMIN_PASSWORD=admin-password:latest"`
- Remove any ADMIN_PASSWORD from --set-env-vars if present

### 8. Update Environment Sample Documentation
- Open `.env.sample`
- After line 22 (ADMIN_EMAIL line)
- Add new line: `ADMIN_PASSWORD="your-secure-admin-password"`
- Add comment explaining this is stored in GCP Secret Manager during deployment
- Add comment about password rotation best practices

### 9. Remove Hardcoded Admin Email from Terraform
- Open `deploy/gcp/modules/cloud-run/main.tf` lines 19-22
- ADMIN_EMAIL is not sensitive but should be configurable
- Add `admin_email` variable to `variables.tf`
- Update main.tf to use `var.admin_email` instead of hardcoded "pli@inovintell.com"
- Update root variables and module calls accordingly
- Keep as env var (not secret) since email is not sensitive

### 10. Run Validation Commands
- Execute all validation commands below
- Fix any terraform validation errors
- Verify secrets are created properly
- Ensure no passwords remain in plain text

## Validation Commands

Execute every command to validate the bug is fixed with zero regressions.

- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && grep -r "admin123" deploy/gcp/ || echo "✓ No hardcoded passwords found"` - Verify no hardcoded passwords remain
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter && grep -r "ADMIN_PASSWORD" deploy/gcp/ | grep -v "secret" | grep -v "#" || echo "✓ ADMIN_PASSWORD only referenced with secrets"` - Ensure password only uses secret references
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter/deploy/gcp && terraform init` - Initialize Terraform
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter/deploy/gcp && terraform validate` - Validate Terraform configuration syntax
- `cd /Users/clazz/Projects/Inovintell/catalyst-newsletter/deploy/gcp && terraform plan -var-file=terraform.tfvars.example 2>&1 | grep -E "(admin_password|admin-password)" || echo "Check secret configuration"` - Verify secret is referenced in plan
- `grep -n "value_from" /Users/clazz/Projects/Inovintell/catalyst-newsletter/deploy/gcp/modules/cloud-run/main.tf | grep -i admin || echo "Verify admin password uses value_from pattern"` - Confirm secure secret reference pattern
- `grep -n "sensitive.*=.*true" /Users/clazz/Projects/Inovintell/catalyst-newsletter/deploy/gcp/modules/cloud-run/variables.tf | grep admin` - Verify admin_password variable marked sensitive
- `grep "google_secret_manager_secret" /Users/clazz/Projects/Inovintell/catalyst-newsletter/deploy/gcp/modules/cloud-run/main.tf | grep admin` - Verify Secret Manager resource created
- Manual verification: Deploy to staging environment and check Cloud Run console shows "Reference to secret" instead of plain text
- Manual verification: Attempt to view secret value with Project Viewer role (should be denied)
- Manual verification: Verify application still authenticates with admin credentials after migration

## Notes

### Security Best Practices Implemented
- **Secret Manager**: Centralized secret storage with versioning and audit logging
- **IAM Permissions**: Only service account and secret admins can access values
- **Rotation Support**: Secrets can be updated without redeploying the service
- **Audit Trail**: All secret access is logged in Cloud Audit Logs
- **No Version Control**: Secret values never stored in git/terraform state (only references)

### Migration Path for Existing Deployments
If the service is already deployed with hardcoded password:
1. Create the secret manually first: `echo -n "admin123" | gcloud secrets create catalyst-admin-password-prod --data-file=-`
2. Apply terraform changes: `terraform apply`
3. Rotate password immediately: `echo -n "new-secure-password" | gcloud secrets versions add catalyst-admin-password-prod --data-file=-`
4. Old password in env vars will be ignored once secret reference is active

### Additional Improvements Recommended (Future Work)
- Implement password complexity requirements in application code
- Add password rotation policy (e.g., force change every 90 days)
- Use GCP Secret Manager automatic rotation features
- Consider removing default admin account entirely and using GCP Identity Platform
- Add monitoring/alerting for failed authentication attempts
- Store JWT_SECRET generation in terraform using `random_password` resource (similar to how it's done for JWT already)

### Testing Checklist
- [ ] Terraform validates successfully
- [ ] Secret Manager secret is created
- [ ] Cloud Run service references secret correctly
- [ ] Application can authenticate with admin password from secret
- [ ] Password not visible in Cloud Run console environment variables
- [ ] Only authorized users can access secret value in Secret Manager
- [ ] Password can be rotated without service redeployment
- [ ] Deployment script creates secret if it doesn't exist
- [ ] No plain text passwords in terraform state file
- [ ] All grep validation commands pass
