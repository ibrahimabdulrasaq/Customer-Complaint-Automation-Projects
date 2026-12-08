# Fully-Automated-AI-Powered-Customer-Complaint-Management-and-Resolution-System

# AI-Powered Customer Complaint Automation Projects

A collection of two customer support automation projects built with **n8n and Google Gemini AI**. These projects demonstrate how AI and workflow automation can help businesses classify customer complaints, route them to the appropriate departments, manage response approvals, and track complaints through resolution.

The projects were developed around practical business scenarios, with each workflow designed to address specific automation requirements.

## Projects Overview

| Project | Description |
|---|---|
| [AI-Powered Customer Complaints Classifier](#1-ai-powered-customer-complaints-classifier) | Classifies customer complaints into relevant categories, identifies multiple-category complaints, flags unclear submissions for human review, and routes complaints to the appropriate departments. |
| [Automated Customer Complaint Management and Resolution System](#2-automated-customer-complaint-management-and-resolution-system) | Extends complaint handling with unique reference IDs, individual issue tracking, automated responses, human approval, and resolution tracking. |

---

# 1. AI-Powered Customer Complaints Classifier

## Overview

Customer complaints can contain different types of issues, making manual classification and departmental assignment time-consuming.

This project addresses that challenge by building an AI-powered complaint classification workflow using n8n and Google Gemini AI.

The workflow receives complaints through a form, analyses the submitted text, identifies the relevant complaint categories, and routes the complaint to the appropriate department. When the AI cannot confidently understand or classify a complaint, it sends an email notification to an administrator for human review.

## Business Problem

A company receives customer complaints through a form. A single submission may contain multiple issues relating to different departments.

The business needs a system that can:

- Read and understand submitted complaints.
- Classify complaints into Billing, Sales, Technical, or Others.
- Identify all applicable categories when a complaint contains multiple issues.
- Distinguish between Single and Mixed complaints.
- Identify unclear or ambiguous complaints that require human review.
- Notify the administrator when a complaint cannot be confidently classified.
- Route classifiable complaints to the relevant departments through email notifications.

## Workflow Architecture

```mermaid
flowchart TD
    A[Customer Complaint Form] --> B[Edit Fields]
    B --> C[Basic LLM Chain]
    C --> D[Google Gemini AI]
    D --> E[Structured Output Parser]
    E --> F{Review Required?}

    F -->|Yes| G[Administrator Review Email]
    F -->|No| H[Split Out Categories]

    H --> I[Switch Node]
    I --> J[Billing Department]
    I --> K[Sales Department]
    I --> L[Technical Department]
    I --> M[Others / General Support]

    J --> N[Department Email Notification]
    K --> O[Department Email Notification]
    L --> P[Department Email Notification]
    M --> Q[Department Email Notification]
```

## How the Workflow Works

### 1. Complaint Submission

Customers submit their details and complaint through an n8n form.

The form captures:

- Customer Name
- Customer Email
- Complaint Description

### 2. Data Preparation

The Edit Fields node organises the submitted information and prepares it for the AI classification process.

### 3. AI-Powered Classification

A Basic LLM Chain connected to Google Gemini AI analyses the complaint.

The AI identifies the applicable complaint categories and determines whether the complaint contains a single issue or multiple issues.

The classification categories are:

| Category | Description |
|---|---|
| Billing | Payments, invoices, subscriptions, incorrect charges, refunds, and billing discrepancies. |
| Sales | Purchases, pricing, orders, product availability, and sales-related services. |
| Technical | Technical faults, system errors, product malfunctions, login problems, and difficulties using a product or service. |
| Others | Clearly identifiable complaints that do not fall under Billing, Sales, or Technical. |

The classification logic also identifies:

- **Single:** One identifiable issue.
- **Mixed:** Two or more distinct issues, including issues belonging to the same category.
- **Needs Review:** Complaints that are vague, incomplete, ambiguous, or contradictory and cannot be confidently classified.

### 4. Structured Output

A Structured Output Parser ensures that the AI returns information in the expected format.

Example output for a mixed complaint:

```json
{
  "categories": ["Billing", "Sales"],
  "complaint_type": "Mixed",
  "review_required": false,
  "review_reason": ""
}
```

Example output for a complaint requiring human review:

```json
{
  "categories": [],
  "complaint_type": "Needs Review",
  "review_required": true,
  "review_reason": "The complaint does not provide sufficient information to identify the specific issue."
}
```

### 5. Human Review Handling

An IF node checks the `review_required` value.

When the value is `true`, the workflow sends an email notification to the administrator containing the customer's details and complaint.

This prevents unclear complaints from being automatically assigned to an inappropriate department.

### 6. Departmental Routing

When the complaint can be classified, it proceeds to a Split Out node, which separates the categories array into individual items.

A Switch node then routes each category to its corresponding departmental branch.

For example, a complaint classified as Billing and Sales produces two category items and follows the corresponding departmental routes.

Each department receives an email notification about the complaint.

## Tools and Technologies

- **n8n:** Workflow automation and orchestration.
- **Google Gemini AI:** Complaint analysis and classification.
- **Basic LLM Chain:** Executes the AI classification prompt.
- **Structured Output Parser:** Structures the AI response.
- **IF Node:** Determines whether human review is required.
- **Split Out Node:** Separates multiple complaint categories.
- **Switch Node:** Routes complaints to the appropriate departments.
- **Gmail:** Sends administrator and departmental notifications.
- **Google Cloud OAuth:** Provides Gmail API authentication.

## Testing and Verification

The project included test scenarios covering:

- Single-category complaints.
- Mixed complaints involving multiple departments.
- Multiple distinct issues belonging to the same category.
- Unclear complaints requiring human review.

Six priority test cases were selected for testing:

| Test Case | Complaint Scenario | Expected Result |
|---|---|---|
| 1 | A customer reports being charged twice for a subscription. | Billing |
| 13 | A customer reports a double charge and asks about the premium package price. | Billing and Sales |
| 16 | A customer reports a double charge, requests a plan upgrade, and reports a payment page error. | Billing, Sales, and Technical |
| 17 | A customer reports a double charge and an unprocessed refund. | Two Billing issues |
| 19 | A customer says something is wrong with their account but provides no details. | Needs Review |
| 20 | A customer refers to an unspecified problem that happened yesterday. | Needs Review |

The administrator review notification was successfully tested. The Split Out configuration was corrected, and the Switch node was tested to confirm that category items could reach their corresponding branches.

The complete end-to-end delivery results for every departmental notification were not established in the project record.

## Key Learning Outcomes

- Working with AI-powered classification in n8n.
- Integrating Google Gemini AI into an automation workflow.
- Using structured output for predictable AI responses.
- Handling single-category and multiple-category classification.
- Implementing human review for uncertain AI outputs.
- Using Split Out and Switch nodes for conditional routing.
- Troubleshooting data structures and node execution paths.
- Designing workflows around actual business requirements.

---

# 2. Automated Customer Complaint Management and Resolution System

## Overview

Building on the complaint classification concept, this project takes customer complaint automation further by managing the process from initial submission to final resolution.

The system receives customer complaints, generates unique complaint references, stores complaint records, separates multiple issues, and routes each issue to the appropriate department.

It also applies different response-handling processes depending on the department. Sales and Technical issues receive AI-generated responses automatically after a short delay, while Billing and General Support issues require staff approval before customer responses are sent.

A separate resolution workflow allows staff to update the status of individual issues. The main complaint is marked as resolved only when all its associated issues have been resolved.

## Business Problem

A single customer complaint may contain several unrelated issues that need attention from different departments.

Simply classifying and forwarding a complaint is not enough when the business also needs to:

- Acknowledge customer submissions.
- Generate complaint reference IDs.
- Store complaints for tracking.
- Separate multiple issues into individual records.
- Maintain the relationship between the main complaint and its individual issues.
- Automate responses for selected departments.
- Require staff approval for sensitive responses.
- Track each issue until it is resolved.
- Confirm final resolution only when all associated issues are completed.

## Workflow Architecture

The solution consists of two connected workflow processes:

1. Complaint Intake, Classification, Routing and Response Handling.
2. Complaint Resolution Logging and Closure.

### A. Complaint Intake and Response Handling

```mermaid
flowchart TD
    A[Customer Complaint Form] --> B[Generate Complaint Reference]
    B --> C[Store Main Complaint]
    C --> D[Send Acknowledgement Email]
    D --> E[AI Complaint Analysis]
    E --> F{Human Review Required?}

    F -->|Yes| G[Human Review Notification]
    F -->|No| H[Split Individual Issues]

    H --> I[Generate Issue References]
    I --> J[Store Individual Issues]
    J --> K[Switch: Department Routing]

    K --> L[Billing]
    K --> M[Technical]
    K --> N[Sales]
    K --> O[Others / General Support]

    L --> P[AI Draft Response]
    P --> Q[Staff Approval]
    Q --> R{Approved?}
    R -->|Yes| S[Send Customer Response]
    R -->|No| T[Manual Follow-Up]

    M --> U[Notify Technical Team]
    U --> V[AI Response]
    V --> W[Wait]
    W --> X[Send Customer Response]

    N --> Y[Notify Sales Team]
    Y --> Z[AI Response]
    Z --> AA[Wait]
    AA --> AB[Send Customer Response]

    O --> AC[AI Draft Response]
    AC --> AD[Staff Approval]
    AD --> AE{Approved?}
    AE -->|Yes| AF[Send Customer Response]
    AE -->|No| AG[Manual Follow-Up]
```

### B. Resolution Logging and Closure

```mermaid
flowchart TD
    A[Resolution Log Form] --> B[Edit Fields]
    B --> C{Issues_Id Empty?}

    C -->|Yes| D[Update Customer Complaint Table]
    C -->|No| E[Update Customer Issues Table]

    E --> F[Get Remaining Unresolved Issues]
    F --> G{Any Unresolved Issues?}

    G -->|Yes| H[Wait for Remaining Issues]
    G -->|No| I[Update Parent Complaint as Resolved]

    D --> J[Merge Resolution Paths]
    I --> J
    J --> K[Send Final Closure Email]
```

## How the Workflow Works

### 1. Customer Complaint Submission

Customers submit their complaints through an n8n form.

The workflow generates a unique complaint reference ID, such as:

`CMP-156`

The main complaint information is stored in the Customer Complaint Table.

The customer also receives an acknowledgement email confirming that the complaint has been received.

### 2. AI-Powered Complaint Analysis

Google Gemini AI analyses the submitted complaint using a Basic LLM Chain and Structured Output Parser.

The AI identifies individual issues, assigns each issue to the appropriate category, and determines whether the complaint requires human review.

The supported categories are:

- Billing
- Sales
- Technical
- Others

Complaints that cannot be confidently understood or classified are directed to human review rather than being automatically routed.

### 3. Individual Issue Separation

For complaints containing multiple issues, the workflow separates the AI-generated issues array using the Split Out node.

Each individual issue receives its own reference ID.

For example:

| Complaint Reference | Issue Reference | Category |
|---|---|---|
| CMP-156 | CMP-156-I1 | Billing |
| CMP-156 | CMP-156-I2 | Sales |
| CMP-156 | CMP-156-I3 | Technical |

This allows each department to handle its assigned issue while retaining the relationship with the original customer complaint.

### 4. Parent-Child Data Tracking

The workflow uses two n8n Data Tables:

**Customer Complaint Table**

Stores the main complaint record.

**Customer Issues Table**

Stores the individual issues extracted from the main complaint.

The relationship between the two tables is maintained through the complaint reference ID (`Complaint_Id`).

This creates a one-to-many relationship in which one main complaint can contain multiple individual issues.

### 5. Departmental Routing

A Switch node routes each individual issue to its assigned department.

The routing structure is:

| Category | Department |
|---|---|
| Billing | Billing Department |
| Technical | Technical Department |
| Sales | Sales Department |
| Others | General Support |

Each department receives the relevant issue information rather than relying on the original mixed complaint to identify its assigned task.

### 6. Department-Specific Response Handling

The workflow applies different response processes depending on the issue category.

**Sales and Technical**

- The relevant department receives an email notification.
- AI generates a response addressing the specific issue.
- A Wait node introduces a short delay.
- Gmail sends the generated response to the customer.

**Billing and Others / General Support**

- AI generates a response draft based on the individual issue.
- The draft is sent to the appropriate staff member for approval using Gmail's Send and Wait for Response functionality.
- An IF node checks the approval result.
- Approved responses are sent to the customer.
- Declined responses are not sent to the customer and are marked for manual follow-up.

The two approval paths are maintained separately so that each department can use its own response instructions, email content, and approval process.

### 7. Resolution Logging

A separate Resolution Log Form allows staff to record the completion of a complaint or an individual issue.

The submitted information is prepared using an Edit Fields node.

An IF node checks whether `Issues_Id` is empty:

- If it is empty, the workflow updates the main complaint record in the Customer Complaint Table.
- If it contains an issue reference, the workflow updates the corresponding record in the Customer Issues Table.

### 8. Checking Outstanding Issues

When an individual issue is updated, the workflow retrieves the associated issue records from the Customer Issues Table.

It checks for records where:

- `Complaint_Id` matches the parent complaint.
- `Status` is not equal to `Resolved`.

An IF node checks whether unresolved issue records remain.

- If unresolved issues exist, the workflow does not close the parent complaint.
- If no unresolved issues remain, the parent complaint is updated to Resolved.

This prevents the main complaint from being marked as resolved while one or more associated issues are still pending.

### 9. Final Customer Closure Email

The parent complaint and individual issue resolution paths are brought together using a Merge node configured in Append mode.

Once the parent complaint has been updated as resolved, Gmail sends the customer a final closure email containing the complaint reference.

The customer receives this confirmation after the system has completed the resolution check.

## Data Structure

The project uses two linked n8n Data Tables.

| Table | Purpose |
|---|---|
| Customer Complaint Table | Stores the main customer complaint and its reference information. |
| Customer Issues Table | Stores the individual issues associated with each main complaint. |

The parent-child relationship is maintained using:

- `Complaint_Id`: Identifies the main complaint.
- `Issues_Id`: Identifies an individual issue associated with the main complaint.

Illustrative relationship:

```text
Customer Complaint
       CMP-156
          |
          |
    ---------------
    |      |      |
    |      |      |
 CMP-156 CMP-156 CMP-156
   -I1     -I2     -I3
    |      |      |
 Billing  Sales Technical
```

## Tools and Technologies

- **n8n:** Workflow automation and orchestration.
- **Google Gemini AI:** Complaint analysis and AI-generated responses.
- **Basic LLM Chain:** Runs the AI classification and response-generation prompts.
- **Structured Output Parser:** Structures the AI classification results.
- **n8n Data Tables:** Stores main complaints and individual issue records.
- **Gmail:** Sends acknowledgements, departmental notifications, approval requests, customer responses, and closure emails.
- **Send and Wait for Response:** Implements human-in-the-loop approval.
- **Docker:** Runs the local n8n environment.
- **ngrok:** Provides external access to the locally hosted n8n instance.

## Testing and Verification

The project involved testing and troubleshooting several workflow components, including:

- AI classification and multi-issue extraction.
- Individual issue reference generation.
- Departmental routing using the Switch node.
- AI-generated customer responses.
- Human approval and decline handling.
- Updating parent and individual issue records.
- Checking for unresolved issues.
- Merging resolution paths.
- Sending the final customer closure email.

The final resolution workflow was executed successfully. The final Gmail node confirmed successful delivery of the closure email, with the execution completing in approximately 6.19 seconds.

A separate partial-resolution test, where one issue remains unresolved while another is completed, was identified as an additional verification check. Its completion was not confirmed in the project record.

## Key Learning Outcomes

- Designing multi-stage AI automation workflows.
- Using AI to identify and separate individual issues from mixed complaints.
- Implementing structured AI outputs.
- Creating parent-child data relationships with n8n Data Tables.
- Generating and maintaining complaint and issue reference IDs.
- Building department-specific automation paths.
- Implementing Human-in-the-Loop approval processes.
- Using Gmail's Send and Wait for Response functionality.
- Managing workflow state through data table updates.
- Implementing conditional resolution checks.
- Using Merge nodes to combine workflow paths.
- Troubleshooting data flow, item handling, and conditional logic.
- Building automation around actual business requirements.

---

# Lessons Across Both Projects

These projects provided practical experience in designing automation around business processes rather than simply connecting nodes.

Some of the major lessons include:

1. **Understand the business requirement first.** The workflow should solve the actual problem the business has identified.
2. **Use structured AI outputs.** Downstream automation depends on receiving predictable data.
3. **Inspect data between nodes.** When a node does not behave as expected, examine its input and output before changing the workflow.
4. **Use human oversight where necessary.** AI should not guess when a complaint cannot be confidently understood, and sensitive responses can require staff approval.
5. **Maintain data relationships.** Individual issues must remain linked to their original complaint and customer.
6. **Track the full process.** A complaint containing multiple issues should not be considered resolved until all associated issues are completed.
7. **Avoid unnecessary complexity.** Build what the business needs rather than adding features simply to make a workflow appear more advanced.

```

The folders above provide an organisational structure for adding the actual workflow exports, screenshots, and supporting documentation.

# Conclusion

These two projects demonstrate the progression from AI-powered complaint classification and departmental routing to a more complete customer complaint management and resolution process.

Through practical implementation with n8n, Google Gemini AI, Gmail, and n8n Data Tables, I explored how AI can be combined with workflow automation to support customer service operations, improve issue handling, introduce human oversight, and maintain visibility over complaint resolution.

**The central lesson: effective automation starts with understanding the business problem and building a solution that meets the actual requirements.**
