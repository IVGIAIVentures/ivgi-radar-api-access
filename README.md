# ivgi-radar-api-access
Public documentation for the IVGI AI Ventures Radar Reddit API access request.
# IVGI AI Ventures — Radar

Radar is a low-volume, read-only market-intelligence system developed by IVGI AI Ventures.

## Purpose

Radar identifies recurring operational problems discussed publicly by professionals in fields such as:

- Industrial maintenance
- Manufacturing
- Reliability
- PLC and automation
- Facility maintenance

The system supports evidence-based market research before product-development decisions are made.

## Planned Reddit API Use

Radar is requesting approved OAuth access to Reddit's Data API.

The application will:

- Read public posts and limited public metadata.
- Search only a defined set of professional subreddits.
- Operate at low request volume.
- Respect Reddit API rate limits and policies.
- Produce internal aggregated research reports.
- Preserve links to original Reddit discussions.

The application will not:

- Post, comment, vote, message, or moderate.
- Profile Reddit users.
- Infer sensitive personal information.
- Train AI or machine-learning models using Reddit content.
- Sell, sublicense, or redistribute Reddit content.
- Provide a searchable copy of Reddit posts or comments.

## Data Handling

Before the Reddit integration is activated, Radar will implement controls to:

- Retain raw Reddit content only for the minimum processing period.
- Remove raw content within a planned maximum of 48 hours.
- Avoid storing unnecessary user-identifying information.
- Respect content deletion and removal requirements.

## Project Status

Radar is currently a working prototype.

The Hacker News collector is operational. Reddit collection remains disabled until official API approval and OAuth credentials are received.

## Source Code

The production source-code repository is private. Source code can be provided directly to Reddit for compliance review upon request.
