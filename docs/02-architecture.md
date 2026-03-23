# Neuron Architecture

## High-level architecture

```mermaid
flowchart LR
    A["Gmail"] --> B["Gmail Connector Lambda"]
    C["Outlook / Microsoft 365"] --> D["Outlook Connector Lambda"]

    B --> E["Email Parser Lambda"]
    D --> E

    E --> F["DynamoDB"]
    E --> G["Elasticsearch"]
    E --> H["AWS Comprehend"]

    I["Whitelist / config in S3"] --> B
    I --> D
    I --> E

    J["Fetcher Lambda / API Gateway"] --> F
    J --> G

    K["Outlook Add-ins"] --> J
    L["Gmail Add-on"] --> J
    M["Static Website"] --> K
    M --> L
```

## Main flow

### 1. Email ingestion

The system ingests mail from:

- Gmail through the Gmail connector
- Outlook / Microsoft 365 through the Outlook connector

These connectors run as AWS Lambda handlers and manage synchronization state such as:

- history IDs
- page tokens
- user or audit sync modes

### 2. Email parsing and enrichment

After mail is retrieved, the parser pipeline:

- parses MIME email content
- extracts structured fields
- computes derived metrics
- runs sentiment analysis on message content

The parser stores structured results for downstream search and analytics use cases.

### 3. Storage and querying

Parsed and enriched data is stored in AWS-backed services:

- **DynamoDB**
  - structured records
  - favorites
  - recent searches
- **Elasticsearch**
  - search and query-oriented data access
- **S3**
  - whitelist/config inputs used by the sync and parsing flows

### 4. Product-facing APIs

The fetcher/API Lambda is the main user-facing query layer. It exposes routes such as:

- `/search`
- `/about`
- `/talks`
- `/connects`
- `/overview`
- `/favorite`

These APIs appear to back the add-ins and other product experiences.

## Component responsibilities

### Gmail connector

Responsible for:

- authenticating to Gmail
- retrieving message data
- deciding full versus partial synchronization behavior
- loading whitelist data from S3
- sending email content into the parser flow

### Outlook connector

Responsible for:

- authenticating to Microsoft Graph
- running user-level or audit-level synchronization
- loading whitelist data from S3
- sending content into parsing and storage flows

### Email parser

Responsible for:

- MIME parsing
- extracting:
  - sender/recipient metadata
  - subject
  - body
  - timestamps
  - invite indicators
- computing:
  - response-time style metrics
  - sentiment signals
  - relationship metadata

### Fetcher/API layer

Responsible for:

- serving search and insight endpoints
- formatting responses used by frontends
- reading stored data and search indexes

## User-facing surfaces

### Outlook add-ins

These appear to surface relationship intelligence inside Outlook, such as:

- account/customer context
- search and overview data
- relationship insights

### Gmail add-on

This provides a contextual Gmail experience using Apps Script, OAuth, and calls into the Neuron API layer.

### Marketing site

The static website presents the product and its key features for external users.
