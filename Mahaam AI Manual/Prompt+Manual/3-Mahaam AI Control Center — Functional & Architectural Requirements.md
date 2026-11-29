
# Mahaam AI Control Center
## Functional & Architectural Requirements
### Version 1.0

## Project Objective

The current chatbot administration panel is too simple for the level of AI assistant we are building.

The existing architecture is essentially a single knowledge input area.

Our objective is **NOT** to improve that panel.

Our objective is to transform it into a professional **Enterprise AI Control Center** capable of managing the knowledge, behavior, conversations and operational intelligence of Mahaam AI.

The chatbot itself is only one component of this system.

The Control Center becomes the operational brain behind the AI assistant.

The redesign must preserve the current chatbot functionality while replacing the administration architecture with a scalable and modular system.

The architecture must be designed based on the complete Mahaam AI Operating Manual (33 sections).

---

# General Design Principles

The Control Center must be:

- Professional
- Enterprise-grade
- Clean
- Modular
- Scalable
- Fast
- Easy to maintain
- Ready for future expansion

Avoid creating:

- Large text areas
- Long configuration pages
- Confusing settings
- Technical interfaces designed only for developers

The panel should be designed for business administrators.

---

# Main Modules

The Control Center should include at least the following modules.

---

# 1. Dashboard

The first page should present the overall health of the AI system.

Display information such as:

- Total conversations
- New conversations
- Active conversations
- Pending conversations
- Expert requests
- Knowledge modules
- Recently updated knowledge
- Missing knowledge alerts
- AI system status
- Expert availability
- AI confidence indicators

This dashboard should function as the operational home page.

---

# 2. Knowledge Management Center

This is the most important module.

The current single knowledge box must be completely replaced.

Knowledge must become structured.

Organize knowledge into dedicated modules such as:

- Brand Identity
- Company Profile
- Vision & Mission
- Values
- Company History
- Capabilities
- International Experience
- Medical Programs
- Legal Programs
- Business Programs
- Tourism Programs
- Audience Playbooks
- Service Playbooks
- Decision Engine
- Opportunity Discovery Engine
- FAQ Intelligence
- Scenario Library
- Conversation Rules
- Sensitive Topics
- Prompt Rules
- Countries
- Organizations
- Partnerships
- Internal Guidelines
- Updates
- Version History

Each knowledge item should support:

- Title
- Category
- Tags
- Description
- Main Content
- Audience
- Visibility
- Priority
- Version
- Status
- Owner
- Last Update
- Notes

Knowledge should be searchable and filterable.

---

# 3. Conversation Center

Every visitor should automatically receive a conversation profile.

The system should maintain complete conversation history.

For every visitor store:

- Title (Dr., Engineer, Lawyer, Manager, etc.)
- Full Name
- Mobile Number
- Email (optional)
- Occupation
- Organization (optional)
- Country
- Date of first contact
- Last activity
- Number of conversations

Every conversation should include:

- Date
- Time
- AI generated summary
- Hidden intent detected
- Opportunity signals
- Suggested next action
- Assigned expert (if applicable)

Administrators should first see only summaries.

Full conversations should open only when requested.

---

# 4. Conversation Timeline

Each customer must have a chronological timeline.

Example:

2026-11-20

Interested in Germany

↓

2026-12-04

Medical congress questions

↓

2027-01-18

Family planning discussion

↓

2027-03-01

Requested expert consultation

This timeline should allow both AI and administrators to understand the relationship history instantly.

---

# 5. Smart Visitor Registration

The chatbot should NOT ask for personal information immediately.

Instead:

The AI should first create engagement.

After the user becomes involved in the conversation, the AI should politely request:

- Professional title
- Name
- Mobile number

Suggested wording:

"In order to preserve your conversation history and allow our experts to continue assisting you if the connection is interrupted, please provide your title, name and mobile number."

The AI should continue the conversation even if the visitor decides not to provide the information.

---

# 6. Expert Communication

The chatbot must support escalation to human experts.

Visitors should be able to continue the conversation with Mahaam experts.

The system should display expert availability.

Examples:

🟢 Online

🟡 Busy

⚪ Offline

If no expert is available, display an appropriate message explaining that the request has been received and will be reviewed as soon as possible.

---

# 7. Notifications

Administrators should receive notifications for important events.

Examples:

- New conversation
- Returning customer
- Expert requested
- High-value lead detected
- Conversation waiting for review
- Knowledge conflict
- AI error
- Escalated conversation

Whenever possible, send email notifications as well.

---

# 8. AI Generated Conversation Summary

After every conversation, the AI should automatically generate an internal summary.

Example:

Visitor is an orthopedic surgeon.

Interested in Germany.

Owns a private clinic.

Has family-related future planning concerns.

Recommended expert:

Medical Development Team.

These summaries should be optimized for administrators and experts.

---

# 9. Analytics

Create management dashboards displaying:

- Most requested countries
- Most requested services
- Most common occupations
- Most frequent user questions
- Most common hidden intentions
- Conversation trends
- Returning visitor statistics
- Expert transfer statistics
- Average conversation duration
- Conversation completion rate
- AI confidence trends

The objective is not website analytics.

The objective is organizational intelligence.

---

# 10. Knowledge Gap Detection

The system should detect missing knowledge automatically.

Example:

If many users ask about Portugal but no structured knowledge exists,

The system should notify administrators:

Knowledge Gap Detected

Topic:

Portugal

Questions:

43

Recommendation:

Create Knowledge Module

---

# 11. Conversation Quality Analysis

Each conversation should receive an internal quality report.

Examples:

- AI Confidence
- Intent Detection
- Opportunity Detection
- Knowledge Coverage
- Expert Transfer Needed
- Conversation Completion

These scores are internal only.

Visitors must never see them.

---

# 12. Internal Expert Notes

Administrators and experts should be able to add private notes.

Example:

Customer appears serious.

Interested in France instead.

Wife is a physician.

Follow up next week.

These notes must never be visible to visitors.

---

# 13. Follow-up Reminders

Administrators should be able to define reminders.

Examples:

- Tomorrow
- 3 Days
- One Week
- Two Weeks
- One Month
- Custom Date

---

# 14. AI Memory

One of the most important features.

The AI should remember previous conversations.

When the same visitor returns,

The AI should naturally continue the conversation from previous interactions.

It should remember:

- previous interests
- previous questions
- previous discussions
- previous expert referrals

without repeating unnecessary questions.

---

# 15. Security

The Control Center must support multiple administrator roles.

Example:

Super Admin

Administrator

Senior Expert

Expert

Viewer

Permissions should be configurable.

---

# 16. Future Expansion

The architecture must be designed to support future integration with:

- CRM
- Lead Management
- Business Intelligence
- Customer Journey
- Workflow Automation
- Multilingual AI
- Voice AI
- WhatsApp
- Telegram
- Email
- Calendar
- External APIs

Do not implement these systems now.

Only design the architecture so they can be integrated later without redesigning the entire application.

---

# Final Requirement

This project is **NOT** about creating another chatbot.

It is about creating the operational control center for Mahaam AI.

The final architecture should feel like an enterprise software platform rather than a chatbot settings page.

Preserve existing chatbot functionality.

Redesign the administration architecture completely.

Use the attached Mahaam AI Operating Manual (33 sections) as the primary knowledge source and architectural foundation.

Do not simplify the concepts contained in the manual.

Build the system in a way that the AI consistently follows those principles from the very first user interaction.