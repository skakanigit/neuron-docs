# Neuron Tech Stack

## Backend stack

- **Language:** Java 8
- **Build tool:** Maven
- **Dependency injection:** Google Guice
- **Logging:** SLF4J + Log4j
- **JSON:** Gson, Jackson
- **Email parsing:** Apache Mime4j
- **AWS compute:** AWS Lambda
- **AWS deployment:** AWS SAM / CloudFormation
- **Storage:** DynamoDB, S3
- **Search / analytics store:** Amazon Elasticsearch Service / Elasticsearch 6.4
- **NLP / sentiment:** AWS Comprehend
- **Search client:** Jest Elasticsearch client

## Integration stack

- **Gmail integration:** Gmail API, Google OAuth client libraries
- **Outlook integration:** Microsoft Graph SDK
- **OAuth for Outlook:** Apache Oltu OAuth2
- **Identity used in add-ons:** Amazon Cognito

## Frontend stack

### Outlook add-in: `Neuron-AddIn`

- React 16
- TypeScript
- Webpack 4
- Less
- Office UI Fabric React
- AWS Amplify
- Office.js

### Outlook add-in: `My office Add-in`

- JavaScript
- jQuery
- Babel
- Webpack 4
- Office UI Fabric JS
- Office.js

### Gmail add-on

- Google Apps Script
- Gmail Add-on APIs
- OAuth2 Apps Script library

### Marketing website

- Static HTML
- CSS
- JavaScript
- Bootstrap
- Owl Carousel
- Magnific Popup
- WOW.js / animation libraries

## Infrastructure stack

The repository includes AWS infrastructure definitions for:

- VPC and subnets
- Security groups
- NAT instance
- Elasticsearch domain
- DynamoDB tables
- Lambda functions
- IAM roles and permissions
