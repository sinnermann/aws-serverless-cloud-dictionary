# 📖 AWS Management Console Walkthrough: Serverless Cloud Dictionary

In this guide, the entire **Serverless Cloud Dictionary** is built step-by-step in the **AWS Management Console**, completely within the **AWS Free Tier**.

## 🗺️ The Game Plan (4 Clear Phases)

1. **Amazon DynamoDB:** Create the database table and add dictionary terms.
2. **AWS Lambda + IAM:** Create the Python backend function and grant it read permission to DynamoDB.
3. **Amazon API Gateway:** Expose Lambda via a public HTTP endpoint with CORS enabled.
4. **AWS Amplify:** Connect the GitHub repository to deploy the React frontend live on the web.

---

## Phase 1: Create Your DynamoDB Table

1. Sign in to the **AWS Console** and make sure your region in the top-right corner is set to **N. Virginia (`us-east-1`)** (keep the same single region across all 4 phases).
2. In the top search bar, type **`DynamoDB`** and click **DynamoDB** under Services.
3. Click the orange **Create table** button.
4. Fill in the table settings:
   - **Table name:** `CloudDictionary`
   - **Partition key:** `term` (leave data type as **String**)
   - **Sort key:** Leave blank
5. **Crucial Free Tier Setting (Table settings):**
   - Select **Customize settings** (instead of Default settings).
   - Under **Read/write capacity settings**, select **Provisioned**.
   - Turn **Auto scaling** **Off** for both Read and Write capacity, and set both **Provisioned capacity units** to **`5`** _(this guarantees the table stays inside the Always Free Tier)_.
6. Scroll to the bottom and click **Create table**.

![DynamoDB Create Table Settings](images/createTable.png)

![DynamoDB Provisioned Capacity Settings](images/createTable2.png)

![DynamoDB Table Creating Status](images/createTable3.png)

### Phase 1B: Add Dictionary Items

Once the table status changes from _Creating_ to **Active** (~10 seconds):

1. Click on **`CloudDictionary`** in your tables list.
2. Click **Explore table items** (top right) -> click **Create item**.

![DynamoDB Explore Table Items](images/exploreTableItems.png)

3. Switch to **JSON view** (toggle in the top-right of the editor, ensure **View DynamoDB JSON** is turned off so you can paste standard JSON) and paste the first item (`ec2`), then click **Create item**:

```json
{
  "term": "ec2",
  "display_term": "Amazon EC2",
  "definition": "Elastic Compute Cloud provides scalable virtual servers in the AWS cloud."
}
```

![DynamoDB Create EC2 Item](images/createItems.png)

4. Repeat **Create item** two more times for `s3` and `lambda`:

```json
{
  "term": "s3",
  "display_term": "Amazon S3",
  "definition": "Simple Storage Service is an object storage service offering industry-leading scalability and durability."
}
```

![DynamoDB Create S3 Item](images/createItems2.png)

```json
{
  "term": "lambda",
  "display_term": "AWS Lambda",
  "definition": "A serverless compute service that lets you run code without provisioning or managing servers."
}
```

![DynamoDB Create Lambda Item](images/createItems3.png)

5. Confirm that `CloudDictionary` is **Active** and contains all 3 dictionary items:

![DynamoDB All 3 Items Created](images/createdItems.png)

---

## Phase 2: Create the AWS Lambda Function & IAM Permissions

### Step 1: Create the Lambda Function

1. In the top AWS Console search bar, type **`Lambda`** and click **Lambda** under Services.
2. Ensure your region is still **`us-east-1` (N. Virginia)** in the top-right corner.
3. Click the orange **Create function** button.
4. Keep **Author from scratch** selected and fill in:
   - **Function name:** `FetchDefinitionFunction`
   - **Runtime:** `Python 3.12`
   - **Architecture:** `x86_64`
5. Click **Create function** at the bottom right.

![Lambda Create Function](images/lambdaFunc.png)

### Step 2: Add Backend Python Code & Environment Variable

1. Scroll down to the **Code source** editor (`lambda_function.py`).
2. Replace the starter code with the backend lookup logic:

```python
import json
import os
import boto3

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table(os.environ['TABLE_NAME'])

def lambda_handler(event, context):
    query_params = event.get('queryStringParameters') or {}
    term = query_params.get('term', '').strip().lower()

    headers = {
        "Content-Type": "application/json",
        "Access-Control-Allow-Origin": "*",
        "Access-Control-Allow-Methods": "GET,OPTIONS"
    }

    if not term:
        return {
            "statusCode": 400,
            "headers": headers,
            "body": json.dumps({"error": "Please provide a 'term' query parameter."})
        }

    try:
        response = table.get_item(Key={'term': term})
        item = response.get('Item')

        if item:
            return {
                "statusCode": 200,
                "headers": headers,
                "body": json.dumps(item)
            }
        else:
            return {
                "statusCode": 404,
                "headers": headers,
                "body": json.dumps({"error": f"Definition for '{term}' not found."})
            }
    except Exception as e:
        return {
            "statusCode": 500,
            "headers": headers,
            "body": json.dumps({"error": str(e)})
        }
```

3. Click **Deploy** to save the function code.

![Lambda Code Source Deployed](images/lambdaFunc2.png)

