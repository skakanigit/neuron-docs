# Neuron Risks and Next Steps

## Known risks and limitations

This repository should be treated as a **legacy production snapshot**, not a polished starter template.

Observed concerns include:

- very old dependency versions
- hardcoded endpoints and environment-specific values
- cloud assumptions throughout the code
- generated build artifacts committed into the repo
- certificates committed into the repo
- secret-like values present in source files
- no single official up-to-date root setup guide

## Recommended onboarding approach

If the goal is to restore or modernize this system, the safest order is:

1. Build the backend Maven modules on Java 8
2. Audit and replace secrets, endpoints, and certificates
3. Stand up AWS infrastructure in a sandbox account
4. Verify DynamoDB, S3, Elasticsearch, and Lambda deployment
5. Test the API layer independently
6. Build and sideload one Outlook add-in
7. Recreate the Gmail add-on environment
8. Modernize dependencies incrementally

## Recommended follow-up work

- Add a root `README` that links to the docs set
- Move secrets and environment-specific values out of source control
- Add environment variable support across services
- Replace deprecated dependencies
- Create a local development workflow with mocks or local emulators
- Remove committed generated build outputs where possible
- Document API request/response shapes

## Summary

Neuron is a multi-service email intelligence platform built on:

- Java 8 + Maven
- AWS Lambda + DynamoDB + S3 + Elasticsearch + Comprehend
- Outlook add-ins, a Gmail add-on, and a static website

The codebase contains meaningful product logic, but restoring it in a new environment will require infrastructure work, credential cleanup, and dependency modernization.
