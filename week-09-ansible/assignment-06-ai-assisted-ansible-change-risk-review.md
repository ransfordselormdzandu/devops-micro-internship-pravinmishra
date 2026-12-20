# Assignment 6 — AI-Assisted Ansible Change Risk Review

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will build an AI-assisted Ansible risk-review workflow using `ansible-playbook --check --diff`, Bash scripting, and Claude Code.

You will review possible server changes before applying them, classify risky tasks, and keep the final apply decision under human control.

---

# Task 1 — Confirm EpicBook Connectivity and Create the Workspace

## Goal

Confirm that your previous EpicBook Ansible project is working before creating the risk-review automation.

### Evidence

#### Screenshot 1 — Output of `ansible web -i inventory.ini -m ping`

![alt text](screenshots/06_01.png)

---

#### Screenshot 2 — Output of `ansible-playbook -i inventory.ini site.yml --syntax-check`

![alt text](screenshots/06_-02.png)

---

#### Screenshot 3 — Output of `pwd` and `find . -maxdepth 4 -type d | sort`

![alt text](screenshots/06_03.png)

---

### Notes

Answer the following in your own words:

**1. What proves that Ansible can reach your EpicBook VM?**

Ansible successfully connected to my EpicBook VM when I ran the ping module. The output returned SUCCESS and pong, confirming that SSH connectivity and Ansible communication with the remote server were working

---

**2. Why should you confirm playbook syntax before building a risk-review script?**

Confirming the playbook syntax helps identify errors in the Ansible configuration before building the risk-review script. This ensures the script is testing a valid playbook rather than reporting problems caused by syntax errors. It also makes the risk-review results more reliable.

---

# Task 2 — Create Project Context and Safety Rules in CLAUDE.md

## Goal

Create a `CLAUDE.md` file that tells Claude Code how this project must behave.

### Evidence

#### Screenshot 4 — `CLAUDE.md` open in VS Code or terminal showing the safety rules

![alt text](screenshots/06_04.png)

---

### Notes

Answer the following in your own words:

**1. Why should Claude Code have project-specific safety rules?**

Project-specific safety rules guide Claude Code on what it is allowed and not allowed to do within the project. They help prevent accidental changes to infrastructure, protect important configuration files and ensure Claude only performs the tasks it has been authorised to do.

---

**2. Why should the human run the real Ansible playbook manually?**

The human should run the real playbook manually because applying changes to a server can affect a live application. Reviewing the dry-run results first allows the human to understand the risks, approve the changes and remain responsible for the final decision.

---

**3. Which rule prevents Claude Code from applying changes automatically?**

The rule that prevents Claude Code from applying changes automatically is that it must only perform read-only reviews using Ansible check mode (--check --diff). It must not execute a real Ansible playbook or apply infrastructure changes. Only the human can approve and run the actual deployment.

---

# Task 3 — Ask Claude Code to Plan the Risk Review

## Goal

Use Claude Code to produce a read-only plan before writing the Bash script.

### Evidence

#### Screenshot 5 — Claude Code showing the four-category risk-classification plan

![alt text](screenshots/06_05.png)
![alt text](screenshots/06_05_b.png)

---

### Notes

Answer the following in your own words:

**1. Which part of this task represents the Gather phase?**

The Gather phase is when the Bash script runs the Ansible playbook in check mode (--check --diff) and collects information about the changes that would happen on the server without actually applying them.

---

**2. Which part represents the Analyze phase?**

The Analyze phase is when Claude Code reviews the generated report, identifies potentially risky changes and explains their possible impact on the server. It helps the human understand the risks before making a decision.

---

**3. How did you verify Claude Code did not create or edit files?**

I verified this by checking the project files and confirming that Claude Code only read the existing files and reviewed the reports. I also checked that the playbook, roles and other configuration files had not been modified during the review.

---

# Task 4 — Build the Ansible Risk Review Script

## Goal

Create a Bash script that runs an Ansible dry run and classifies risky changes.

### Evidence

#### Screenshot 6 — Top section of `ansible-check-review.sh` showing `full_name`, `playbook_path`, `inventory_path`, and the `checks` array

![alt text](screenshots/06_06.png)

---

#### Screenshot 7 — Middle section showing `extract_changed_tasks` and `check_tasks_matching_pattern`

![alt text](screenshots/06_07.png)
![alt text](screenshots/06_07_b.png)

---

#### Screenshot 8 — Bottom section showing the loop, summary, and exit behavior

![alt text](screenshots/06_08_a.png)
![alt text](screenshots/06_08_b.png)

---

#### Screenshot 9 — Output of `bash -n ansible-check-review.sh` and `ls -l ansible-check-review.sh`

![alt text](screenshots/06_09.png)

---

### Notes

Answer the following in your own words:

**1. What is stored in the `changed_tasks` array?**

The changed_tasks array stores the names of Ansible tasks that are expected to make changes to the server during a real playbook run.

---

