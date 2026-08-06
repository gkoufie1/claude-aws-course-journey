# Claude Code × AWS — Course Journey

A visual log of working through [Claude Code × AWS](https://github.com/gkoufie1): shipping real AWS services (a static site, a serverless API, and more) directed entirely in plain English through Claude Code, with the CLI doing the actual building.

The finished projects live in their own repos:
- [my-first-site](https://github.com/gkoufie1/my-first-site) — S3 + CloudFront + GitHub Actions
- [shortlink-api](https://github.com/gkoufie1/shortlink-api) — Lambda + API Gateway + DynamoDB link shortener

This repo is the setup story behind them: getting the tools authenticated, a cost guardrail in place, and Claude Code wired up to actually do the work.

## Chapter 0: Setup

**Installing the CLI and getting the terminal ready**

![Claude Code CLI install](docs/screenshots/claude-code-cli-install.png)

**Authenticating GitHub CLI (`gh auth login`)**

| | |
|---|---|
| ![gh auth step 1](docs/screenshots/gh-auth-login-1.png) | ![gh auth step 2](docs/screenshots/gh-auth-login-2.png) |

![gh auth success](docs/screenshots/gh-auth-success.png)

**Creating a dedicated IAM user for the course** (`claude-course`) — least-privilege, not the root account

![IAM console](docs/screenshots/iam-console.png)
![Create IAM user](docs/screenshots/iam-create-user.png)
![Name the user](docs/screenshots/iam-user-name.png)
![Select permissions](docs/screenshots/iam-select-permissions.png)

**Generating an access key and wiring up the AWS CLI**

![Create access key](docs/screenshots/iam-create-access-key.png)
![Access key location](docs/screenshots/iam-access-key-location.png)
![aws configure](docs/screenshots/aws-configure-cli.png)

**Setting the $20/month budget guardrail before anything billable gets created**

![Budget guardrail setup](docs/screenshots/budget-guardrail-setup.png)
![Budget alert email](docs/screenshots/budget-alert-email.png)

**Ready to build**

![AWS console home](docs/screenshots/aws-console-home.png)

## Chapter 1: The build begins

**Checking in with Claude Code on project status**

![Project status check](docs/screenshots/claude-code-project-status-check.png)

**Activity 1 complete — live site on CloudFront**

![Activity 1 complete](docs/screenshots/claude-code-activity1-complete.png)

---

See [my-first-site](https://github.com/gkoufie1/my-first-site) and [shortlink-api](https://github.com/gkoufie1/shortlink-api) for the actual deployed projects and their own screenshots.
