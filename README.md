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


## Test results
| Test | Developer permission | Auditor permission |
|---|---|---|
| Open a file in app/ | Allowed | Allowed | 
| Upload a file in app/ | Allowed | Denied | 
| Delete a file in app/ | Denied | Denied | 
| Open a file in reports/ | Denied | Allowed | 
| Upload a file in reports/ | Denied | Denied |  
| Delete a file in reports/ | Denied | Denied | 

## Evidence .
- Screenshots navigating the S3 bucket as the Developer: [Developer Screenshots](Screenshots/DeveloperScreenshots.md)
- Screenshots navigating the S3 bucket as the Auditor: [Auditor Screenshots](Screenshots/AuditorScreenshots.md)

## Observations and Refinements 
- 's3:ListLabBucket' allows for the entire content of the bucket to be listed for the developer.
- To further implement the principle of least privilege, access to this list was denied with implicit deny. This was achieved by splitting the s3:ListLabBucket into two parts with their own conditions 
- The updated policy script is shown [here](policies/LabDeveloperUpdated.json)
- The developer no longer has access to the listing of contents within report/.


