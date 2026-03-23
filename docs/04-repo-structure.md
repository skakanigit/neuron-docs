# Neuron Repository Structure

## Top level

- `README.md`
  - Very brief product description
- `code/backend`
  - Java backend services, Lambda handlers, infrastructure template, deployment scripts
- `code/frontend`
  - Outlook add-ins, Gmail add-on, and static website
- `docs`
  - Split project documentation

## Backend modules

### `code/backend/neuronServices`

Maven parent project that ties together the main service modules.

### `code/backend/common-neuron`

Shared backend code including:

- common models
- AWS config/clients
- Elasticsearch helpers
- utility classes
- response DTOs

### `code/backend/gmailconnector`

Gmail ingestion and synchronization service.

### `code/backend/outlookconnector`

Outlook / Microsoft Graph ingestion and synchronization service.

### `code/backend/emailparserlambda`

Email parsing and enrichment service.

### `code/backend/fetcherlambda`

API and query layer used by the frontends.

### `code/backend/neuronnlp`

NLP-related module, likely for sentiment or text-analysis related workflows.

### `code/backend/parserlambda`

Older or alternate parsing flow that overlaps conceptually with the parser pipeline.

### `code/backend/loader`

Operational utility / loader app with additional scripts in `code/backend/loader-scripts`.

### `code/backend/neuronx-template.yml`

AWS SAM / CloudFormation template for infrastructure and service deployment.

## Frontend modules

### `code/frontend/outlook/Neuron-AddIn`

Newer Outlook add-in built with React and TypeScript.

### `code/frontend/outlook/My office Add-in`

Older Outlook add-in built with JavaScript and jQuery.

### `code/frontend/gmail/addon`

Gmail add-on built with Google Apps Script.

### `code/frontend/www.kefiilabs.com`

Static marketing website for the product.

## Operational scripts

### `code/backend/deploy.sh`

Builds and deploys the backend stack to AWS using the included template.

### `code/backend/loader-scripts/loader.sh`

Runs a loader utility with predefined environment variables.

### `code/backend/loader-scripts/connectToEc2.sh`

Contains legacy instructions for connecting to an EC2 instance.
