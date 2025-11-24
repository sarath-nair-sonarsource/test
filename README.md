# Cirrus CI to GitHub Actions Migration Guide

This guide provides comprehensive instructions for migrating a repository from Cirrus CI to GitHub Actions, based on the successful migration of the sonarcloud-users repository.

## Overview

This migration involves:
1. Converting Cirrus CI tasks to GitHub Actions workflows
2. Migrating build, test, and deployment pipelines
3. Setting up SonarQube/SonarCloud scanning
4. Implementing IRIS synchronization for multi-platform analysis
5. Configuring proper permissions and secrets management
6. Setting up automated cleanup workflows

## Prerequisites

Before starting the migration, gather the following information:

### Repository Information
- Repository name and organization
- Current Cirrus CI configuration location (typically `.cirrus.yml`)
- List of all Cirrus CI tasks and their dependencies
- Branch protection rules and required status checks

### Infrastructure Information
- **Runners**: Identify which runners to use (e.g., `sonar-xs`, `github-ubuntu-latest-s`)
- **Secrets**: List all secrets needed (Vault paths, tokens, credentials)
- **Build numbers**: Current build number and target range
- **Artifacts**: What needs to be built, uploaded, and shared between jobs
- **Docker requirements**: Services that need Docker-in-Docker (use `github-ubuntu-latest-s`)

### SonarQube/SonarCloud Information
- Platforms in use (SonarCloud EU, SonarCloud US, SonarQube Next)
- Project keys for each platform
- Vault paths for tokens and URLs
- Quality gate requirements
- Coverage and analysis requirements

### Deployment Information
- Deployment targets (environments, AWS accounts)
- Service discovery mechanism
- Deployment workflows and dependencies
- E2E test requirements

## Migration Steps

### Phase 1: Analysis and Planning

#### Task 1: Analyze Current Cirrus CI Configuration
```
Please analyze the Cirrus CI configuration in this repository and provide:

1. A list of all tasks defined in .cirrus.yml
2. Task dependencies and execution order
3. Environment variables and secrets used
4. Docker containers and services required
5. Artifacts created and consumed
6. Deployment workflows
7. Estimated migration complexity

Create a migration plan document that outlines:
- Tasks to migrate
- Suggested GitHub Actions workflow structure
- Potential challenges and solutions
- Timeline and phases
```

#### Task 2: Document Current State
```
Create documentation for the current Cirrus CI setup including:

1. CURRENT_STATE.md:
   - List all Cirrus CI tasks with descriptions
   - Dependencies between tasks
   - Trigger conditions (branches, tags, PRs)
   - Resource requirements
   - Typical execution times

2. MIGRATION_PLAN.md:
   - Phase-by-phase migration approach
   - Testing strategy for each phase
   - Rollback plan
   - Success criteria
```

### Phase 2: Core Workflow Creation

#### Task 3: Create Main Build Workflow
```
Create .github/workflows/build.yml with the following requirements:

1. Workflow triggers:
   - Push to master branch
   - Pull requests (opened, synchronize, reopened)
   - Workflow dispatch for manual runs

2. Jobs to include:
   - get-build-number: Sequential build numbering using SonarSource/ci-github-actions/get-build-number@v1
   - setup jobs: Any pre-build setup needed
   - build jobs: Build all applications/services
   - test jobs: Run all test suites
   - artifact management: Upload build outputs for downstream jobs

3. Requirements:
   - Use mise-action for tool version management
   - Proper job dependencies (needs:)
   - Artifact sharing between jobs
   - Appropriate runners for each job type
   - Status checks for build tracking

4. For test jobs that require Docker:
   - Use github-ubuntu-latest-s runner (has Docker-in-Docker)
   - Set up any required environment variables

Reference the existing Cirrus CI configuration to ensure feature parity.
```

