# IAM Least Privilege Lab via AWS

## Goal
Create an S3 bucket with 2 folders (objects), and provide two users, an auditor and a developer, the appropriate access and permissions to each one based on their role.


## Setup
- One private S3 bucket in eu-west-2, with Block Public Access on.

- Two folders: `app/` and `reports/`, both containing a dummy text file.

| Group | User | Policy |
|---|---|---|
| Developers | dev-james | [Lab Developer Policy Script](policies/LabDeveloper.json) |
| Auditors | auditor-jonathan | [Lab Auditor Policy Script](policies/LabAuditor.json) |

## Policy breakdown

Each policy is made up of statements that allow or deny actions on the S3 bucket. If an action is not allowed, it is denied by default (implicit deny). Using `/app/*` limits a permission to the files in `app/`, while `/*` covers all files in the bucket.

### Developer ([first policy](policies/LabDeveloper.json))

| Statement | Action | What it does |
|---|---|---|
| `ConsoleNavigation` | `s3:ListAllMyBuckets`, `s3:GetBucketLocation` | Allows the developer to see the list of buckets and their regions. |
| `ListLabBucket` | `s3:ListBucket` | Allows the developer to see all contents of the lab bucket. |
| `ReadWriteApp` | `s3:GetObject` | Allows the developer to open files in `app/`. |
| `ReadWriteApp` | `s3:PutObject` | Allows the developer to upload files to `app/`, including overwriting existing ones. |

The developer cannot delete files because the policy does not allow `s3:DeleteObject`. This policy also lets the developer see what is inside `reports/`, which was refined later (see Observations and refinements).

### Auditor ([policy](policies/LabAuditor.json))

| Statement | Action | What it does |
|---|---|---|
| `AuditorFindBuckets` | `s3:ListAllMyBuckets`, `s3:GetBucketLocation` | Allows the auditor to see the list of buckets and their regions. |
| `AuditorListBucket` | `s3:ListBucket` | Allows the auditor to see all contents of the lab bucket. |
| `AuditorReadAllFiles` | `s3:GetObject` | Allows the auditor to open any file in the lab bucket. |
| `AuditorNeverDeletes` | `s3:DeleteObject` (Deny) | Denies deleting files, even if another policy allows it. |

The auditor cannot upload files because the policy does not allow `s3:PutObject`.

## Test results
| Test | Developer permission | Auditor permission |
|---|---|---|
| Open a file in app/ | Allowed | Allowed | 
| Upload a file in app/ | Allowed | Denied | 
| Delete a file in app/ | Denied | Denied | 
| Open a file in reports/ | Denied | Allowed | 
| Upload a file in reports/ | Denied | Denied |  
| Delete a file in reports/ | Denied | Denied | 

## Evidence 
- Screenshots navigating the S3 bucket as the Developer: [Developer Screenshots](Screenshots/DeveloperScreenshots.md)
- Screenshots navigating the S3 bucket as the Auditor: [Auditor Screenshots](Screenshots/AuditorScreenshots.md)

## Observations and refinements
- The original `ListLabBucket` statement allowed `s3:ListBucket` on the whole bucket, so the developer could list all of its contents.
- To apply least privilege further, I split it into two statements with `s3:prefix` conditions. Listing `reports/` is now blocked by an implicit deny.
- The [updated developer policy](policies/LabDeveloperUpdated.json) no longer lets the developer list the contents of `report/`.
- The developer couldn't delete any files including ones they had uploaded, because the policy doesn't allow `s3:DeleteObject`.

## Future improvements
- Turn on S3 versioning so overwritten files can be recovered.
- Use temporary credentials instead of IAM users.


