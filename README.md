# IAM Least Privilege Lab via AWS

## Goal
Create an S3 bucket with 2 folders (objects), and provide two users, an auditor and a developer, the appropriate access and permissions to each one based on their role.


## Setup
- One private S3 bucket in eu-west-2, with Block Public Access on.

- Two folders: `app/` and `reports/`, both containing a dummy text file.

| Group | User | Policy |
|---|---|---|
| Developers | dev-james | [LabDeveloper](policies/LabDeveloper.json) |
| Auditors | auditor-jonathan | [LabAuditor](policies/LabAuditor.json) |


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
Screenshots from the Developer interacting with 'app/': [DeveloperScreenshots](Screenshots/DeveloperScreenshots.md)

## Observations 
dev couldnt delete files they had uploaded themselves.


