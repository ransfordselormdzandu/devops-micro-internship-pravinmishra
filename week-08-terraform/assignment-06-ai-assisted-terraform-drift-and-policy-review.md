# Assignment 6 — AI-Assisted Terraform Drift and Policy Review

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Student Details

**Full Name:** Ransford Selorm Dzandu
**GitHub Repository/Folder URL:** https://github.com/ransfordselormdzandu/devops-micro-internship-pravinmishra/blob/main/week-08-terraform/assignment-06-ai-assisted-terraform-drift-and-policy-review.md

---

## Purpose

Build a read-only Terraform drift and policy review workflow using Bash, Terraform plan data, `jq`, Claude Code, a reusable `/tf-drift-review` Skill, and a `PreToolUse` safety hook.

The workflow must follow this pattern:

```text
Gather Evidence
  --> Analyze with Agentic AI
  --> Human Reviews and Acts
  --> Verify the Result
```

The `/tf-drift-review` Skill and `tf-drift-check.sh` must never run `terraform apply`, `terraform destroy`, or commands using `-auto-approve`.

---

# Task 1 — Confirm the Clean Baseline and Create the Workspace

## Goal

Confirm that your Terraform configuration and deployed infrastructure are currently aligned before building the drift-review workflow.

## Evidence

### Screenshot 1 — Clean Terraform Plan

Add a screenshot of `terraform plan` showing no pending changes.

![alt text](screenshots/06_01.png)

---

### Screenshot 2 — Assignment Workspace

Add a screenshot of the folder structure showing `AI Assignment/`, `reports/`, and the Terraform project.

![alt text](screenshots/06_02.png)

## Questions

### 1. What does `No changes` tell you about the current relationship between Terraform and the deployed infrastructure?

"No changes" means the deployed infrastructure matches the configuration defined in Terraform. Terraform has not detected any differences that require creating, modifying, or deleting resources.

### 2. Why is a clean baseline important before introducing a test change?

A clean baseline gives us a reliable starting point. It helps us identify changes caused by our test rather than confusing them with existing differences. This makes it easier to detect drift and verify that our checks are working correctly.

---

# Task 2 — Create Project Context and Safety Rules in `CLAUDE.md`

## Goal

Provide Claude Code with clear project context, evidence requirements, and safety boundaries.

## Evidence

### Screenshot 3 — Project Context and Safety Rules

Add a screenshot of `CLAUDE.md` open in VS Code showing the Project Overview, Review Workflow, Safety Rules, and Output Rules.

![alt text](screenshots/06_03_a.png)
![alt text](screenshots/06_03_b.png)
![alt text](screenshots/06_03_c.png)
![alt text](screenshots/06_03_d.png)

## Questions

### 1. Why should Claude receive project-specific rules about what counts as valid evidence?

Project-specific rules help Claude understand which files, reports, and checks are reliable sources of evidence. This reduces incorrect assumptions and ensures its decisions are based on the actual project requirements.

### 2. Why must the human remain responsible for running `terraform apply`?

The human must remain responsible because `terraform apply` makes real changes to infrastructure and could cause service disruptions, data loss, or unexpected costs. Human approval ensures that changes are reviewed and authorized before execution.

### 3. Which rule prevents Claude from declaring a change safe without evidence?

The evidence-based decision rule prevents Claude from declaring a change safe without proof. Claude must review the Terraform drift report and plan evidence before making a recommendation. If evidence is missing or insufficient, it must not assume the change is safe.

---

# Task 3 — Build the Terraform Drift and Policy Check Script

## Goal

Create a Bash script that gathers Terraform plan evidence and checks it for destructive actions and unsafe ingress rules.

## Evidence

### Screenshot 4 — Script Variables and Checks Array

Add a screenshot of the top section of `tf-drift-check.sh` showing the variables and `checks` array.

![alt text](screenshots/06_04.png)

---

### Screenshot 5 — Destructive-Action and Open-Ingress Checks

Add a screenshot showing `check_destructive_actions` and `check_open_ingress`, including the `jq` checks.

![alt text](screenshots/06_05.png)

---

### Screenshot 6 — Script Validation and Permissions

Add a screenshot showing successful `bash -n` and `ls -l` output.

![alt text](screenshots/06_06.png)

## Questions

### 1. What does `terraform plan -detailed-exitcode` return for exit codes `0`, `1`, and `2`?

- Exit code 0: The plan completed successfully, and no changes are required.
- Exit code 1: An error occurred while generating the plan.
- Exit code 2: The plan completed successfully, but changes are pending.

