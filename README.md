# ☁️ AWS Serverless Cloud Dictionary

A full-stack, 100% serverless cloud dictionary web application engineered and deployed **two ways**—via **modular Terraform Infrastructure as Code (IaC)** and a **step-by-step AWS Management Console build**—running completely within the **AWS Free Tier**.

![Live AWS Cloud Dictionary UI](images/results.png)

> 📖 **Looking for the complete visual guide?** Check out **[WALKTHROUGH.md](WALKTHROUGH.md)** for the full step-by-step AWS Management Console build with every screenshot from setup to production.

---

## 🏗️ System Architecture

```text
┌─────────────────────────────┐
│   AWS Amplify (CI/CD)       │  ◄── Auto-deploys React (Vite) SPA from GitHub
│   React Dark-Mode Frontend  │
└──────────────┬──────────────┘
               │  HTTPS GET /get-definition?term=s3 (CORS Enabled)
               ▼
┌─────────────────────────────┐
│   Amazon API Gateway        │  ◄── HTTP API ($default stage, auto-deploy)
│   GET /get-definition       │
└──────────────┬──────────────┘
               │  AWS_PROXY Event Payload
               ▼
┌─────────────────────────────┐
│   AWS Lambda (Python 3.12)  │  ◄── Queries table via boto3 & TABLE_NAME env var
│   FetchDefinitionFunction   │
└──────────────┬──────────────┘
               │  IAM Least-Privilege Read Policy
               ▼
┌─────────────────────────────┐
│   Amazon DynamoDB           │  ◄── Provisioned 5 RCU / 5 WCU (Always Free Tier)
│   Table: CloudDictionary    │
└─────────────────────────────┘
```

### Core AWS Services & Free Tier Optimization

| Service                | Role in Architecture                                                        | Free Tier Configuration                                     |
| :--------------------- | :-------------------------------------------------------------------------- | :---------------------------------------------------------- |
| **AWS Amplify**        | Automated CI/CD & HTTPS hosting for the React monorepo (`frontend/`)        | Covered under Amplify Free Tier build & hosting limits      |
| **Amazon API Gateway** | Exposes a public `GET /get-definition` HTTP API with CORS headers           | HTTP API protocol (1M free calls/month)                     |
| **AWS Lambda**         | Serverless Python 3.12 backend (`FetchDefinitionFunction`)                  | Always Free (1M requests & 400k GB-sec/month)               |
| **Amazon DynamoDB**    | NoSQL key-value store (`CloudDictionary`, partition key: `term`)            | Always Free (`PROVISIONED` 5 RCU / 5 WCU, auto-scaling off) |
| **AWS IAM**            | Execution role with least-privilege DynamoDB read & CloudWatch log policies | Always Free                                                 |

---

## 📂 Repository Structure

```text
aws-serverless-cloud-dictionary/
├── terraform/                 # Path A: Modular Infrastructure as Code (IaC)
│   ├── providers.tf           # Terraform & AWS provider configuration
│   ├── variables.tf           # Configurable region & DynamoDB table name
│   ├── dynamodb.tf            # DynamoDB table & declarative seed items
│   ├── iam.tf                 # Lambda execution role & least-privilege policies
│   ├── lambda.tf              # ZIP archive packaging & Lambda function
│   ├── apigateway.tf          # HTTP API, routes, CORS & Lambda invoke permissions
│   ├── outputs.tf             # Prints live API Gateway endpoint URL
│   ├── lambda_function.py     # Python 3.12 backend handler
│   └── dataset.json           # Sample JSON dataset for CLI batch writes
├── frontend/                  # Path B & UI: Dark-mode React + Vite SPA
│   ├── src/
│   │   ├── App.jsx            # Search bar, quick-select cards, copy & history
│   │   ├── index.css          # Custom dark-mode styling & keyframe animations
│   │   └── main.jsx           # React entry point
│   ├── index.html
│   └── package.json
├── images/                    # Full AWS Console walkthrough screenshots
├── README.md                  # Project overview, setup & troubleshooting
├── WALKTHROUGH.md             # Step-by-step AWS Console guide with all images
└── .gitignore
```

