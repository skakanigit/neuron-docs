# Neuron Setup and Run Guide

## Important context

This appears to be a **legacy codebase**. Some parts may not run cleanly without:

- old cloud resources still existing
- valid AWS credentials
- restored OAuth / Graph / Gmail / Cognito configuration
- dependency pinning compatible with older toolchains

This guide is therefore a **best-effort practical setup guide**, not a guaranteed turnkey installation path.

## Prerequisites

### Local tools

- **Java 8**
- **Maven 3.x**
- **Node.js**
  - Prefer an older LTS release if you hit dependency issues
- **npm**
- **AWS CLI**
- Outlook add-in support in Microsoft 365 / Outlook
- Google Apps Script access for Gmail add-on work

### Cloud dependencies

You will likely need working access to:

- AWS account
- S3 buckets used by the services
- DynamoDB tables
- Elasticsearch domain
- AWS Comprehend
- API Gateway
- Cognito
- Gmail API credentials / auth configuration
- Microsoft Graph / Azure app registration

Without these, some local builds may work but the full product will not.

## Backend build

From the backend parent project:

```bash
cd code/backend/neuronServices
mvn clean install
```

This builds the main Java modules, including:

- `common-neuron`
- `fetcherlambda`
- `gmailconnector`
- `outlookconnector`
- `emailparserlambda`

### Notes

- Use **Java 8**
- Expect dependency-age issues on modern JDKs
- There is no obvious polished local mock/dev profile in the repo

## Backend deployment

The repository includes a helper deployment script:

```bash
cd code/backend
./deploy.sh
```

### What it does

1. Builds the backend modules
2. Creates an S3 bucket
3. Packages the CloudFormation/SAM template
4. Deploys the stack

### Deployment assumptions

The script assumes:

- AWS CLI is installed
- AWS credentials are configured
- The S3 bucket name is globally unique
- Your AWS account has permission to create and deploy the resources

### Caveats

- The script hardcodes:
  - `PROJECT=neuron-3raptors`
  - `BUCKET=$PROJECT`
- Historical infrastructure assumptions in the template may need adjustment before re-use

## Running backend services locally

There is **no clear modern local all-in-one run path** in the repository for the Lambda services.

What is realistic:

- Build the Java modules locally
- Run or test individual classes if you provide the expected cloud dependencies
- Deploy the services to AWS, which appears to be the intended runtime model

To run backend logic meaningfully, you will likely need:

- AWS credentials
- Elasticsearch endpoint configuration
- DynamoDB tables
- S3 whitelist/config objects
- Google and Microsoft auth configuration

## Loader utility

The repo includes a loader script:

```bash
cd code/backend/loader-scripts
./loader.sh
```

This expects:

- `ES_ENDPOINT`
- `CUSTOMER_MASTER_KEY`
- a built JAR named `loader-0.0.1-SNAPSHOT-jar-with-dependencies.jar`

This looks like an operational helper, not the primary entry point for product development.

## Outlook add-in setup: `Neuron-AddIn`

Path:

- `code/frontend/outlook/Neuron-AddIn`

Install:

```bash
cd code/frontend/outlook/Neuron-AddIn
npm install
```

Run/build commands:

```bash
npm run start
npm run build
npm run sideload
npm run validate
```

### Notes

- `npm run start` runs `webpack-dev-server` with HTTPS on port `3000`
- The project expects local certs in `certs/`
- Because of the dependency age, older Node/npm versions may be needed
- Full functionality also depends on backend APIs and auth configuration being available

## Outlook add-in setup: `My office Add-in`

Path:

- `code/frontend/outlook/My office Add-in`

Install:

```bash
cd "code/frontend/outlook/My office Add-in"
npm install
```

Run/build commands:

```bash
npm run start
npm run build
npm run sideload
npm run validate
```

### Notes

- This is the more legacy Outlook add-in
- It uses JS/jQuery rather than React
- A `dist` folder already exists in the repo from previous builds

## Gmail add-on setup

Path:

- `code/frontend/gmail/addon`

This is a **Google Apps Script** project, not a Node app.

Relevant files:

- `neurox.gs`
- `neuronxAppScript.json`

### Typical setup flow

1. Create or import a Google Apps Script project
2. Add the code from `neurox.gs`
3. Apply the manifest settings from `neuronxAppScript.json`
4. Enable the Gmail advanced service
5. Add the OAuth2 Apps Script library
6. Replace environment-specific API/auth values as needed
7. Deploy and test as a Gmail add-on

### Notes

- The script contains historical Cognito and API Gateway values
- Those values will likely need to be replaced in a new environment

## Static website setup

Path:

- `code/frontend/www.kefiilabs.com`

This is a static site and is the easiest part to run locally.

Example:

```bash
cd code/frontend/www.kefiilabs.com
python3 -m http.server 8080
```

Then open:

- `http://localhost:8080`

## Environment/configuration expectations

The codebase relies on environment-specific configuration, including:

- API Gateway URLs
- Cognito values
- Elasticsearch endpoints
- KMS keys
- certificates
- AWS deployment settings

In practice, restoring this project usually means:

- replacing hardcoded historical values
- recreating or restoring AWS resources
- reconfiguring Google/Microsoft auth
- validating Office manifests against your local/dev host
