# Candidate Intake Agents

An HR intake flow built in **UiPath Studio Web** with **Maestro**. Five AI agents read a candidate file from email, check it, save it to **Supabase** through **MCP**, and tell HR the result. A person decides what happens when details are missing.

## How it works

```mermaid
flowchart TD
    A[Newest Gmail message] --> B[Download attachment]
    B --> C[Data Extraction Agent]
    C --> D[Mandatory Field Validation Agent]
    D --> E{All fields present?}
    E -- Yes --> F[DB Writer Agent]
    E -- No --> G[Human review form]
    G -- Approve --> F
    G -- Reject --> H[Missing Fields Notifier Agent]
    F -. MCP tool .-> S[(Supabase)]
    F --> I[Success Notifier Agent]
    H --> J[Email to HR]
    I --> J
```

## The agents

| Agent | Job |
|---|---|
| Data Extraction | Reads the attached file and returns the details as JSON |
| Mandatory Field Validation | Checks whether any required field is missing |
| DB Writer | Saves the candidate to Supabase using an MCP tool |
| Success Notifier | Emails HR when the database is updated |
| Missing Fields Notifier | Emails HR the missing fields when the reviewer rejects |

## Built with

UiPath Studio Web · Maestro · UiPath agents · MCP · Supabase · Gmail (Integration Service)

🎤 I demoed this flow at a UiPath Community session.

## About this repo

This is a write-up of the design. The flow was built and tested with demo data. The UiPath project files are not included.