---

## 🚀 Quick Start

### Path A: Automated Infrastructure with Terraform

```bash
# 1. Deploy AWS backend infrastructure
cd terraform
terraform init
terraform apply -auto-approve

# 2. Capture the live API endpoint & run the React frontend locally
cd ../frontend
npm install
echo "VITE_API_URL=\$(terraform -chdir=../terraform output -raw api_endpoint)" > .env
npm run dev
```

To tear down all Terraform-provisioned resources:

```bash
cd ../terraform
terraform destroy -auto-approve
```

### Path B: Manual AWS Management Console Deployment

Follow the complete illustrated step-by-step guide in **[WALKTHROUGH.md](WALKTHROUGH.md)** to provision DynamoDB, Lambda, IAM, API Gateway, and AWS Amplify manually through the AWS Console.

---

## 🛠️ Problems Encountered & Engineering Fixes

During development and deployment across Windows (PowerShell), Terraform, and the AWS Console, the following real-world issues were identified and resolved:

1. **Browser CORS Preflight Blocking Live Amplify Requests (`Unable to reach the API Gateway endpoint`)**
   - _Problem:_ After deploying the React app on AWS Amplify, searching for terms failed in the browser even though direct API URL tests succeeded. API Gateway showed `"No Origins are allowed"` because wildcard `*` values must be explicitly registered via the **Add** button before saving.
   - _Fix:_ Added `*` to both **Access-Control-Allow-Origin** and **Access-Control-Allow-Headers**, enabled `GET` and `OPTIONS` methods, and saved the CORS configuration.

2. **IAM Trust Policy Domain Corruption (`MalformedPolicyDocument: Invalid principal in policy`)**
   - _Problem:_ Copying raw `.amazonaws.com` service principals through web interfaces stripped the `lambda.` prefix (`"://amazonaws.com"`), causing AWS IAM to reject `iam:CreateRole` with HTTP `400`.
   - _Fix:_ Constructed service principals dynamically in Terraform using `join(".", ["lambda", "amazonaws", "com"])` and `join(".", ["apigateway", "amazonaws", "com"])`.

3. **PowerShell Script Execution Policy Blocking `npm` (`PSSecurityException: UnauthorizedAccess`)**
   - _Problem:_ Windows blocked `npm.ps1` by default under the `Restricted` execution policy when scaffolding the Vite React project.
   - _Fix:_ Enabled local script execution safely for the current user via `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`.

4. **UTF-8 BOM Breaking Vite Environment Variables on Windows**
   - _Problem:_ PowerShell's `Out-File -Encoding utf8` prepended a hidden Byte Order Mark (BOM) to `.env`, preventing Vite from reading `import.meta.env.VITE_API_URL` (`undefined`).
   - _Fix:_ Generated clean, BOM-free UTF-8 `.env` files using `[System.IO.File]::WriteAllText("$PWD\.env", "VITE_API_URL=$url")`.

5. **Seeding DynamoDB Without AWS CLI Installed Locally**
   - _Problem:_ Running `aws dynamodb batch-write-item` failed on a workstation without the AWS CLI configured in `PATH`.
   - _Fix:_ Added declarative `aws_dynamodb_table_item` resources in `terraform/dynamodb.tf` so sample records (`ec2`, `s3`, `lambda`) are automatically created and destroyed alongside the table.

6. **Vite Starter CSS Overriding Custom Layout**
   - _Problem:_ Vite's default `index.css` forced centered flex alignment and tight `h1` line-height, causing heading text collisions.
   - _Fix:_ Replaced the starter stylesheet with a clean CSS reset and engineered a dark-mode UI featuring `/` keyboard search focus, popular service quick-cards, one-click definition copying, and session lookup history.
