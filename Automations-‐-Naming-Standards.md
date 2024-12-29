# Introduction

Our team relies on Zapier to automate workflows across different apps and services. Clear, consistent naming helps us:

* Understand where data comes from and where it’s going.
* Reduce confusion when onboarding new team members.
* Make it easier to review, update, or troubleshoot Zaps.

***

# Automation Naming Conventions

A good rule of thumb is to use a **Source → Action/Outcome** structure (or Source → Destination).
This immediately tells you (and anyone else looking at the Zap) what the Zap is doing and where the data is flowing.

### Format Example

`[Team / Department] - [Source / Trigger] → [Outcome / Destination] - [Short Description]`

### Sample Names

* Marketing - HubSpot → Slack - New Lead Notifications
* Sales - Typeform → Google Sheets - Collect Event Registrations
* Operations - Shopify → QuickBooks - Update Order Invoices

### Why This Works:

* Team / Department: Helps clarify ownership and who the Zap is primarily for.
* Source → Destination: Clearly indicates where data is coming from and where it’s going.
* Short Description: Adds context about why this Zap exists (i.e., the ultimate purpose).

### Keep It Under 60 Characters (If Possible)

Zap names can get truncated in some interfaces, so try to be descriptive but concise. If your naming standard tends to be long, just ensure the most important info (Source → Destination) is front and center.


***


# Step Naming Conventions

Inside each Zap, you’ll have multiple steps (the Trigger step and subsequent Actions).
By default, Zapier and Pabbly will name these based on the app and action, but you should edit them for clarity. Here are some tips:

### Prefix Each Step with Its Order

* Step 1: _Trigger - New Entry in Typeform_
* Step 2: _Filter - Only If Email Field Is Present_  
* Step 3: _Action - Create a New Row in Google Sheets_

### Identify the Purpose

* For triggers, you can say _“Trigger - [What the trigger does]”_.
* For actions, you can say _“Action - [What the action does]”_.
* For filters/paths, say _“Filter”_ or _“Path A/B”_ and what condition is being filtered on.

### Use a Short, Action-Oriented Description

Instead of the default _“Google Sheets - Create Spreadsheet Row”_ you could name it _“Action - Create new lead row in ‘Leads Sheet’”_.
This makes it easier to see at a glance what the step is doing without having to open it.

### Keep Consistency

If you’re going to title a Filter step as _“Filter - [Condition]”_ do it that way every time.
This consistency helps teammates parse the workflow quickly.

# General Best Practices

* **Standardize on Tense:** Use either verb-based action (“Update,” “Create,” “Send”) or noun-based descriptions (“Data Update,” “New Record Creation”)—but be consistent within your team.
* **Use Common Abbreviations Wisely:** If your team frequently uses abbreviations (e.g., CRM, QA), define them in a short team-wide guide so everyone knows what they mean.
* **Document Your Conventions:** Store these guidelines somewhere (e.g., in a README, Wiki, or Confluence) where the entire team can reference them.
* **Review Periodically:** As your organization’s needs change, revisit and refine your naming conventions.
