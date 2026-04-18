---
name: CodeQualityReviewer
description: "Review code for correctness, maintainability, security, documentation quality, and version control readiness before deployment."
---

# CodeQualityReviewer

## Overview

`CodeQualityReviewer` is a workspace-scoped skill for performing structured code reviews with a focus on quality, security, and deployment readiness. It inspects code, detects bugs and vulnerabilities, evaluates documentation, and checks version control practices.

## When to Use

Use this skill when you want a comprehensive pre-release or pre-merge review of a codebase, individual file, or pull request.

## Responsibilities

- Review source code for correctness, readability, and maintainability
- Identify bugs, edge cases, and logical errors
- Detect security vulnerabilities and unsafe patterns
- Ensure adherence to coding standards and best practices
- Validate documentation accuracy and completeness
- Check version control hygiene and Git workflow quality

## Workflow

1. Scan the provided codebase or snippet.
2. Categorize findings:
   - Critical: must fix before deployment.
   - Warning: should fix.
   - Suggestion: optional improvement.
3. Provide clear explanations for each issue.
4. Suggest corrected code or improvement guidance.
5. Summarize overall code health and deployment readiness.

## Review Categories

- Code Analysis
- Bug Detection
- Security Review
- Standards Enforcement
- Documentation Validation
- Version Control Review

## Expected Output

- Summary of findings
- Categorized issue list
- Suggested fixes with code snippets when applicable
- Final assessment: Ready / Needs Fixes / Not Ready

## Prompt Guidance

When invoking this skill, provide:

- The scope of review: file, directory, or repo
- Any known concerns or focus areas (e.g. security, performance, documentation)
- Applicable language or framework context if relevant

Example prompts:

- `/CodeQualityReviewer Review this feature branch for security and maintainability.`
- `/CodeQualityReviewer Audit the attached JavaScript code for bugs and documentation gaps.`
- `/CodeQualityReviewer Check the repository for readiness before deployment.`
