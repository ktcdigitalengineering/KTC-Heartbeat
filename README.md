# Autodesk Construction Cloud (ACC) Data Connector

## 1. Project Overview

This project is a Python-based data extraction and integration tool that retrieves construction project data from **Autodesk Construction Cloud (ACC)** using **Autodesk Platform Services (APS) REST APIs**.

The extracted data is transformed into structured CSV files and uploaded back into the corresponding ACC project's Docs folder.

The application supports multiple ACC projects and allows individual export types to be enabled or disabled through a centralized configuration file.

### Supported Data Exports

| Export Type | Description |
|---|---|
| Assets | Extracts project asset information |
| Submittals | Extracts project submittal records |
| Submittal Revisions | Extracts revision information for submittals |
| RFIs | Extracts Requests for Information |
| Issues | Extracts project issues, including assignees and watchers |
| Reviews | Extracts review and approval workflow information |
| Data Connector | Downloads administrative lookup data from ACC |

### High-Level Data Flow

```text
Autodesk Construction Cloud
          |
          v
Autodesk Platform Services (APS)
          |
          v
Python Extraction Scripts
          |
          v
Data Processing and Transformation
          |
          v
CSV File Generation
          |
          v
Upload to ACC Docs
```

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.14 | Application runtime |
| Requests | HTTP requests to APS REST APIs |
| Pandas | CSV generation and data processing |
| Autodesk Platform Services | Authentication and ACC API integration |
| JSON | API responses and configuration |
| CSV | Extracted data storage format |

### Dependencies

Dependencies are maintained in `requirements.txt`.

Install them using:

```powershell
python -m pip install -r requirements.txt
```

---

## 3. Repository Structure

The application follows a four-layer architecture.

```text
Repository/
│
├── config.py
├── requirements.txt
├── token.json
│
├── main_data_connector.py
├── main_assets.py
├── main_submittals.py
├── main_submittals_revision.py
├── main_rfi.py
├── main_issues.py
├── main_reviews.py
│
├── Workflow/
│   ├── asset_export.py
│   ├── submittal_export.py
│   ├── submittal_revision_export.py
│   ├── rfi_export.py
│   ├── issue_export.py
│   └── review_export.py
│
├── Services/
│   ├── asset_api.py
│   ├── categories.py
│   ├── statues.py
│   ├── custom_attributes.py
│   ├── submittals_api.py
│   ├── submittal_revisions_api.py
│   ├── rfi_api.py
│   ├── issues_api.py
│   ├── reviews_api.py
│   └── project_users_api.py
│
├── Modules/
│   ├── auth.py
│   ├── upload.py
│   ├── csv_export.py
│   ├── admin_lookup.py
│   └── logger.py
│
├── Output/
│   └── DataConnector/
│
└── logs/
```

*Note: The structure above highlights the main application components. Additional files and subdirectories may exist in the repository.*

---

## 4. Application Architecture

The application is divided into four main layers.

### 4.1 Main Scripts – Entry Points

The `main_*.py` scripts initiate individual extraction processes.

Responsibilities:

- Authenticate with Autodesk APS.
- Obtain an access token.
- Iterate through configured ACC projects.
- Check whether the corresponding export is enabled.
- Execute the appropriate workflow.

Each data type has its own entry-point script.

### 4.2 Workflow Layer – Process Orchestration

Location: `Workflow/`

The workflow layer coordinates the complete extraction process for each data type.

Typical responsibilities:

1. Retrieve required lookup information.
2. Call the relevant service modules.
3. Collect and process API records.
4. Generate CSV files.
5. Upload the generated files to ACC when applicable.

For example, `Workflow/rfi_export.py` coordinates RFI extraction, user lookup, CSV generation and upload.

### 4.3 Services Layer – API Communication

Location: `Services/`

This layer communicates directly with Autodesk Platform Services REST APIs.

Responsibilities:

- Construct API endpoints.
- Send HTTP requests.
- Handle pagination.
- Process API responses.
- Implement error handling and retries where applicable.
- Return records or lookup dictionaries to the workflow layer.

Each service module generally corresponds to a particular APS API family.

### 4.4 Modules Layer – Shared Utilities

Location: `Modules/`

This layer contains reusable functionality shared across workflows.

