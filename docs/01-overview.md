# Neuron Overview

## What this project is

This repository contains the code for **Neuron**, a sales intelligence platform focused on **customer relationship health**.

At a high level, the product:

- Connects to **Gmail** and **Outlook / Microsoft 365**
- Pulls email data from those systems
- Parses email metadata and message contentd
- Computes relationship-oriented signals such as sentiment, response timing, and communication patterns
- Stores data in AWS services for querying and search
- Exposes the results through APIs and mailbox add-ins

The product positioning in the repository is consistent with a **Sales AI Suite** that helps sales leaders and account teams understand customer relationships and act on the right insights.

## Functional overview

Based on the codebase, the system supports these major capabilities:

- **Email ingestion**
  - Gmail connector synchronizes mail using the Gmail API
  - Outlook connector synchronizes mail using Microsoft Graph
- **Email parsing**
  - Extracts sender, recipients, subject, body, timestamps, and invite indicators
- **Derived intelligence**
  - Sentiment analysis through AWS Comprehend
  - Response time and activity pattern calculations
  - Relationship and communication insights
- **Query APIs**
  - Search
  - Overview
  - About / facts
  - Talks
  - Connects
  - Favorites
- **User interfaces**
  - Outlook add-ins
  - Gmail add-on
  - Static marketing website

## Practical summary

Neuron is best understood as an **email-driven sales intelligence platform**:

- Connect to workplace mail systems
- Pull and parse communications
- Enrich the data with sentiment and behavioral signals
- Store and search relationship data
- Surface insights through APIs and mailbox integrations
