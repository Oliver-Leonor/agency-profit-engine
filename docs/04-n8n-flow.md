# n8n Workflow – Profit Engine SDR

This document describes the initial automation workflow built in n8n.

The goal is to convert lead data into structured objects that can be sent to GoHighLevel.

---

# 1. Workflow Structure

Manual Trigger

↓

Mock Lead Input (Set Node)

↓

Normalize Payload (Code Node)

↓

Create/Update Contact (GHL API)

↓

Create Opportunity (GHL API)

---

# 2. Mock Lead Input

Test data used for development:

First Name: John  
Last Name: Carter  
Email: john@acmeroofing.com  
Phone: 954-555-0199  

Company: Acme Roofing  
Website: https://acmeroofing.com  

Lead Source: Apollo  
Industry: Roofing  
Location: Florida  

Offer: AI SDR setup  
Pain Point: Slow lead follow-up  

Research Summary:
Local roofing company with service pages and clear contact CTA

Personalization Hook:
Noticed they emphasize storm damage response

Instantly Campaign:
Roofing-Test-01

Outreach Status:
New

---

# 3. Normalize Payload Node

Purpose:

Convert flat lead data into structured objects.

Input:

Flat lead object.

Output:

{
  "contact": { ... },
  "opportunity": { ... }
}

Contact stores company metadata.

Opportunity stores pipeline data.

---

# 4. Contact Object

Contains:

firstName  
lastName  
email  
phone  
companyName  
companyWebsite  
leadSource  
industry  
location  
offer  
painPoint  
researchSummary  
personalizationHook  
instantlyCampaign  
outreachStatus

---

# 5. Opportunity Object

Contains:

name  
pipeline  
stage  
status  
opportunityValue  
outreachStageNote  
lastOutreachDate  
emailVariant  
replySummary  
qualificationStatus

---

# 6. API Integration Plan

n8n will call GoHighLevel API endpoints:

Upsert Contact

POST
/contacts/

Create Opportunity

POST
/opportunities/

Authentication:

Bearer token via Private Integration Token.

---

# 7. Future Workflow Expansion

Apollo Lead Export
↓

Gemini Website Research

↓

Claude Personalization

↓

Instantly Campaign Launch

↓

GHL Reply Tracking

↓

AI Qualification

↓

Calendar Booking