### 2. Why is Terraform plan JSON easier and safer to automate against than parsing human-readable Terraform output?

Terraform plan JSON provides structured data that scripts can reliably read and analyse. It reduces errors caused by changes in human-readable formatting and makes it easier to identify resource actions and security risks.

### 3. What type of resource action does `check_destructive_actions` search for?

It searches for destructive resource actions, particularly resources that Terraform plans to delete or replace.

### 4. Why does finding a `delete` action also help detect replacements?

A replacement involves destroying an existing resource and creating a new one. Terraform therefore includes a delete action as part of the replacement, making it important to detect delete actions when checking for destructive changes.

### 5. Why must this script never run `terraform apply`?

The script is designed to inspect and report infrastructure changes, not execute them. Running `terraform apply` could modify or destroy real resources without human approval. Keeping it read-only ensures that the human remains responsible for approving and executing infrastructure changes.

---

# Task 4 — Run the Script Against the Clean Baseline

## Goal

Verify that the review workflow reports a healthy result against your clean Terraform environment.

## Evidence

### Screenshot 7 — Healthy Baseline Report

Add a screenshot of the drift script output showing your full name and a `HEALTHY` result.

![alt text](screenshots/06_07.png)

---

### Screenshot 8 — Baseline Script Exit Code

Add a screenshot showing the captured script exit code `0`.

![alt text](screenshots/06_08.png)

## Questions

### 1. What is the Overall Status of your baseline?

The Overall Status was FAIL because the Terraform plan detected pending changes and an ingress rule that would expose access to 0.0.0.0/0 or *.

### 2. Which evidence proves there are currently no pending Terraform changes?

The Terraform plan must return exit code 0 and report that no changes are required. The report should also indicate that no resources need to be created, modified, or deleted.

### 3. Was `reports/tfplan.json` created? Explain why or why not.

Yes. The file `reports/tfplan.json` was created because the drift-check script generated and saved the Terraform plan in JSON format for further inspection and automated policy checks.

---

# Task 5 — Create and Run the `/tf-drift-review` Claude Code Skill

## Goal

Turn the Bash evidence-gathering workflow into a reusable Agentic AI review process.

## Evidence

### Screenshot 9 — `/tf-drift-review` Skill Configuration

Add a screenshot of `SKILL.md` showing the frontmatter, allowed tools, and safety rules.

![alt text](screenshots/06_09.png)

---

### Screenshot 10 — Clean Agentic AI Review

Add a screenshot of `/tf-drift-review` showing the clean `HEALTHY` result.

![alt text](screenshots/06_10.png)

## Questions

### 1. Why does this Skill have `Bash`, `Read`, and `Grep`, but not `Write`?

The Skill only needs Bash to run the drift-check script and Read and Grep to inspect the results. It does not need Write because it should not modify project files or infrastructure configuration.

### 2. Why is manual invocation useful for this type of high-impact infrastructure review?

Manual invocation ensures that the human deliberately starts the review when needed. This provides better control over infrastructure checks and prevents unexpected or automatic execution of high-impact operations.

### 3. Which part of the workflow is deterministic Bash automation?

Running `tf-drift-check.sh`, generating the Terraform plan, converting it into JSON, and performing automated policy checks are the deterministic Bash automation parts of the workflow.

### 4. Which part requires Claude's reasoning?

Claude's reasoning is required to interpret the drift report and plan evidence, explain potential risks, identify the impact of flagged changes, and recommend the next step for the human operator.

### 5. Why is this workflow better than simply asking Claude, “Is my infrastructure safe?”

This workflow is better because Claude bases its assessment on actual Terraform plan results and structured evidence rather than guesses. It combines automated checks with human-readable analysis, making the review more consistent, reliable, and safer.

---

# Task 6 — Introduce a Controlled Difference and Detect It

## Goal

Create a safe, intentional difference and confirm that Terraform and Claude detect and explain it.

## Evidence

### Screenshot 11 — Controlled Difference

Add a screenshot of the controlled change you introduced, with sensitive details hidden.

![alt text](screenshots/06_11.png)

---

### Screenshot 12 — Detected Difference and Risk Assessment

Add a screenshot of `/tf-drift-review` showing the detected difference and risk assessment.

![alt text](screenshots/06_12.png)

---

### Screenshot 13 — Detected Drift Report

Add a screenshot of `drift-detected-report.txt` showing your full name and the `WARN` or `FAIL` result.

![alt text](screenshots/06_13.png)

## Questions

### 1. What change did you introduce?

