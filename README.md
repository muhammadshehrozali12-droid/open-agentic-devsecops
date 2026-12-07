# Agentic DevSecOps Guard

A learning project to understand how AI agents can help secure code in a DevSecOps pipeline.

Built entirely on Android mobile - No laptop.

## Biggest Problem - No Laptop

The biggest problem was not code. The biggest problem was hardware.

I am a 17-year-old DIT student from Gujranwala, Pakistan. I had no laptop, no desktop, no VS Code on PC, and no money to buy one.

Most DevSecOps tutorials assume you have:
- A laptop with Docker
- A laptop with VS Code + Terminal
- A laptop with stable WiFi and 8GB+ RAM

I had none of these. I had only an Android mobile phone.

So the real problem was:
> How to learn and build a DevSecOps security project without a laptop?

## Project Requirements - What Was Required

To build this project, I needed:

1. **A way to write code on mobile** - No VS Code on PC, so I used mobile browser + 【entity-GitHub¦canonical_name=GitHub】 mobile editing + Google Docs for planning
2. **A way to learn DevSecOps basics** - DevSecOps, SAST scanning, secrets detection, secure coding
3. **A way to test logic without Docker** - Because Docker does not run on Android mobile
4. **A way to store code** - Git / 【entity-GitHub¦canonical_name=GitHub】 for version control
5. **A way to show work** - A clear README, so others can understand what I built

## What I Did First

I did not start with code. I started with learning.

**Step 1 - First, I learned the problem:**
I studied what happens when developers push secrets, SQL injection, and XSS code to production. I learned that most problems are found too late, after deployment.

**Step 2 - Then, I designed on paper / mobile notes:**
I wrote the flow on mobile notes first:
Scan -> Fix -> Policy Check -> Report

**Step 3 - Then, I built one agent at a time:**
I did not build all 4 agents together. I built them one by one:
1. Scanner first
2. Fixer second
3. Policy third
4. Reporter last

## What I Built - 4 Agents

1. **Scanner Agent** - Scans code for basic patterns: secrets (like API keys), SQLi patterns, XSS patterns
2. **Fixer Agent** - Suggests a safe fix for the found issue, in simple words
3. **Policy Agent** - Checks a basic rule: If secret found, block. If no secret, pass.
4. **Reporter Agent** - Creates a simple security report in Markdown

Flow:
Code -> Scanner -> Fixer -> Policy Check -> Reporter -> Report

## Problems I Faced - And Solutions

### Problem 1: No Laptop, No Terminal
Problem: I could not run Docker, Terraform, or VS Code terminal on mobile.
Solution: I focused on logic and flow, not on heavy tools. I wrote logic in Python basics and Markdown, and saved in small parts on 【entity-GitHub¦canonical_name=GitHub】 mobile.

### Problem 2: Mobile Typing Was Slow
Problem: On mobile, small typo breaks whole code, and screen is small.
Solution: I kept functions short and simple. One function = one job. I checked each agent separately.

### Problem 3: Big Words Confused Me
Problem: Tutorials used big words like Zero-Trust, CIS, OWASP. I got confused.
Solution: I stopped copying big words. I learned only 3 basics first: secrets not in code, input must be checked, report must be clear.

### Problem 4: No One To Review My Code
Problem: I had no teacher, no senior, no team to check my code.
Solution: I used AI-assisted coding to ask questions, and I re-checked each fix myself. I wrote README clearly so others can review it.

### Problem 5: Internet And Power Issues
Problem: Mobile data disconnects, and phone battery dies during work.
Solution: I saved work in small commits on 【entity-GitHub¦canonical_name=GitHub】. I wrote notes offline in Google Docs, then pasted when online.

## What I Did NOT Add - And Why

1. **Docker - NOT Added**
   Reason: Docker does not run on Android mobile. I did not want to claim what I did not run.

2. **Terraform / Real 【entity-AWS¦canonical_name=AWS】 Deploy - NOT Added**
   Reason: Needs laptop, card, and money. I am a student with no budget.

3. **Real SAST Tools - NOT Added**
   Reason: Needs full pipeline and laptop. My Scanner is learning logic, not production tool.

4. **Zero-Trust / NANDA - NOT Added**
   Reason: Advanced enterprise topics. I am still learning basics.

5. **42% Cost Saving - NOT Added**
   Reason: I did not measure any real cloud bill. I will not write a number I did not measure.

## Tech Used - Only What I Really Used

- Python basics
- HTML / CSS basics
- Markdown
- 【entity-Git¦canonical_name=GitHub】 / 【entity-GitHub¦canonical_name=GitHub】 (mobile)
- Google Docs for planning
- AI-assisted coding on mobile for learning

## Security Impact - What I Learned

- Why secrets should never be in code
- Why input must be checked
- Why simple policy can save deployment
- Why clear report is as important as scan

## Status

Learning project - Not production-ready.
I am 17, turning 18 on 25 December,
DIT student from Gujranwala, Pakistan,
learning DevSecOps on Android mobile.

I want in-office apprenticeship training
in Cloud AI / DevSecOps to learn real work skills.

## Author

Shehroz Ali Rathore - Gujranwala, Pakistan
DIT Student | Aspiring Security Engineer
LinkedIn: linkedin.com/in/sheroz-ali-75127b417