**2. Which function finds changed tasks from the Ansible output?**

The extract_changed_tasks() function finds and collects the changed tasks from the Ansible output.

---

**3. Why does the script use `--check --diff`?**

It uses --check to preview the changes without applying them and --diff to show the differences between the current configuration and the proposed changes. This helps identify potential risks before making changes to the server.

---

**4. Why does the script use different exit codes for healthy, warning, and failed results?**

Different exit codes make it easier to identify the result of the review and determine what action is needed. A healthy result means no major issues were found, a warning means there are changes that need human attention, and a failed result means the check encountered an error or could not complete successfully. Other tools can also use these codes to respond appropriately.

---

# Task 5 — Run the Baseline Dry-Run Review

## Goal

Run the script against your current EpicBook playbook and confirm the baseline risk status.

### Evidence

#### Screenshot 10 — Output of `./ansible-check-review.sh`

![alt text](screenshots/06_10.png)

---

#### Screenshot 11 — Output of `echo "Captured Exit Code: $script_exit_code"` and `cat reports/ansible-risk-report.txt`

![alt text](screenshots/06_11.png)

---

### Notes

Answer the following in your own words:

**1. What was the overall status of your baseline run?**

The overall status was FAIL because the Ansible dry run detected one failed task in the playbook. The review also identified a task that would make a change to the server, so the results needed further investigation before applying changes.

---

**2. Did any tasks report `changed`?**

Yes. One task was reported as changed: common : Update apt package cache. This means Ansible expected the task to make a change during the actual playbook execution.

---

**3. Were any changed tasks flagged as risky?**

No specific high-risk task was identified in the baseline run. However, the package cache update was flagged for review because it would make a change. There were no detected service restart, firewall, user/sudo or removal changes in that baseline.

---

**4. What does the script exit code mean?**

The script returned exit code 2, which indicates that the review found a failure or serious issue that requires attention. In this run, the playbook recap showed failed=1, so the script marked the overall result as FAIL.

---

# Task 6 — Create and Run the Claude Code Skill

## Goal

Turn the Bash script into a reusable Claude Code skill called `/ansible-risk-review`.

### Evidence

#### Screenshot 12 — `SKILL.md` showing the frontmatter, allowed tools, and safety rules

![alt text](screenshots/06_12_a.png)
![alt text](screenshots/06_12_b.png)

---

#### Screenshot 13 — Claude Code output after running `/ansible-risk-review`

![alt text](screenshots/06_13.png)

---

### Notes

Answer the following in your own words:

**1. Why does this skill allow `Bash`, `Read`, and `Grep`?**

These tools allow Claude Code to run the risk-review script, read the generated reports and search for important information. They give Claude the ability to inspect and analyse evidence without needing to change the project.

---

**2. Why does this skill not allow file editing?**

File editing is not allowed to prevent Claude Code from accidentally modifying the Ansible playbook, roles, inventory or other configuration files. The purpose of the skill is to review changes, not to make or apply them.

---

**3. What part is handled by Bash?**

Bash handles the execution of the Ansible dry run using --check --diff, collects the output, identifies changed tasks, checks for risky operations and generates the risk report.

---

**4. What part is handled by Claude Code?**

Claude Code reads and interprets the risk report, explains the possible impact of the detected changes and provides recommendations to help the human make an informed decision.

---

**5. Why is this better than asking Claude Code if the playbook is safe without giving it evidence?**

This approach is better because Claude Code bases its analysis on actual Ansible output rather than making assumptions about the playbook. It provides evidence of potential changes and risks, making the review more reliable and helping the human make safer decisions before applying changes.

---

# Task 7 — Introduce a Controlled Risky Change and Let the Skill Catch It

## Goal

Add a small controlled risky change in your lab playbook and confirm the script and Claude Code catch it before applying.

### Evidence

#### Screenshot 14 — The added risky task inside the role file

![alt text](screenshots/06_14.png)

---

#### Screenshot 15 — Output of `./ansible-check-review.sh`

![alt text](screenshots/06_15.png)

---

#### Screenshot 16 — Claude Code `/ansible-risk-review` output showing the risky finding

![alt text](screenshots/06_16.png)

---

#### Screenshot 17 — Output of `cat reports/risky-change-report.txt`

![alt text](screenshots/06_17.png)

---

### Notes

Answer the following in your own words:

**1. Which risk category did the added task fall into?**

The added task fell under the removal risk category because it was designed to remove the temporary EpicBook risk test file from the server.

---

**2. What evidence proves the task would change something?**

The Bash risk report identified common : Remove temporary EpicBook risk test file as a changed task and flagged it as a risky removal. The report also showed that two tasks would make changes during the real playbook run.

---

**3. Did Claude Code apply the playbook?**

No. Claude Code only reviewed the Bash report and explained the potential risks. The actual playbook execution was performed manually by the human.

---

**4. Why is it important that Claude Code only analyzed the risk?**