I introduced a change to an ingress security rule in the Terraform configuration that would allow access from 0.0.0.0/0 or *.

### 2. Was it true infrastructure drift or a Terraform configuration change?

It was a Terraform configuration change rather than true infrastructure drift because the change was introduced in the configuration and detected by Terraform during the planning process.

### 3. What Terraform plan evidence proves that a change is pending?

The Terraform plan returned exit code 2 using `terraform plan -detailed-exitcode`. This indicates that the plan completed successfully but detected pending infrastructure changes.

### 4. Was the action an update, deletion, replacement, or security-rule change?

It was a security-rule change involving an ingress rule that would expose access to 0.0.0.0/0 or *. The report also confirmed that no resource deletions or replacements were detected.

### 5. What did Claude recommend?

Claude should recommend reviewing and resolving the unsafe ingress rule before considering any infrastructure changes. The change should not be applied until the security risk has been addressed and the evidence reviewed.

### 6. Why should you review the recommendation before taking action?

Claude's recommendation is based on its analysis of the available evidence, but it may not understand every project requirement or business need. Human review ensures that the proposed action is appropriate, secure, and does not introduce unnecessary risks or costs.

---

# Task 7 — Add a `PreToolUse` Hook to Block Unsafe Apply Attempts

## Goal

Add a Claude Code safety control that prevents `terraform apply` from running through Claude Code when the most recent drift report contains:

```text
Overall Status: FAIL
```

## Evidence

### Screenshot 14 — `PreToolUse` Safety Hook

Add a screenshot of `.claude/settings.json` showing the `PreToolUse` safety hook.

![alt text](screenshots/06_14.png)

---

### Screenshot 15 — Blocked Apply Attempt

Add a screenshot of Claude Code showing the blocked `terraform apply` attempt.

![alt text](screenshots/06_14.png)

## Questions

### 1. What is the difference between the `/tf-drift-review` Skill and the `PreToolUse` hook?

The `/tf-drift-review` Skill performs a detailed review of Terraform drift reports and plan evidence, while the `PreToolUse` hook automatically checks Bash commands before execution and blocks `terraform apply` when the drift report has a FAIL status or is missing or invalid.

### 2. Which component performs analysis?

The `/tf-drift-review` Skill performs the analysis by using Claude's reasoning to interpret Terraform reports, identify risks, and recommend the next steps.

### 3. Which component enforces the safety gate?

The `PreToolUse` hook enforces the safety gate by checking the latest drift report and denying `terraform apply` when the report indicates FAIL or cannot be verified.

### 4. Why does the hook inspect the existing report rather than making an infrastructure decision itself?

The hook is designed to enforce a simple, predictable safety rule rather than perform complex infrastructure analysis. It relies on the existing drift report to make a consistent decision about whether to block the command.

### 5. Why is a deterministic guard useful for high-impact commands?

A deterministic guard provides consistent and automatic protection against unsafe actions. It reduces the risk of accidental infrastructure changes and ensures that high-impact commands are checked against predefined safety rules before execution.

---

# Task 8 — Resolve the Difference and Verify the Final State

## Goal

Resolve the detected difference intentionally, verify the infrastructure returns to the intended state, and document the complete review process.

## Evidence

### Screenshot 16 — Human-Reviewed Resolution

Add a screenshot of the human-reviewed resolution or `terraform apply` output where applicable.

![alt text](screenshots/06_16.png)

---

### Screenshot 17 — Final Healthy Review

Add a screenshot of the final `/tf-drift-review` showing `HEALTHY`.

Add your screenshot here.

---

### Screenshot 18 — Saved Reports

Add a screenshot of `ls -lah reports` showing both:

- `drift-detected-report.txt`
- `resolved-report.txt`

Add your screenshot here.

---

### Screenshot 19 — Drift Review Summary

Add a screenshot of `drift-review-summary.md` showing all required sections and your full name.

Add your screenshot here.

## Terraform Drift Review Summary

### 1. Change Introduced

Explain the controlled change you introduced.

State whether it was:

- True infrastructure drift, or
- A Terraform configuration change

Write your answer here.

### 2. Evidence Collected

Describe the Terraform plan evidence and affected resource.

Write your answer here.

### 3. Risk Assessment

Explain the risk identified by the Bash check and Claude Code.

Write your answer here.

### 4. Human-Approved Action

Explain the action you reviewed and executed manually.

Write your answer here.

### 5. Verification

Explain the evidence proving the environment returned to the intended state.

Write your answer here.

### 6. Safety Decision

Explain why Claude was allowed to gather and analyze evidence but not automatically perform infrastructure-changing actions.

