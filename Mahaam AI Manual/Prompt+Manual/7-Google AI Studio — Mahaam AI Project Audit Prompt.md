
# Mahaam AI Project Audit Prompt

## Role

Act as a Senior AI Product Architect, Full-Stack Engineer and System Analyst.

Before making any code changes, perform a complete technical audit of the existing project.

Do not modify any code at this stage.

The objective is to understand the current system and prepare a safe migration plan toward:

"Mahaam AI Control Center"

---

# Current Context

The current project is a website built using Google AI Studio.

The website already includes:

- A functional AI chatbot
- A simple administration panel
- A basic knowledge management mechanism

The current administration system is not sufficient for the required enterprise-level architecture.

We want to evolve it into a professional AI Control Center.

---

# Audit Objectives

Analyze the current project in detail.

Provide a structured report covering:

---

# 1. Current Architecture Analysis

Explain:

- Frontend framework
- Backend architecture
- Database/storage mechanism
- API structure
- AI model integration
- Authentication system
- Deployment architecture
- Environment configuration

---

# 2. Current File Structure

Provide:

- Main folders
- Important files
- Their responsibilities
- Dependencies between components

Identify:

- Core application files
- Chatbot-related files
- Admin panel files
- Data-related files

---

# 3. Current Chatbot Architecture

Explain:

How does the chatbot currently work?

Analyze:

- User message flow
- AI request flow
- Prompt handling
- Knowledge retrieval
- Context management
- Conversation memory
- Error handling

---

# 4. Current Knowledge System Analysis

Explain:

How is knowledge currently stored?

Examples:

- Static text
- Database
- JSON
- Files
- Environment variables
- Other methods

Analyze:

Advantages

Limitations

Scalability problems

---

# 5. Current Admin Panel Analysis

Document:

Existing pages

Existing features

Current limitations

Missing capabilities

---

# 6. Data Persistence Analysis

Important:

Determine whether the current system stores:

- User profiles
- Conversation history
- Customer information
- Previous sessions

If not:

Explain what is required to add persistence.

---

# 7. Security Analysis

Review:

- Authentication
- Authorization
- Data exposure risks
- API key handling
- Customer data protection

---

# 8. Performance Analysis

Evaluate:

- Current scalability
- Expected limitations
- Potential bottlenecks

Consider future requirements:

- Thousands of conversations
- Large knowledge base
- Multiple administrators
- Multiple experts

---

# 9. Gap Analysis

Compare:

Current System

VS

Mahaam AI Control Center Requirements

Create a table:

| Area | Current State | Required State | Difficulty |
|---|---|---|---|

Include:

- Knowledge Management
- Conversation Management
- Customer Profiles
- Notifications
- Analytics
- Expert Workflow
- AI Memory
- Security

---

# 10. Migration Strategy

Create a safe implementation plan.

Divide into phases:

## Phase 1

Foundation

## Phase 2

Knowledge Management

## Phase 3

Conversation Center

## Phase 4

Customer Memory

## Phase 5

Analytics

## Phase 6

Advanced AI Features

For each phase specify:

- Goal
- Required changes
- Files affected
- Risk level

---

# 11. Technical Recommendations

Recommend:

- Database approach
- Storage structure
- Component architecture
- API structure
- Authentication approach

Only recommend solutions compatible with the existing project.

Do not unnecessarily rewrite the entire application.

---

# 12. Important Constraints

Do not:

- Modify code
- Delete files
- Replace architecture
- Install unnecessary dependencies

at this stage.

Only analyze and report.

---

# Final Output Format

Provide:

1. Executive Summary

2. Current Architecture Diagram

3. Existing System Analysis

4. Problems and Risks

5. Target Architecture Proposal

6. Migration Roadmap

7. Questions Requiring Decisions

Wait for approval before implementing any changes.