| Module | Responsibility |
|---|---|
| `auth.py` | Autodesk OAuth authentication |
| `upload.py` | Upload CSV files to ACC Docs |
| `csv_export.py` | Flatten records and generate CSV files |
| `admin_lookup.py` | Resolve administrative IDs into readable names |
| `logger.py` | Write execution messages to daily log files |

When developing new functionality, reuse existing shared modules wherever possible rather than duplicating their logic.

---

## 5. Configuration – config.py

`config.py` is the central configuration file.

It contains the APS application credentials and the `PROJECTS` configuration.

Each project entry maintains three dictionaries using consistent export-type keys.

### 5.1 exports

Controls whether an export is enabled for a particular project.

Example:

```python
"exports": {
    "assets": True,
    "submittals": True,
    "submittal_revisions": False,
    "issues": True,
    "rfis": True,
    "reviews": True,
    "data_connector": True
}
```

### 5.2 output_files

Defines the local output file paths.

Example:

```python
"output_files": {
    "assets": "output/assets.csv",
    "submittals": "output/submittals.csv",
    "submittal_revisions": "output/submittal_revisions.csv",
    "issues": "output/issues.csv",
    "rfis": "output/rfis.csv",
    "reviews": "output/reviews.csv",
    "data_connector": "Output/DataConnector/"
}
```

### 5.3 target_folders

Defines the destination ACC folder URNs for uploaded CSV files.

Example:

```python
"target_folders": {
    "assets": "folder_urn",
    "submittals": "folder_urn",
    "submittal_revisions": "folder_urn",
    "issues": "folder_urn",
    "rfis": "folder_urn",
    "reviews": "folder_urn",
    "data_connector": "placeholder"
}
```

The examples above are illustrative. Use valid folder URNs and the actual configuration structure when updating the repository.

**Important configuration rules:**

- Every project must contain all required export-type keys in the three dictionaries.
- Missing dictionary keys can cause `KeyError` exceptions.
- Set an export flag to `False` to skip that extraction.
- Project IDs are stored in configuration with the `b.` prefix.
- The Data Connector target folder is not used for uploading.

---

## 6. Authentication

Authentication is implemented in:

`Modules/auth.py`

The application uses Autodesk's three-legged OAuth authentication.

### Authentication Flow

1. Read the saved refresh token from `token.json`.
2. Exchange the refresh token for a new access token.
3. Save the newly issued refresh token.
4. Return the access token to the calling script.
5. Pass the access token to the relevant service modules.

### Token Management

Autodesk rotates refresh tokens during token renewal.

The application must save the latest refresh token to `token.json` to ensure subsequent authentication attempts work.

If the token file is missing or the refresh token is invalid, the application initiates browser-based authentication.

This requires user interaction through the OAuth callback server running at:

```text
http://localhost:8080
```

### Security Requirements

- Never commit `token.json`.
- Never expose APS client secrets.
- Never print access tokens or refresh tokens.
- Do not include credentials in logs or error messages.
- Keep authentication credentials outside publicly accessible repositories.

**Note:** The current implementation obtains one access token per script execution and does not automatically refresh it during a long-running extraction.

---

## 7. Project ID Normalization

ACC project IDs are stored in configuration using the `b.` prefix.

However, different APS endpoints require different project ID formats.

| Service | Project ID Format |
|---|---|
| Data Management / Upload | With `b.` prefix |
| Assets | With `b.` prefix |
| Submittals | Without `b.` prefix |
| Submittal Revisions | Without `b.` prefix |
| RFIs | Without `b.` prefix |
| Issues | Without `b.` prefix |
| Reviews | Without `b.` prefix |
| Project Users | Without `b.` prefix |
| Data Connector | Without `b.` prefix |

Service modules that require an unprefixed ID handle normalization internally.

**Development guideline:** Pass the original project ID from `config.py` into service functions. Do not remove the prefix globally.

When introducing a new service module, verify the project ID format required by its corresponding APS endpoint.

---

## 8. Data Extraction and Lookup Resolution

Autodesk API responses frequently contain IDs instead of readable names.

The application uses two lookup mechanisms.

### 8.1 Project User Lookup

Implemented in:

`Services/project_users_api.py`

Retrieves project user information from ACC and creates ID-to-name mappings.