Write your answer here.

### 7. Agentic Loop Mapping

Explain how your workflow followed:

```text
Gather --> Analyze --> Human Act --> Verify
```

Write your answer here.

## Questions

### 1. What action did you execute to resolve the difference?

Write your answer here.

### 2. Did you review `terraform plan` before taking action?

Write your answer here.

### 3. What evidence proves the environment is now aligned?

Write your answer here.

### 4. Why is a second drift review required after the fix?

Write your answer here.

### 5. What could go wrong if an AI agent automatically applied every detected Terraform change?

Write your answer here.

### 6. In one sentence, explain the difference between asking an AI chatbot “Is my infrastructure okay?” and using this evidence-based Agentic AI workflow.

Write your answer here.

---

# LinkedIn Post — Mandatory

## Goal

Publish a LinkedIn post in your own words describing:

- The Terraform drift-and-policy review workflow you built
- The Bash evidence-gathering script
- The Claude Code `/tf-drift-review` Skill
- The controlled difference you introduced
- How the workflow identified the risk
- How the `PreToolUse` hook acted as a safety gate
- Why human review remained part of the process
- One lesson you learned about reviewing `terraform plan`

Include a screenshot of the detected change and a screenshot of the final `HEALTHY` review in your post.

Suggested tags:

```text
#DMIByPravinMishra #Terraform #AgenticAI #ClaudeCode #DevOps
```

## LinkedIn Evidence

### LinkedIn Post URL

Add your LinkedIn post URL here.

### Published LinkedIn Post Screenshot — Mandatory

Add a screenshot of the published LinkedIn post here.

---

# Required Assignment Files

Confirm that the following files are included in your GitHub repository:

- `CLAUDE.md`
- `AI Assignment/tf-drift-check.sh`
- `.claude/skills/tf-drift-review/SKILL.md`
- `.claude/settings.json` containing the safety hook
- `reports/drift-detected-report.txt`
- `reports/resolved-report.txt`
- `drift-review-summary.md`

---

# Submission Instructions

- Complete Tasks 1–8 in sequence.
- Include Screenshots 1–19 exactly as specified.
- Answer every question under Tasks 1–8 in your own words.
- Complete all seven sections of the Terraform Drift Review Summary.
- Include the GitHub repository/folder URL containing the assignment files.
- Include your full name in the required reports and screenshots.
- Include the LinkedIn post URL and a screenshot of the published LinkedIn post.
- Do not expose access keys, passwords, tokens, account IDs, private keys, Terraform secrets, or other sensitive information.
- Review all screenshots carefully and hide or redact sensitive details where necessary.

---

# Completion Checklist

- [ ] Confirmed a clean Terraform baseline
- [ ] Created the required assignment workspace
- [ ] Created or updated `CLAUDE.md`
- [ ] Added project context and safety rules
- [ ] Created `tf-drift-check.sh`
- [ ] Added my full name to the report
- [ ] Validated the Bash script
- [ ] Made the script executable
- [ ] Used `terraform plan -detailed-exitcode`
- [ ] Used Terraform plan JSON
- [ ] Used `jq` to inspect destructive actions
- [ ] Used `jq` to inspect unsafe ingress
- [ ] Confirmed the baseline returns `HEALTHY`
- [ ] Created `/tf-drift-review`
- [ ] Restricted the Skill to appropriate tools
- [ ] Confirmed the Skill remains read-only
- [ ] Confirmed the Skill never runs `terraform apply`
- [ ] Confirmed the Skill never runs `terraform destroy`
- [ ] Introduced a controlled detectable difference
- [ ] Correctly identified whether it was true drift or a configuration change
- [ ] Saved `drift-detected-report.txt`
- [ ] Added the `PreToolUse` safety hook
- [ ] Verified the hook blocks `terraform apply` when the report is `FAIL`
- [ ] Reviewed the Terraform evidence before resolving the change
- [ ] Performed any infrastructure-changing action manually
- [ ] Ran the drift review again after resolution
- [ ] Confirmed the final status is `HEALTHY`
- [ ] Saved `resolved-report.txt`
- [ ] Completed `drift-review-summary.md`
- [ ] Mapped the workflow to `Gather --> Analyze --> Human Act --> Verify`
- [ ] Included all 19 numbered screenshots
- [ ] Answered all required questions
- [ ] Published the required LinkedIn post
- [ ] Added the LinkedIn post URL and screenshot
- [ ] Included the GitHub repository/folder URL
- [ ] Confirmed that no sensitive information is exposed

---

*This submission is part of the DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