It is important because applying infrastructure changes without human approval could cause unexpected problems or affect the running application. Keeping Claude Code in a read-only role ensures that the human remains responsible for approving and applying changes.

---

**5. Which phase of the Agentic Loop is represented by the Bash report?**

The Bash report represents the Gather phase because it collects information about the proposed Ansible changes and provides evidence for Claude Code to analyse.

---

# Task 8 — Apply as the Human, Verify, and Write the Change Summary

## Goal

Review the risky-change report, apply the playbook manually as the human operator, and verify the result.

### Evidence

#### Screenshot 18 — Output of the real playbook run showing the final recap with `failed=0`

![alt text](screenshots/06_18.png)

---

#### Screenshot 19 — Output of `ansible web -i inventory.ini -m ping`

![alt text](screenshots/06_19.png)

---

#### Screenshot 20 — Second `/ansible-risk-review` output after applying the change

![alt text](screenshots/06_20.png)

---

#### Screenshot 21 — Output of `ls -lah reports`

![alt text](screenshots/06_21.png)

---

#### Screenshot 22 — `change-summary.md` showing all required sections and your Full Name

![alt text](screenshots/06_22.png)

---

### Notes

Answer the following in your own words:

**1. What command did you run to apply the change for real?**

ansible-playbook -i inventory.ini site.yml

---

**2. Who made the final decision to apply the playbook?**

I made the final decision as the human operator after reviewing the risk report. Claude Code only analysed the proposed changes and did not apply them.

---

**3. What evidence proves the VM is still reachable?**

ansible web -i inventory.ini -m ping

---

**4. Why should the risk review be run again after applying?**

The risk review should be run again to check the server's state after the changes have been applied. It helps confirm whether the expected changes were completed and whether any unexpected changes or remaining issues need attention.

---

**5. What could go wrong if an AI agent applied Ansible changes automatically?**

An AI agent could apply an incorrect or risky change without proper human approval. This could remove important files, change firewall rules, interrupt services or make the application unavailable. Keeping a human responsible for the final decision helps prevent these problems.

---

# LinkedIn Post Required

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://www.linkedin.com/posts/ransfordselormdzandu_automation-is-powerful-but-in-devops-knowing-share-7540398156476338176-fQaA/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAEwl7_QBxhr73Ja5tGLqw7xByGHiHbrAk08

---

#### Screenshot — Published LinkedIn post

![alt text](screenshots/linkedin-assignment-06-AI-assisted.png)

---

# Required Files

Confirm that the following files are included in your GitHub repository or assignment folder:

- [ ] `CLAUDE.md`
- [ ] `ansible-check-review.sh`
- [ ] `.claude/skills/ansible-risk-review/SKILL.md`
- [ ] `reports/risky-change-report.txt`
- [ ] `reports/post-apply-report.txt`
- [ ] `change-summary.md`

---

# Submission Instructions

- Add all required screenshots in your submission.
- Full Name must be visible in required screenshots and reports.
- All required notes must be answered clearly.
- Do not expose SSH private keys, passwords, cloud credentials, database credentials, or secret environment variables.
- Add your GitHub repository or folder URL inside this document.

---

# Completion Checklist

- [ ] Task 1: EpicBook connectivity confirmed and workspace created
- [ ] Task 2: `CLAUDE.md` created with safety rules
- [ ] Task 3: Claude Code produced a read-only risk-review plan
- [ ] Task 4: `ansible-check-review.sh` created and syntax checked
- [ ] Task 5: Baseline dry-run review completed
- [ ] Task 6: Claude Code `/ansible-risk-review` skill created and tested
- [ ] Task 7: Controlled risky change introduced and detected
- [ ] Task 8: Human applied the change and verified the result
- [ ] Risky-change report saved
- [ ] Post-apply report saved
- [ ] Change summary completed
- [ ] All screenshots added
- [ ] All notes answered
- [ ] LinkedIn post published
- [ ] LinkedIn post URL added
- [ ] No sensitive information exposed

---

## About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra and The CloudAdvisory, focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## Resources

- DMI Official Website: [https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme](https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme)
- University: [https://university.pravinmishra.com?utm_source=github&utm_medium=readme](https://university.pravinmishra.com?utm_source=github&utm_medium=readme)
- Discord Community: [https://discord.pravinmishra.com?utm_source=github&utm_medium=readme](https://discord.pravinmishra.com?utm_source=github&utm_medium=readme)
- Blog: [https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme](https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme)
- YouTube Playlist: [https://www.youtube.com/playlist?list=PLFeSNDtI4Cho](https://www.youtube.com/playlist?list=PLFeSNDtI4Cho)
- Pravin Mishra LinkedIn: [https://www.linkedin.com/in/pravin-mishra-aws-trainer/](https://www.linkedin.com/in/pravin-mishra-aws-trainer/)
- CloudAdvisory LinkedIn: [https://www.linkedin.com/company/thecloudadvisory/](https://www.linkedin.com/company/thecloudadvisory/)

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*