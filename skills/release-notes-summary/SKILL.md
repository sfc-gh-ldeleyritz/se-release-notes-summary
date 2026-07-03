---
name: release-notes-summary
description: "Parse Snowflake release notes and summarize top updates for AEs. Use when: release notes, new features, what's new, product updates, AE updates, field enablement. Triggers: release notes, new features, what's new in snowflake, updates for AEs, latest releases."
---

# Release Notes Summary for AEs

Parse Snowflake release notes and generate concise, non-technical summaries of the most exciting updates for Account Executives.

## Workflow

### Step 1: Fetch Release Notes

Fetch the Snowflake release notes page:
```
https://docs.snowflake.com/en/release-notes/all-release-notes?bundle=true
```

Use web_fetch to extract the text content.

### Step 2: Identify Top Updates

Scan for the most recent **Feature Updates** (not driver/connector releases or bug fixes). Prioritize:
- Generally Available (GA) announcements
- New AI/ML capabilities
- New platform capabilities (new database types, new integrations)
- Features that simplify customer workflows
- Features that expand what customers can do in Snowflake

Default to 3 updates unless the user specifies a different number.

### Step 3: Format Output

For each update, write in this exact format:

```
## [Number]. **[Feature Name]** ([Date])

**What it is:** [One sentence — plain English, no jargon]

**Why it's cool:** [2-3 sentences max. Explain the customer benefit AND why this differentiates Snowflake. Do NOT name specific competitors. Focus on what customers couldn't do before or what required separate tools/vendors.]
```

## Writing Guidelines

- Use short, simple sentences
- Avoid technical jargon (no "DDL", "DML", "API", "SDK" etc.)
- Focus on business value, not technical details
- Frame differentiation positively ("Snowflake now offers X") not negatively ("Competitors don't have X")
- If a feature is "baked in" or "native", highlight that it means no extra setup/vendor/cost

## Example Output

## 1. **Cortex Code in Snowsight** (March 9, 2026)

**What it is:** An AI assistant built right into Snowflake's web interface that helps write SQL, build notebooks, explore data, and manage accounts.

**Why it's cool:** Customers no longer need to be SQL experts — they just ask questions in plain English and the AI writes the code. It's baked in natively, no extra setup, no extra vendor, no separate AI tool to buy and integrate.

## Stopping Points

- None — this skill runs end-to-end and presents final output.

## Output

A concise, AE-ready summary of top Snowflake releases. Ready to share in Slack, email, or team meetings.
