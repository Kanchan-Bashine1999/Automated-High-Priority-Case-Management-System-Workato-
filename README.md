# Automated-High-Priority-Case-Management-System-Workato-
This project automates the handling of high-priority cases from Salesforce by integrating with Jira and Slack using Workato.  It ensures that critical cases are tracked, updated, and communicated in real-time without manual intervention.
🔄 Workflow Overview

Salesforce → Workato → Jira → Slack

A new or updated case is detected in Salesforce
System checks if the case priority is High
Searches for an existing issue in Jira
If issue exists → update it
If not → create a new Jira issue
Send notification to Slack
⚙️ Recipe Details
🔹 Recipe Name

[CS] REC 001 | Create / Update Jira Issue for High Priority Cases

🔹 Trigger
App: Salesforce
Event: New/Updated Case
Condition: Priority = High
🔹 Actions
1. Monitor Block
Used for error handling
Ensures failures are captured and managed properly
2. Search Issues in Jira
Checks whether a Jira issue already exists for the case
3. Conditional Logic (IF)
If matching issue exists:
✅ Update existing Jira issue
Else:
🆕 Create new Jira issue
4. Create / Update Jira Issue
Syncs Salesforce case data with Jira
5. Slack Notification
Sends message to Slack channel
Notifies team about:
New issue created OR
Existing issue updated
🛠️ Tools & Technologies Used
Workato (Integration platform)
Salesforce (Case source)
Jira (Issue tracking)
Slack (Team communication)
