# ☁️ AWS Serverless Cloud Dictionary (AWS Console Edition)

![AWS](https://shields.io)
![React](https://shields.io)
![Python](https://shields.io)
![Cost](https://shields.io)

A full-stack, 100% serverless cloud dictionary web application built step-by-step in the **AWS Management Console**—integrating **AWS Amplify**, **Amazon API Gateway**, **AWS Lambda (Python 3.12)**, **AWS IAM**, and **Amazon DynamoDB**—engineered to run completely within the **AWS Free Tier**.

![Live AWS Cloud Dictionary UI](images/results.png)

> 📖 **Follow the Full Visual Guide:** Open **[WALKTHROUGH.md](WALKTHROUGH.md)** for the complete, screenshot-by-screenshot instructions covering all 4 phases of the AWS Console setup.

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

| Service                | Role in Architecture                                                    | Free Tier Configuration                                     |
| :--------------------- | :---------------------------------------------------------------------- | :---------------------------------------------------------- |
| **AWS Amplify**        | Automated CI/CD & HTTPS hosting for the React frontend (`frontend/`)    | Covered under Amplify Free Tier build & hosting limits      |
| **Amazon API Gateway** | Exposes a public `GET /get-definition` HTTP API with CORS enabled       | HTTP API protocol (1M free calls/month)                     |
| **AWS Lambda**         | Serverless Python 3.12 backend (`FetchDefinitionFunction`)              | Always Free (1M requests & 400k GB-sec/month)               |
| **Amazon DynamoDB**    | NoSQL key-value store (`CloudDictionary`, partition key: `term`)        | Always Free (`PROVISIONED` 5 RCU / 5 WCU, auto-scaling off) |
| **AWS IAM**            | Execution role with `AmazonDynamoDBReadOnlyAccess` & CloudWatch logging | Always Free                                                 |

---

## 📂 Repository Structure

```text
.
├── images/            # Step-by-step AWS Console screenshots (30 images)
├── README.md          # Project overview, architecture & troubleshooting
└── WALKTHROUGH.md     # Complete illustrated AWS Management Console guide
```

---

## 🚀 Implementation Overview (4 Phases)

1. **Amazon DynamoDB:** Created the `CloudDictionary` table (`term` String partition key) using **Customize settings → Provisioned (5 RCU / 5 WCU, Auto Scaling Off)** and populated `ec2`, `s3`, and `lambda` definitions via JSON view.
2. **AWS Lambda & IAM:** Created `FetchDefinitionFunction` (Python 3.12), configured the `TABLE_NAME=CloudDictionary` environment variable, attached `AmazonDynamoDBReadOnlyAccess` to the IAM execution role, and verified lookups via a `TestEC2` test event.
3. **Amazon API Gateway:** Built an **HTTP API** (`CloudDictionaryAPI`), routed `GET /get-definition` to Lambda, configured **CORS**, and verified the live Invoke URL in the browser.
4. **AWS Amplify:** Connected the GitHub repository (`frontend` monorepo root), injected `VITE_API_URL` as a build environment variable, and deployed the production web app.

_(See **[WALKTHROUGH.md](WALKTHROUGH.md)** for the full visual walkthrough of every step)._

---

## 🛠️ Troubleshooting & Lessons Learned

During the AWS Management Console build and live deployment, the following real-world configuration issues were identified and resolved:

1. **Browser CORS Preflight Blocking Live Amplify Requests (`Unable to reach the API Gateway endpoint`)**
   - _Problem:_ After deploying the React app on AWS Amplify, searching for terms failed in the browser even though testing the API Gateway URL directly returned JSON. API Gateway showed `"No Origins are allowed"` because wildcard `*` values must be explicitly added to the list before saving.
   - _Fix:_ Typed `*` into both **Access-Control-Allow-Origin** and **Access-Control-Allow-Headers**, clicked **Add** on each field, enabled `GET` and `OPTIONS` methods, and saved the CORS configuration.

2. **API Gateway Root URL Returning `{"message": "Not Found"}`**
   - _Problem:_ Visiting the base Invoke URL copied from the `$default` stage returned `Not Found` because no root `/` route was configured.
   - _Fix:_ Appended the configured route and query string (`/get-definition?term=ec2`) to the Invoke URL.

3. **AWS Amplify Monorepo & Build-Time Environment Variables**
   - _Problem:_ Because the Vite React app lives inside a `frontend/` subfolder and reads `VITE_API_URL` at build time, deploying without configuring the root directory or environment variable breaks API calls.
   - _Fix:_ Set the Amplify monorepo **Root directory** to `frontend` and added `VITE_API_URL` (ending in `/get-definition`, without `?term=ec2`) via **Bulk input → Parse variables** prior to deployment.
