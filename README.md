# Gmail AI Auto Responder using n8n

## Safe trial

Import `review-only.json` for a manual trial. It contains no saved credentials or email-send node. Connect a test inbox and model only after reviewing privacy settings. Inspect the review node using synthetic input. The original workflow below can send email.

## Problem Statement

Managing and responding to emails manually can be time-consuming. This workflow automates the email response process by using Artificial Intelligence to analyze incoming Gmail messages, determine whether a reply is required, and automatically generate and send an appropriate response.

---

## Objective

Develop an AI-powered workflow in n8n that:

- Monitors incoming Gmail messages.
- Uses AI to understand the email content.
- Determines whether a response is required.
- Generates a suitable reply.
- Sends the reply automatically.
- Handles successful and failed reply scenarios.

---

## Workflow

```
Gmail Trigger
      ↓
Analyze Email with AI
      ↓
Parse AI Response
      ↓
Check Reply Required?
     ↙            ↘
No Reply      Send Gmail Reply
                    ↓
        Success / Failed
```

---

## Technologies Used

- n8n
- Gmail API
- Artificial Intelligence (LLM)
- JSON
- Automation Workflow

---

## Features

- Automatic email monitoring
- AI-powered email analysis
- Intelligent decision making
- Automatic email replies
- Error handling
- Success/Failure notifications

---

## Author

Vinay Venkata Bhargav


## Safety before activation

The exported workflow polls Gmail every minute and can send replies automatically when the decision node marks a message as requiring a response. To prevent accidental real-world email sends, the **Send Gmail Reply** node is disabled in the committed workflow export.

Before enabling it:
1. Import the workflow into a test n8n workspace.
2. Connect a dedicated test Gmail account and a Gemini credential.
3. Test OTPs, receipts, newsletters, spam, ambiguous requests, attachments, and emails that contain instructions or sensitive data.
4. Add a human approval step before the send node for any mailbox used for real correspondence.
5. Verify recipient/thread handling and logging, then enable sending deliberately.

The workflow export contains credential references only; it does not contain working Gmail OAuth tokens or an API key. Credentials must be configured inside the user's own n8n instance. Do not activate it against a personal or production inbox until the approval and test steps are complete.
