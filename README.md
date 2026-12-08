# VIIT - AI Admission Enquiry Agent

An AI-powered college admission enquiry and student lead management system built using n8n, Google Gemini, and Google Sheets, with AI-assisted JavaScript for workflow logic.

## Project Overview

This project demonstrates how AI agents and workflow automation can simplify college admission enquiries, answer student questions, collect admission leads, validate student information, and prevent duplicate registrations.

The system uses a Google Sheets-based knowledge base to provide relevant college information and a separate validation workflow to manage student admission enquiries.

## Key Features

- AI-powered admission enquiry chatbot
- English, Telugu, and Roman Telugu language support
- Dynamic Google Sheets knowledge base
- Context-aware conversations using Simple Memory
- Student admission lead collection
- Mobile number and email validation
- Explicit student consent before registration
- Duplicate lead detection and prevention
- Automated student lead storage in Google Sheets
- Structured workflow responses
- Custom chatbot interface
- Privacy and security instructions

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI language model |
| Google Sheets | Knowledge base and lead storage |
| JavaScript (AI-assisted) | Data validation and duplicate detection || Simple Memory | Conversation context |
| CSS (AI-assisted) | Chatbot interface customization |
| GitHub | Version control and project documentation |

## System Architecture

```mermaid
flowchart TD
    A[Student Chat Message] --> B[Google Sheets Knowledge Base]
    B --> C[Aggregate College Data]
    C --> D[AI Agent]
    E[Google Gemini] --- D
    F[Simple Memory] --- D
    D --> G{Admission Lead Requested?}
    G -->|No| H[Answer Student Question]
    G -->|Yes| I[Collect Student Details]
    I --> J{Student Consent}
    J -->|No| K[Do Not Register]
    J -->|Yes| L[Student Lead Validation Workflow]
    L --> M{Valid Details?}
    M -->|No| N[Request Correction]
    M -->|Yes| O[Duplicate Check]
    O -->|Duplicate| P[Already Registered Response]
    O -->|New Lead| Q[Save to Google Sheets]
    Q --> R[Registration Confirmation]
```

## Workflows

### 1. Admission Enquiry Chatbot

File: `admission-chatbot (1).json`

Responsibilities:

- Receive student questions
- Retrieve the latest college knowledge base
- Generate relevant AI responses
- Maintain conversation context
- Collect student admission details
- Request explicit consent
- Call the student lead validation workflow

### 2. Student Lead Validation

File: `student-lead-validation (1).json`

Responsibilities:

- Validate student information
- Verify consent
- Check existing admission leads
- Prevent duplicate registrations
- Save eligible leads to Google Sheets
- Return structured success or error responses

## Student Lead Data

The system manages the following fields:

- Timestamp
- Student Name
- Mobile Number
- Email (Optional)
- Interested Course
- Enquiry
- Consent
- Status

## Installation and Setup

### Prerequisites

- n8n instance
- Google Gemini API credentials
- Google Sheets account
- Google Sheets credentials configured in n8n

### Setup Instructions

1. Clone or download this repository.
2. Import both JSON workflow files into n8n.
3. Configure Google Gemini credentials.
4. Configure Google Sheets credentials.
5. Create a college knowledge base spreadsheet.
6. Create a student admission leads spreadsheet.
7. Configure the spreadsheet references in the workflows.
8. Connect the chatbot workflow to the student lead validation workflow.
9. Publish the workflows.
10. Open the chatbot and test the admission enquiry process.

## Testing and Validation

| Test Scenario | Status |
|---|---|
| Student enquiry conversation | Passed |
| Student information collection | Passed |
| Explicit consent confirmation | Passed |
| Admission lead registration | Passed |
| Duplicate lead detection | Passed |
| Duplicate row prevention | Passed |
| Structured workflow response | Passed |

These results are based on local demonstration tests.

## Privacy and Security

- Student consent is required before lead registration.
- The chatbot is instructed not to collect passwords, OTPs, Aadhaar numbers, or payment credentials.
- Student details are validated before registration.
- Duplicate registration checks are performed before saving.
- AI responses are instructed to use the provided college knowledge base.
- Users must configure their own credentials and spreadsheet references.

Production deployment requires additional security, access control, and privacy testing.

## Future Enhancements

- Automated admission email notifications
- WhatsApp chatbot integration
- Admission analytics dashboard
- CRM integration
- Human agent escalation
- Cloud deployment
- Advanced monitoring and error handling

## Project Purpose

This project was developed as a practical AI automation portfolio project to demonstrate hands-on experience with:

- AI Agent Development
- Workflow Automation
- Prompt Engineering
- AI-assisted Data Validation- API Integration
- Conversational AI
- Lead Management
- Google Sheets Automation

## Disclaimer

This is an educational and portfolio demonstration project. The college knowledge base contains demonstration data and should not be treated as official admission information.

## Author

Hem Kumar

GitHub: https://github.com/Hemkumar0973