#### Task 4: Add SonarQube Scanning
```
Add SonarQube scanning to .github/workflows/build.yml:

1. Create sonar-scan job that runs after successful tests
2. Download all coverage and dependency artifacts from build/test jobs
3. Configure scanning for SonarCloud EU (primary platform)
4. Use sonarsource/sonarqube-scan-action@v6.0.0
5. Include all required sonar properties:
   - Project key and organization
   - Coverage report paths
   - Source and test directories
   - Exclusions
   - Quality gate wait

Required secrets from Vault:
- SonarCloud URL: development/kv/data/sonarcloud url
- SonarCloud token: development/kv/data/sonarcloud token

Ensure the job has proper permissions:
- id-token: write (for Vault)
- contents: read (for checkout)
- actions: read (for downloading artifacts)
```

### Phase 3: Deployment Workflows

#### Task 5: Create Service Discovery Workflow
```
Create .github/workflows/fetch-changed-services.yml:

This reusable workflow should:
1. Accept inputs for service directories and corresponding build jobs
2. Detect which services have changes in current PR/push
3. Output a list of changed services
4. Can be called by deployment workflows

Structure:
- workflow_call trigger with inputs
- Use git diff to detect changes in service directories
- Output JSON array of changed services
```

#### Task 6: Migrate Deployment Workflows
```
Update/create deployment workflows:

1. .github/workflows/services-deployment.yml:
   - Call fetch-changed-services workflow
   - Wait for corresponding build jobs to complete
   - Deploy only changed services
   - Use proper AWS credentials from Vault

2. .github/workflows/services-deployment-with-e2e-tests.yml:
   - Similar to services-deployment
   - Add E2E test execution after deployment
   - Report test results

Update all deployment references to use GitHub Actions job names instead of Cirrus CI task names.
```

### Phase 4: Quality and Maintenance Workflows

#### Task 7: Create Unified Dogfooding Workflow
```
Create .github/workflows/unified-dogfooding.yml for nightly quality checks:

1. Workflow triggers:
   - Schedule: Run nightly (e.g., "0 2 * * *")
   - Workflow dispatch for manual runs

2. Jobs:
   - get-build-number: Get build number
   - wait-for-build: Wait for latest build workflow to complete on current branch
   - sonar-scan-eu: Scan with SonarCloud EU
   - sonar-scan-us: Scan with SonarCloud US
   - sonar-scan-next: Scan with SonarQube Next
   - run-iris: Synchronize analysis across platforms

3. Create reusable workflow .github/workflows/sonar-scan.yml:
   - Accept inputs: platform, host_url_secret, token_secret, build_number
   - Download artifacts from latest successful build
   - Run SonarQube scan
   - Job-level permissions: id-token: write, contents: read, actions: read

4. Main workflow calls reusable workflow three times (EU, US, Next)

5. IRIS synchronization:
   - Use SonarSource/unified-dogfooding-actions/run-iris@master
   - Configure primary platform (SQC-EU) and shadow platforms (Next, SQC-US)
   - Runs after all scans complete (if: always())

Required permissions:
- Workflow level: id-token: write, contents: read, actions: read
- Each sonar-scan call needs: id-token: write, contents: read, actions: read
- run-iris job needs: id-token: write, contents: read
```

#### Task 8: Create Build Number Status Workflow
```
Add a standalone job to .github/workflows/build.yml:

create-build-number-status:
  - Runs after get-build-number
  - Uses Vault to get GitHub token
  - Posts build number as GitHub status using gh CLI
  - Permissions: id-token: write, statuses: write, contents: read

This replaces inline status creation and uses Vault authentication (SonarSource standard).
```

#### Task 9: Add PR Cleanup Workflow
```
Create .github/workflows/pr-cleanup.yml:

Automatically clean up GitHub Actions resources when PRs are closed:
- Trigger: pull_request types: [closed]
- Use SonarSource/ci-github-actions/pr_cleanup@v1
- Permissions: actions: write

This helps manage GitHub Actions storage by removing caches and artifacts from closed PRs.
```

### Phase 5: Testing and Validation

#### Task 10: Enable PR Testing
```
Temporarily modify unified-dogfooding.yml for testing:

1. Remove schedule trigger
2. Add push and pull_request triggers
3. This allows testing the nightly workflow on PRs before going to production

After validation, restore schedule trigger and remove PR triggers.
```