4. Configure the DynamoDB table name environment variable:
   - Click the **Configuration** tab -> **Environment variables** -> **Edit**.
   - Click **Add environment variable**:
     - **Key:** `TABLE_NAME`
     - **Value:** `CloudDictionary`
   - Click **Save**.

![Lambda Environment Variables](images/envVariables.png)

### Step 3: Grant Lambda Permission to Read DynamoDB (IAM)

By default, a new Lambda execution role only has permission to write CloudWatch logs. Attach read access to DynamoDB:

1. Under **Configuration**, click **Permissions** on the left.
2. Under **Execution role**, click the blue **Role name** link (`FetchDefinitionFunction-role-...`) to open IAM in a new browser tab.

![Lambda Execution Role Link](images/roleName.png)

3. In the IAM tab, click **Add permissions** -> **Attach policies**.

![IAM Add Permissions Attach Policies](images/AddPermissions.png)

4. Search for **`AmazonDynamoDBReadOnlyAccess`**, check the box next to it, and click **Add permissions** at the bottom.

![IAM Attach AmazonDynamoDBReadOnlyAccess](images/AddPermissions.png2.png.png)

### Step 4: Quick Test Inside Lambda

1. Return to the Lambda console tab and open the **Test** tab.
2. Name the test event `TestEC2` and use the following Event JSON:

```json
{
  "queryStringParameters": {
    "term": "ec2"
  }
}
```

3. Click **Test** and confirm the green **Succeeded** banner returns `"statusCode": 200` with the Amazon EC2 definition:

![Lambda Test Execution Succeeded](images/test2.png)

---

## Phase 3: Expose Lambda via Amazon API Gateway

### Step 1: Create an HTTP API

1. In the top AWS Console search bar, type **`API Gateway`** and open **API Gateway**.
2. Click **Create API**, locate the **HTTP API** card, and click **Build**.

![API Gateway Choose HTTP API](images/ChooseAPI.png)

3. Click **Add integration**:
   - **Integration type:** `Lambda`
   - **AWS Region:** `us-east-1`
   - **Lambda function:** `FetchDefinitionFunction`
   - **API name:** `CloudDictionaryAPI`
4. Click **Next**.

![API Gateway Configure API and Integration](images/configureAPI.png)

### Step 2: Configure the Route (`GET /get-definition`)

1. Under **Configure routes**:
   - **Method:** `GET`
   - **Resource path:** `/get-definition`
   - **Integration target:** `FetchDefinitionFunction`
2. Click **Next**.

![API Gateway Configure Routes](images/configureRoutes.png)

### Step 3: Configure Stages & Create

1. Leave **`$default`** and **Auto-deploy** enabled, click **Next**, review your configuration, and click **Create**.

![API Gateway Review and Create](images/reviewAndCreate.png)

### Step 4: Enable CORS (Crucial for React / Amplify)

Without CORS configured, browsers block cross-origin requests from your Amplify frontend:

1. In the left sidebar of `CloudDictionaryAPI`, click **CORS** (under **Develop**).
2. Click **Configure** (top right) and set:
   - **Access-Control-Allow-Origin:** Type `*` and click **Add**
   - **Access-Control-Allow-Headers:** Type `*` and click **Add**
   - **Access-Control-Allow-Methods:** Select **`GET`** and **`OPTIONS`**
3. Click **Save** at the bottom right.

![API Gateway Configure CORS](images/configureCors.png)

### Step 5: Copy Your Live Invoke URL & Test It

1. In the left sidebar, click **Stages**, select **`$default`**, and copy your **Invoke URL**.

![API Gateway Stages Invoke URL](images/invokeURL.png)

2. Open a new browser tab, paste the **Invoke URL**, and append **`/get-definition?term=ec2`** to the end. Press **Enter** to verify the live JSON response:

![Live API Gateway Browser Test](images/test.png)

---

## Phase 4: Deploy the React Frontend Live on AWS Amplify

1. **Open AWS Amplify:**
   - In the top AWS Console search bar, type **`Amplify`** and open **AWS Amplify** in **`us-east-1` (N. Virginia)**.
   - Click **Create new app** -> **Continue with GitHub**.

![Amplify Create New App](images/amplify.png)

2. **Connect Your GitHub Repository:**
   - Authorize AWS Amplify to access GitHub, select your repository (`TerraformCloudDictionaryAPI`), and choose the **`main`** branch.
   - Check **"My app is a monorepo"** and verify the **Root directory** is set to **`frontend`**.
3. **Add Your Build Environment Variable:**
   - Expand **Add environment variables**, open **Bulk input**, and add your API Gateway endpoint (ending in `/get-definition`, without `?term=ec2`):

     `VITE_API_URL=https://<your-api-id>://`

   - Click **Parse variables**, then click **Create and deploy**.

4. **Verify Production Deployment:**
   - Wait ~2–3 minutes for **Provision -> Build -> Deploy** to succeed.

![Amplify Building Deployment](images/creaetAndDeploy.png)

![Amplify Deployment Succeeded](images/amplifyCreated.png)

5. **Test the Live Web Application:**
   - Open your live `https://main.<app-id>.amplifyapp.com` domain link:

![Live Amplify App Home](images/websiteWithAplify.png)

- Click **Amazon S3** and **AWS Lambda** (or search any term) to confirm end-to-end communication across **Amplify -> API Gateway -> Lambda -> DynamoDB**:

![Live App Querying Amazon S3](images/results.png)

![Live App Querying AWS Lambda](images/results2.png)
