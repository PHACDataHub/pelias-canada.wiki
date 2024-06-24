
# Setting Up Automated Backups and Restores in GKE

This guide details the steps to configure automated backups and restores for a GKE Autopilot cluster using Google Cloud's Backup for GKE service. It covers enabling necessary APIs, creating backup and restore plans, and initiating a restore process.

## Prerequisites
Before you begin, ensure you have:
- Access to a Google Cloud project with GKE Autopilot enabled.
- Appropriate permissions to manage GKE resources and APIs.
- Google Cloud SDK installed and configured on your machine.

## Step 1: Enable Backup for GKE API
Ensure the Backup for GKE API is enabled to allow your project to interact with these services.

```bash
gcloud services enable gkebackup.googleapis.com
```

## Step 2: Create a Backup Plan
A backup plan specifies how and when your GKE cluster data is backed up. This plan includes settings for namespaces, data types included in the backup, and the retention policy.

### Command
```bash
gcloud beta container backup-restore backup-plans create autopilot-backup-plan \
    --location=[REGION] \
    --cluster=[CLUSTER_PATH] \
    --all-namespaces \
    --include-secrets \
    --include-volume-data \
    --target-rpo-minutes=1440 \
    --backup-retain-days=7
```

#### Parameters Explained
- `--location`: Specifies the region where the backup plan is created.
- `--cluster`: The full path to the GKE cluster you want to back up.
- `--all-namespaces`: Indicates that the backup plan should cover all Kubernetes namespaces in the cluster.
- `--include-secrets`: Includes Kubernetes secrets in the backups.
- `--include-volume-data`: Includes data from persistent volumes in the backups.
- `--target-rpo-minutes`: Sets the Recovery Point Objective in minutes, determining how frequently backups are taken.
- `--backup-retain-days`: Specifies the number of days to retain each backup before automatic deletion.

## Step 3: Create a Restore Plan
Prepare a restore plan to define how backups will be restored, applying to all namespaces and restoring volume data from backups.

### Command
```bash
gcloud beta container backup-restore restore-plans create autopilot-restore-plan \
    --location=[REGION] \
    --backup-plan=[BACKUP_PLAN_PATH] \
    --cluster=[CLUSTER_PATH] \
    --all-namespaces \
    --volume-data-restore-policy=restore-volume-data-from-backup \
    --namespaced-resource-restore-mode=delete-and-restore
```

#### Parameters Explained
- `--backup-plan`: The full path to the backup plan from which data will be restored.
- `--cluster`: The full path to the GKE cluster where the data will be restored.
- `--all-namespaces`: Indicates that the restore should include all namespaces.
- `--volume-data-restore-policy`: Determines how volume data is restored; here, it restores data from the backup.
- `--namespaced-resource-restore-mode`: Specifies how to handle existing resources during restoration; here, it deletes existing resources and restores them from the backup.

## Step 4: Initiate a Restore (when needed)
To restore a backup, list available backups and then initiate a restore:

1. **List available backups**:
    ```bash
    gcloud beta container backup-restore backups list \
        --location=[REGION] \
        --backup-plan=[BACKUP_PLAN_NAME]
    ```

2. **Create a restore from a specific backup**:
    ```bash
    gcloud beta container backup-restore restores create [RESTORE_NAME] \
        --location=[REGION] \
        --restore-plan=[RESTORE_PLAN_NAME] \
        --backup=[BACKUP_FULL_PATH]
    ```

### Replacing Placeholder Values
Replace `[REGION]`, `[CLUSTER_PATH]`, `[BACKUP_PLAN_PATH]`, `[BACKUP_PLAN_NAME]`, and `[RESTORE_PLAN_NAME]` with appropriate values for your configuration.