#### Task 11: Fix Permissions Issues
```
As workflows run, you may encounter permission errors. Common fixes:

1. "Resource not accessible by integration":
   - Add actions: read to jobs that query workflow runs or download artifacts
   - Add id-token: write to jobs that use Vault

2. "java: command not found" in IRIS job:
   - Add Java setup step using actions/setup-java@v4
   - Use distribution: 'temurin', java-version: '17'

3. Reusable workflow permission conflicts:
   - Don't put permissions at workflow level in reusable workflows
   - Add permissions at job level inside the reusable workflow
   - Grant permissions in the calling workflow for each workflow_call

4. Missing secrets:
   - Verify Vault paths are correct
   - Ensure Vault role has access to required secrets
   - Check secret output names match usage
```

#### Task 12: Create Validation Checklist
```
Create VALIDATION_CHECKLIST.md with tests for:

1. Build Workflow:
   - PR builds succeed
   - Master builds succeed
   - All tests pass
   - Artifacts are created
   - SonarQube scan completes
   - Build numbers increment correctly

2. Deployment Workflows:
   - Changed services are detected correctly
   - Only changed services deploy
   - Deployments wait for builds
   - E2E tests run when expected

3. Unified Dogfooding:
   - All three scans complete successfully
   - IRIS synchronization runs
   - Nightly schedule triggers correctly

4. Cleanup:
   - PR resources are cleaned up when PRs close

Work through this checklist systematically and document results.
```

### Phase 6: Cleanup and Documentation

#### Task 13: Remove Cirrus CI Configuration
```
After validating GitHub Actions workflows:

1. Remove .cirrus.yml
2. Remove .cirrus/ directory and any scripts
3. Update README.md to reference GitHub Actions instead of Cirrus CI
4. Update CONTRIBUTING.md with new CI/CD information
5. Update any documentation that references Cirrus CI

Commit with clear message explaining the migration is complete.
```

#### Task 14: Clean Commit History
```
Before creating PR, clean up commit history:

1. Remove any test code added for verification purposes
2. Squash permission fix commits into their related feature commits
3. Ensure commit messages are clear and professional
4. Group related changes logically

Use interactive rebase:
git rebase -i master

Force push with --force-with-lease for safety.
```

#### Task 15: Create Migration Documentation
```
Create comprehensive documentation:

1. MIGRATION_SUMMARY.md:
   - Executive summary of migration
   - What was changed and why
   - Benefits of GitHub Actions over Cirrus CI
   - Any breaking changes or behavior differences

2. VALIDATION_RESULTS.md:
   - Results from validation checklist
   - Performance comparisons (build times)
   - Any issues found and how they were resolved

3. Update README.md:
   - Add GitHub Actions badge
   - Update CI/CD section
   - Link to workflows directory
```

### Phase 7: Production Rollout

#### Task 16: Update Build Number via SPEED
```
Before merging to master:

1. Determine current build number in production
2. Open SPEED ticket to set GitHub Actions build number
3. Wait for build number to be updated (typically set to production_number + 1000)
4. Verify build number before merge
```

#### Task 17: Update Branch Protection Rules
```
Update branch protection in GitHub settings:

1. Replace Cirrus CI required status checks with GitHub Actions job names
2. Required checks should include:
   - Build jobs
   - Test jobs
   - SonarQube scan
   - Any critical validation jobs

3. Test with a draft PR to ensure checks are required
```

#### Task 18: Monitor Initial Production Runs
```
After merging to master:

1. Monitor first 3 production builds closely
2. Check that all workflows trigger correctly
3. Verify deployments work as expected
4. Monitor for any permission or authentication issues
5. Check that scheduled workflows trigger at expected times

Document any issues and create follow-up tickets if needed.
```

## Common Patterns and Best Practices

### Tool Version Management
```yaml
- uses: jdx/mise-action@v3
  with:
    version: 2025.7.12
```
Use mise for consistent tool versions (Python, Java, Node, etc.)

### Vault Secret Access
```yaml
- name: Vault
  id: secrets
  uses: SonarSource/vault-action-wrapper@v3
  with:
    secrets: |
      development/kv/data/path key | ENV_VAR_NAME;

- name: Use secret
  env:
    MY_SECRET: ${{ fromJSON(steps.secrets.outputs.vault).ENV_VAR_NAME }}
```