Used primarily by:

- Submittals
- RFIs
- Issues

The mapping supports both Autodesk user IDs and project user IDs.

### 8.2 Administrative Lookup

Implemented in:

`Modules/admin_lookup.py`

Uses administrative CSV files downloaded by the Data Connector process.

It resolves:

- Users
- Companies
- Roles

This is particularly important for Issues because assignees and watchers may reference different entity types.

The `resolve_assignee(id, type)` method determines the appropriate lookup based on the assigned entity type.

### 8.3 Data Connector Dependency

The Data Connector extraction is a prerequisite for the Issues workflow.

Execution order:

```text
main_data_connector.py
          |
          v
Download administrative datasets
          |
          v
Generate admin CSV files
          |
          v
Modules/admin_lookup.py
          |
          v
main_issues.py
```

If the required administrative CSV files are unavailable, the Issues workflow raises an exception.

The Reviews workflow is more tolerant and can fall back to embedded names and raw IDs.

**Important:** Administrative lookup files represent a point-in-time snapshot. If new users or companies are added to ACC, rerun the Data Connector extraction to update the lookup data.

---

## 9. CSV Generation and Data Flattening

CSV processing is implemented primarily in:

`Modules/csv_export.py`

The purpose of flattening is to convert nested API responses into a tabular format suitable for Excel and downstream data processing.

### Flattening Conventions

- Retain all fields returned by the API, including unknown fields.
- Preserve original ID columns.
- Add readable name columns where lookup information is available.
- Expand custom attributes into individual CSV columns.
- Use attribute names from their definitions where available.
- Use `custom_<id>` when an attribute definition cannot be resolved.
- Serialize remaining nested dictionaries and lists into strings.
- Export files using `utf-8-sig` encoding.

Example:

API response:

```json
{
    "id": "RFI001",
    "title": "Structural Clarification",
    "statusId": "123",
    "createdBy": "456"
}
```

Possible CSV output:

| id | title | statusId | status | createdBy | createdByName |
|---|---|---|---|---|---|
| RFI001 | Structural Clarification | 123 | Open | 456 | John Smith |

Reviews are an exception: `flatten_review` is implemented in `Services/reviews_api.py` and imported by `csv_export.py`.

When modifying CSV logic, preserve the existing flattening conventions to avoid breaking downstream consumers.

---

## 10. Uploading Files to ACC

Implemented in:

`Modules/upload.py`

The upload process uses Autodesk Data Management APIs and a signed S3 upload URL.

### Upload Workflow

1. Locate the target ACC folder.
2. Search for an existing file with the same display name.
3. Create a storage object.
4. Upload the CSV file to the signed S3 URL.
5. Create a new version if the file already exists.
6. Create a new item if the file does not exist.

### File Versioning

The output CSV filename determines the file identity in ACC.

If an export is executed again with the same filename, the application creates a new version of the existing file instead of creating another separate file.

This maintains the version history of exported data within ACC Docs.

---

## 11. Rate Limiting and API Performance

Autodesk APS APIs enforce request limits.

The application uses delays, concurrency limits and retry mechanisms to reduce the risk of rate-limit errors.

### Current Implementation

| Mechanism | Implementation |
|---|---|
| Inter-project delay | `UPLOAD_INTERVAL_SECONDS = 180` |
| Review workflow concurrency | `max_workers = 1` |
| Review workflow pacing | 0.5-second sleep |
| Submittal revision concurrency | `MAX_WORKERS = 5` |
| Retry handling | Selected API service modules |

### Retry Handling

The following modules implement retries for HTTP 429 and 5xx responses:

- `Services/issues_api.py`
- `Services/rfi_api.py`
- `Services/reviews_api.py` – review workflow retrieval

Other service modules generally raise an exception on the first non-200 response.

### Performance Considerations

Some operations require additional API requests for individual records:

- RFIs: One detail request per RFI.
- Reviews: One workflow request per review.
- Submittal Revisions: Individual revision requests using up to five workers.

These additional requests can significantly affect execution time.

Avoid increasing concurrency or removing delays without understanding Autodesk's API rate limits.

---

## 12. Logging

The shared logging utility is:

`Modules/logger.py`

Log files are stored in:

```text
logs/YYYYMMDD.log
```

The logger prints messages to the console and appends them to the corresponding daily log file.

### Logging Coverage

The Assets, Submittals, RFI and Issues extraction workflows use the shared logger.

The Data Connector, Submittal Revisions and most service modules use standard `print()` statements.

Consequently, not all execution messages are captured in the daily log files.

When introducing new logging functionality, prefer the shared logger where appropriate.

Never log credentials, access tokens or refresh tokens.

---

## 13. Installation and Setup

### Prerequisites

- Python 3.14
- Access to the ACC projects being extracted
- Autodesk APS application credentials
- Valid Autodesk OAuth authorization
- Required project folder permissions

### Step 1: Clone the Repository

```powershell
git clone <repository-url>
cd <repository-folder>
```

### Step 2: Install Dependencies

```powershell
python -m pip install -r requirements.txt
```

### Step 3: Configure Autodesk Credentials

Verify the APS client configuration in `config.py`.

Ensure the required OAuth credentials and permissions are available.

### Step 4: Configure Project Settings

Update `PROJECTS` in `config.py`.

Verify:

- Project IDs
- Export flags
- Local output paths
- ACC destination folder URNs

### Step 5: Configure Authentication

Ensure a valid `token.json` exists.

If authentication is required, run the application and complete the browser-based OAuth process.

### Step 6: Verify Repository Root

All scripts must be executed from the repository root.

This is required because:

- `token.json` is resolved relative to the current working directory.
- `logs/` and `output/` paths use relative paths.
- Python imports depend on the repository root being on `sys.path`.

---

## 14. Running the Application

Execute the scripts from the repository root using PowerShell.

| Command | Description |
|---|---|
| `python main_data_connector.py` | Downloads administrative lookup data |
| `python main_assets.py` | Extracts Assets |
| `python main_submittals.py` | Extracts Submittals |
| `python main_submittals_revision.py` | Extracts Submittal Revisions |
| `python main_rfi.py` | Extracts RFIs |
| `python main_issues.py` | Extracts Issues |
| `python main_reviews.py` | Extracts Reviews |

### Recommended Execution Order

For a complete extraction:

```powershell
python main_data_connector.py

python main_assets.py
python main_submittals.py
python main_submittals_revision.py
python main_rfi.py
python main_issues.py
python main_reviews.py
```

The Data Connector should be executed before Issues because the Issues workflow depends on its administrative lookup data.

The remaining extraction scripts can generally be executed independently, subject to their project configuration and authentication requirements.

**Production Warning:** These scripts make live API calls against production ACC projects. Most scripts also upload new CSV file versions. They are not dry-run scripts.

---

## 15. Testing

The repository does not currently use a formal automated testing framework.

The following scripts are manual smoke tests:

```powershell
python test_auth.py
python test_admin_lookup.py
```

These are intended to verify authentication and administrative lookup functionality.

### Important Testing Warning

Do not execute:

```powershell
pytest
```

`test_auth.py` performs the OAuth flow at import time and is not designed as a conventional pytest test module.

When testing changes, consider:

- Using a dedicated test ACC project.
- Using test configuration and credentials.
- Avoiding production uploads.
- Mocking API responses where practical.
- Testing CSV transformations independently of live API calls.

---

## 16. Development Guidelines

Future developers should follow these guidelines when extending the application.

### Adding a New Export Type

A typical new export requires:

1. Add the export flag to `config.py`.
2. Add the corresponding local output path.
3. Add the target ACC folder URN.
4. Create a service module for the relevant APS endpoint.
5. Create a workflow module to orchestrate the extraction.
6. Create a main script to initiate the workflow.
7. Implement CSV flattening and export logic.
8. Integrate the ACC upload process if required.
9. Verify authentication, project ID format and pagination.
10. Test the extraction using an appropriate test environment.

### Modifying Existing API Services

Before modifying a service module, understand:

- The APS endpoint being called.
- Required project ID format.
- Pagination mechanism.
- API response structure.
- Existing retry and error-handling behavior.
- Any rate-limiting requirements.

### Modifying CSV Output

Maintain the existing CSV conventions.

Be particularly careful when changing column names, custom attribute handling or nested-object serialization, as downstream reports may depend on the existing column structure.

