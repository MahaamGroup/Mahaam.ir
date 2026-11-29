
# Mahaam AI Control Center
## UI / UX Design System
### Version 1.0

---

# Objective

The Control Center must feel like a modern enterprise platform.

It should not resemble:

- a chatbot configuration page
- a CMS
- a developer dashboard
- a database management tool

It should feel like the operational command center of Mahaam AI.

Every screen should help administrators understand:

- What is happening?
- What requires attention?
- What should be done next?

---

# Overall Navigation

The left sidebar should contain only the primary modules.

Recommended structure:

```
Dashboard

Conversations

Customers

Experts

Knowledge Center

Decision Engine

Scenario Library

FAQ Intelligence

Analytics

Notifications

Settings
```

Avoid deep nested menus whenever possible.

---

# Dashboard Design

The dashboard should answer the following questions immediately.

## System Health

- AI Status
- Knowledge Status
- Expert Status
- Pending Requests

---

## Today

- New Conversations
- Active Conversations
- Returning Visitors
- Expert Requests

---

## Insights

- Most Requested Topics
- Most Requested Countries
- Most Common Occupations
- Emerging Trends

---

## Alerts

- Knowledge Gaps
- AI Errors
- Waiting Conversations
- Unanswered Requests

---

# Conversation Center

This page should be the operational heart of the platform.

Layout:

Left side:

Conversation list

Right side:

Conversation details

Summary

Customer profile

Timeline

Expert notes

Suggested actions

Never force administrators to scroll through hundreds of messages before understanding the conversation.

---

# Customer Profile Layout

Display customer information as cards.

Example:

Professional Identity

Relationship History

Current Interests

Conversation Timeline

Hidden Opportunities

Expert Assignment

Internal Notes

Follow-up

---

# Conversation Summary

Always display the AI-generated summary first.

Only then allow administrators to expand the complete conversation.

Default state:

Collapsed.

---

# Knowledge Center

Knowledge should never appear as one large document.

Instead display independent knowledge modules.

Each module should display:

Title

Category

Owner

Last Update

Status

Version

Priority

Buttons:

View

Edit

History

Duplicate

Archive

---

# Scenario Library

Display scenarios as cards.

Each card should include:

Scenario Name

Audience

Purpose

Last Updated

Status

Selecting a card opens the full scenario.

---

# Analytics

Analytics should focus on management.

Avoid technical charts only.

Examples:

Conversation Trends

Lead Trends

Knowledge Usage

Opportunity Trends

Frequently Asked Questions

Emerging Interests

Returning Visitors

Expert Load

Knowledge Coverage

---

# Notifications

Display notifications by priority.

Critical

High

Normal

Resolved

Unread notifications should be visually distinct.

---

# Search

Global search should be available everywhere.

Search across:

Knowledge

Conversations

Customers

Experts

Scenarios

FAQ

Notes

---

# Filters

Every list should support filters.

Examples:

Date

Occupation

Country

Conversation Status

Expert

Knowledge Category

Priority

---

# Visual Language

Design principles:

Minimal

Professional

Quiet

Readable

No unnecessary decorations.

Avoid excessive colors.

Avoid oversized icons.

Use whitespace generously.

---

# Responsive Design

The Control Center should work well on:

Desktop

Laptop

Tablet

Mobile (read-only mode is acceptable for most management pages)

---

# Dark Mode

Support both Light and Dark themes.

Administrators should be able to switch manually.

---

# Performance

The interface should remain responsive even with:

100,000+ conversations

10,000+ knowledge items

Thousands of customers

Avoid loading everything at once.

Use lazy loading and pagination where appropriate.

---

# Accessibility

Use clear typography.

Consistent spacing.

Readable contrast.

Keyboard navigation where practical.

Avoid relying on color alone to convey meaning.

---

# Final UX Principle

The administrator should always feel that the platform is:

Organized.

Predictable.

Calm.

Professional.

The interface should reduce cognitive load.

The system should explain itself.

The administrator should never wonder where information is located or what action should be taken next.

Every screen should answer one simple question:

"What is the most useful thing the administrator needs to know or do right now?"