### Artifact Sharing
```yaml
# Upload
- uses: actions/upload-artifact@v4
  with:
    name: my-artifact
    path: path/to/files

# Download
- uses: actions/download-artifact@v4
  with:
    name: my-artifact
    path: destination/path
```

### Build Number Management
```yaml
- id: get-build-number
  uses: SonarSource/ci-github-actions/get-build-number@v1
outputs:
  BUILD_NUMBER: ${{ steps.get-build-number.outputs.BUILD_NUMBER }}
```

### Reusable Workflows
```yaml
# Definition (workflow_call in called workflow)
on:
  workflow_call:
    inputs:
      my_input:
        required: true
        type: string

# Usage (in calling workflow)
jobs:
  my-job:
    uses: ./.github/workflows/reusable.yml
    permissions:
      id-token: write
      contents: read
    with:
      my_input: "value"
```

### Conditional Job Execution
```yaml
jobs:
  always-run:
    if: always()  # Run even if dependencies fail

  on-success-only:
    if: success()  # Run only if all dependencies succeed (default)

  on-master-only:
    if: github.ref == 'refs/heads/master'
```

## Permissions Reference

### Common Permission Combinations

**For jobs using Vault:**
```yaml
permissions:
  id-token: write
  contents: read
```

**For jobs downloading artifacts:**
```yaml
permissions:
  actions: read
  contents: read
```

**For jobs creating GitHub statuses:**
```yaml
permissions:
  statuses: write
  contents: read
```

**For jobs managing build numbers:**
```yaml
permissions:
  id-token: write
  contents: write
```

**For cleanup jobs:**
```yaml
permissions:
  actions: write
```

## Troubleshooting Common Issues

### Issue: "Resource not accessible by integration"
**Solution:** Add required permissions to job or workflow level

### Issue: "java: command not found"
**Solution:** Add Java setup step or use mise with Java configuration

### Issue: Reusable workflow permission conflicts
**Solution:** Add permissions to job level in reusable workflow, grant in caller

### Issue: Artifacts not found
**Solution:** Ensure upload job completed, check artifact name matches, verify retention period

### Issue: Build numbers not incrementing
**Solution:** Check get-build-number job has correct permissions, verify output is passed correctly

### Issue: Vault authentication fails
**Solution:** Verify id-token: write permission, check Vault paths are correct, ensure role has access

## Testing Strategy

1. **Test in feature branch first**: Create all workflows in a feature branch
2. **Use workflow_dispatch**: Add manual trigger to test without waiting for conditions
3. **Test incrementally**: Don't migrate everything at once
4. **Enable debug logging**: Use ACTIONS_STEP_DEBUG=true secret for detailed logs
5. **Validate on PRs**: Test with real PRs before merging
6. **Monitor closely**: Watch first production runs carefully

## Success Criteria

Migration is complete when:
- ✅ All Cirrus CI tasks are replicated in GitHub Actions
- ✅ Build, test, and deployment workflows pass consistently
- ✅ SonarQube scanning works on all platforms
- ✅ IRIS synchronization runs successfully
- ✅ Scheduled workflows trigger correctly
- ✅ Branch protection rules updated
- ✅ Build numbers are in correct range
- ✅ Documentation is updated
- ✅ Cirrus CI configuration is removed
- ✅ Team is trained on new workflows

## Rollback Plan

If issues occur after merge:
1. Revert the merge commit
2. Re-enable Cirrus CI if needed
3. Document the issue
4. Fix in feature branch
5. Re-test before second attempt

## Timeline Estimate

Based on repository complexity:

- **Small repository** (simple build/test): 2-3 days
- **Medium repository** (multiple services, deployment): 5-7 days
- **Large repository** (complex dependencies, multiple platforms): 10-15 days

Add buffer time for:
- Testing and validation
- Permission fixes
- Documentation
- Team review

## Additional Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Workflow syntax reference](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [SonarSource CI GitHub Actions](https://github.com/SonarSource/ci-github-actions)
- [Mise documentation](https://mise.jdx.dev/)

## Contact

For questions or issues during migration:
- Review this completed migration in sonarcloud-users repository
- Consult with team members who completed this migration
- Open discussions in #github-actions or relevant team channels