### Maintaining Existing Functionality

Some existing implementation details may appear unusual but are relied upon by other modules.

Do not rename or remove existing modules, functions or configuration keys without checking their imports and dependencies.

---

## 17. Known Limitations and Implementation Notes

The following items are important when maintaining this repository.

| Item | Explanation |
|---|---|
| `Services/statues.py` | The filename is misspelled. Existing imports depend on this exact filename. |
| `output/` vs `Output/` | Configuration uses different capitalization from the directory on disk. This works on Windows but may fail on case-sensitive filesystems such as Linux. |
| Placeholder folder URN | The Data Connector target folder contains a placeholder and is not used for uploading. |
| Refresh token rotation | The latest refresh token must be persisted after renewal. |
| Access token lifetime | The application does not refresh the access token during execution. |
| Admin lookup snapshots | Lookup data may become outdated when ACC users or companies change. |
| API retry coverage | Not all service modules implement retries. |
| Sequential processing | Some record-level API operations are intentionally throttled. |
| Logging coverage | Some scripts use `print()` instead of the shared logger. |

---

## 18. Security and Repository Maintenance

The repository contains sensitive project information and Autodesk credentials.

The following files and directories require particular attention:

- `config.py` – APS client credentials.
- `token.json` – OAuth refresh token.
- `Output/` – Extracted project and administrative data.
- `logs/` – Execution logs that may contain project information.

Before committing changes:

- Verify that credentials and tokens are not included.
- Do not commit live project data unless explicitly authorized.
- Do not expose user emails, company information or other sensitive project data.
- Review changes to `.gitignore`.
- Avoid logging sensitive authentication information.

---

## 19. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Authentication failure | Expired or invalid refresh token | Complete OAuth authentication again |
| Browser does not return to application | OAuth callback issue or port 8080 unavailable | Check localhost callback configuration |
| `KeyError` in configuration | Missing export, output or folder key | Verify all three dictionaries in `config.py` |
| Project not found | Incorrect project ID format | Check endpoint-specific ID requirements |
| HTTP 401 | Invalid or expired access token | Reauthenticate |
| HTTP 403 | Insufficient permissions | Check APS scopes and ACC project access |
| HTTP 404 | Incorrect endpoint, project ID or resource ID | Verify API request parameters |
| HTTP 429 | API rate limit exceeded | Review delays, concurrency and retry behavior |
| Issues export fails | Missing administrative lookup files | Run `main_data_connector.py` first |
| CSV names contain raw IDs | Lookup data missing or outdated | Refresh project users or Data Connector data |
| CSV not uploaded | Incorrect target folder URN or insufficient permissions | Verify destination folder and upload access |
| Import errors | Script executed outside repository root | Run from the repository root |

---

## 20. Important Reminders for Future Developers

Before making changes, remember:

1. Always execute scripts from the repository root.
2. Understand the existing four-layer architecture before adding functionality.
3. Preserve the configuration structure across all projects.
4. Pass original project IDs to service functions and let the services normalize them.
5. Run Data Connector before Issues.
6. Preserve existing CSV column and flattening conventions.
7. Respect Autodesk API rate limits.
8. Avoid unnecessary changes to shared authentication and upload functionality.
9. Never expose or commit live credentials and refresh tokens.
10. Treat every main extraction script as a production operation unless a safe testing mechanism has been explicitly implemented.

---

## 21. Project Summary

This repository provides a configurable Python integration between Autodesk Construction Cloud and CSV-based data reporting.

Its modular architecture separates API communication, extraction workflows, data transformation and file uploads, allowing individual data types to be maintained and extended independently.

Future development should prioritize:

- Reliability of API communication.
- Consistent data transformation.
- Accurate ID-to-name resolution.
- Safe authentication and credential management.
- Respect for API rate limits.
- Maintainability and reuse of existing modules.
- Safe testing without unintended production changes.

**The main principle when maintaining this application is to preserve the existing extraction pipeline while keeping new functionality modular, reusable and consistent with the established architecture.**

## 22. Issues


## 23. Developer Logs
4/12/2026 - Enable dataconnectors for BD202, SGHP2A, HDBTGP5A, CR206, CR211, LWD and assets for LWD, scheduled dataconnectors to run on the 1st of the month
