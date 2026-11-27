# 🛠️ Cloud-Ops Copilot: Fixing a Broken AWS Stack with Kiro CLI and CloudFormation

> **Friday, 16:40.** Customers say order tracking is broken. Every request to `/orders/1001` returns *Internal Server Error*. The engineer who wrote it is on holiday.
> Can an AI operations copilot speed up the fix **while people stay in control of production?**

![AWS](https://img.shields.io/badge/AWS-CloudFormation-FF4F8B?logo=amazonaws&logoColor=white)
![Kiro](https://img.shields.io/badge/Kiro%20CLI-ops--copilot-7B5CFF)
![Region](https://img.shields.io/badge/Region-eu--west--2-blue)
![Human in control](https://img.shields.io/badge/Writes%20and%20deploys-human%20approved-success)
![Built with](https://img.shields.io/badge/Built%20with-Cloudboosta-purple)

![Architecture](architecture.svg)

---

## 📌 The scenario

Hearthwick is a small online shop. Its orders API is a **Lambda function** behind **API Gateway**, reading from a **DynamoDB** table. **One CloudFormation template** (`orders-api.yaml`) defines all of it.

## 💡 The idea

The copilot is allowed to **think and propose**. It is never allowed to **act**.

| Who | Allowed to | Not allowed to |
|---|---|---|
| **Kiro CLI agent** (`ops-copilot`) | Read the stack, read CloudWatch logs, search AWS docs, explain the fault, write a fix into the template file | Deploy, delete or change anything in AWS |
| **You (the engineer)** | Review every line of the diff, approve every write, run every deployment | n/a |

> 💡 **Why this matters:** AI speeds up diagnosis, but production changes still need a human decision. The guardrail is built into the agent's permissions, not just a promise in a prompt.

---

## 🧰 Tech stack

| Layer | Service or tool | Purpose |
|---|---|---|
| Infrastructure as code | AWS CloudFormation | One template defines the whole stack |
| API | API Gateway HTTP API | `GET /orders/{orderId}` |
| Compute | AWS Lambda | Looks up an order |
| Data | Amazon DynamoDB | Orders table |
| Copilot | Kiro CLI in AWS CloudShell | Diagnoses and proposes fixes |
| Observability | Amazon CloudWatch Logs | What the function wrote while it ran |
| Website | Private S3 + CloudFront | Track-my-order page |
| Chat assistant | Lambda + API Gateway + a foundation model | Looks up an order, refuses actions it must not do |

---

## 🚀 Step-by-step setup

> **Prerequisites:** an AWS account and AWS CloudShell in `eu-west-2` (London). Your lab provides `orders-api.yaml` and the shop page files.

### Step 1: Deploy the broken orders API

In plain English: CloudFormation builds the API, the function and the table from one file. We deploy it knowing it is broken, so we have something to fix.

```bash
mkdir -p ~/ops-lab && cd ~/ops-lab
aws cloudformation deploy \
  --template-file orders-api.yaml \
  --stack-name ops-lab-orders \
  --capabilities CAPABILITY_IAM \
  --region eu-west-2

aws cloudformation describe-stacks --stack-name ops-lab-orders --region eu-west-2 \
  --query 'Stacks[0].Outputs' --output table
```

Save the API address, then reproduce the fault:

```bash
API_URL=$(aws cloudformation describe-stacks --stack-name ops-lab-orders --region eu-west-2 \
  --query "Stacks[0].Outputs[?contains(OutputKey,'ApiUrl')].OutputValue | [0]" --output text)
curl -s -w ' HTTP %{http_code}\n' $API_URL/orders/1001
```

> ✅ **Checkpoint:** `{"message":"Internal Server Error"} HTTP 500`

> ⚠️ **Gotcha:** if you paste a command containing `<STACK_NAME>`, the shell reads `<` as a redirect and fails with *No such file or directory*. Replace placeholders with the real name (`ops-lab-orders`).

### Step 2: Set up Kiro CLI as an operations copilot

You give the copilot three things:

| Ingredient | What it is | What it does |
|---|---|---|
| **Steering rules** | A file describing how your team works | Keeps the AI to your conventions and safety rules |
| **MCP server (AWS docs)** | An add-on that gives the AI extra tools | Lets it look up official AWS documentation |
| **Custom agent `ops-copilot`** | An agent with a limited tool list | Can **read** your account but can **never deploy or delete** |

> ✅ **Checkpoint:** start Kiro CLI with the `ops-copilot` agent from `~/ops-lab`. The prompt shows the agent name. Ask it to deploy something and confirm it refuses or is blocked.

> 📌 Put your real steering file and agent configuration in the `copilot/` folder of this repo. Remove anything account-specific first.

### Step 3: Diagnose the fault with the copilot

Ask Kiro to read the stack and the function's CloudWatch logs and explain why `/orders/1001` fails.

> ✅ **Checkpoint:** the copilot names the cause and points to the exact place in `orders-api.yaml`, without changing AWS.

### Step 4: Fix, review and deploy (trust, but verify)

The copilot writes the fix **into the template file only**. You review the diff before anything is deployed:

```bash
cp -n orders-api.yaml orders-api.before.yaml
# ...Kiro edits orders-api.yaml...
diff -u orders-api.before.yaml orders-api.yaml
```

| Fault | What was wrong | The fix in the template |
|---|---|---|
| **1** | The function's IAM role had no permission to read the table | Add a policy allowing `dynamodb:GetItem` on the orders table |
| **2** | DynamoDB returns numbers as `Decimal`, which `json.dumps` cannot handle | Add a `DecimalEncoder` and call `json.dumps(item, cls=DecimalEncoder)` |

> 💡 **Lesson:** fixing the first fault uncovered the second one. Real incidents are often layered, so verify after every deploy.

Only after you are happy with the diff, **you** deploy:

```bash
aws cloudformation deploy --stack-name ops-lab-orders \
  --template-file orders-api.yaml --capabilities CAPABILITY_IAM --region eu-west-2

curl -s -w ' HTTP %{http_code}\n' $API_URL/orders/1001
```

> ✅ **Checkpoint:** `{"total": 42.5, "customer": "Ada Lovelace", "orderId": "1001", "status": "SHIPPED"} HTTP 200`
> Running the same deploy again says **No changes to deploy. Stack ops-lab-orders is up to date.**

Optional: ask Amazon Q in the console the same question and compare the answers.

### Step 5: Start a capstone proposal with Kiro

Ask Kiro to write `capstone-proposal.md` (Problem, Users, Solution, AWS Services, Data, Risks and Guardrails, Cost Estimate, Milestones), marking every assumption **TODO**.

> 💡 Marking assumptions as TODO is a good habit: it stops an AI draft from sounding more certain than it is.

### Step 6: Give customers a Track-My-Order page

**6a. Host the page (private S3 + CloudFront with origin access control):**

```bash
WEB_BUCKET=w1l2web-web-$RANDOM$RANDOM
aws s3api create-bucket --bucket "$WEB_BUCKET" --region eu-west-2 \
  --create-bucket-configuration LocationConstraint=eu-west-2

OAC_ID=$(aws cloudfront create-origin-access-control \
  --origin-access-control-config Name=w1l2web-oac,SigningProtocol=sigv4,SigningBehavior=always,OriginAccessControlOriginType=s3 \
  --query OriginAccessControl.Id --output text)

# fill in the bucket and OAC in your distribution.json and bucket-policy.json, then:
aws cloudfront create-distribution --distribution-config file://$HOME/orders-web/distribution.json
```

**6b. Allow only CloudFront to read the bucket:**

```bash
DIST_ARN=$(aws cloudfront get-distribution --id "$DIST_ID" --query Distribution.ARN --output text)
sed -i "s#REPLACE_WITH_DIST_ARN#$DIST_ARN#" ~/orders-web/bucket-policy.json
grep -c REPLACE_WITH ~/orders-web/bucket-policy.json     # expect 0
aws s3api put-bucket-policy --bucket "$WEB_BUCKET" --policy file://$HOME/orders-web/bucket-policy.json
```

**6c. Point the page at the API and publish:**

```bash
sed -i "s#const API_URL = \"[^\"]*\"#const API_URL = \"$API_URL\"#" ~/orders-web/index.html
aws s3 cp ~/orders-web/index.html "s3://$WEB_BUCKET/index.html" --content-type "text/html; charset=utf-8"
aws cloudfront wait distribution-deployed --id "$DIST_ID"
echo "Open https://$CF_DOMAIN"
```

**6d. Lock CORS to your CloudFront domain** (add this under the API's properties in `orders-api.yaml`, then redeploy):

```yaml
CorsConfiguration: {AllowOrigins: ["https://<your-cloudfront-domain>"], AllowMethods: [GET]}
```

```bash
curl -s -D - -o /dev/null -H "Origin: https://$CF_DOMAIN" "$API_URL/orders/1001" \
  | grep -i -E "^(HTTP|access-control-allow-origin)"
```

> ✅ **Checkpoint:** the page shows **Order 1001, SHIPPED** with the progress tracker. Before the fix, it showed *We can't load your order right now*. The CORS test returns `HTTP/2 200` and your CloudFront domain in `access-control-allow-origin`.

### Step 7: Add the AI chat assistant

The assistant's Lambda looks up real orders and **refuses actions it must not do**.

```bash
# let the chat API invoke the function
aws lambda add-permission --function-name w1l2web --statement-id allow-chat-api \
  --action lambda:InvokeFunction --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:eu-west-2:$ACCOUNT_ID:$CHAT_API_ID/*" --region eu-west-2

# throttle it so it cannot be hammered
aws apigatewayv2 update-stage --api-id "$CHAT_API_ID" --stage-name '$default' \
  --default-route-settings ThrottlingBurstLimit=5,ThrottlingRateLimit=2 --region eu-west-2

# a wrong passcode must fail...
curl -s -X POST "$CHAT_URL" -H "content-type: application/json" -H "x-passcode: wrong-guess" \
  -d '{"question":"Where is order 1001?"}'
# ...and your real passcode must work
curl -s -X POST "$CHAT_URL" -H "content-type: application/json" -H "x-passcode: $PASSCODE" \
  -d '{"question":"Where is order 1001?"}' | jq .
```

Then set `CHAT_URL` in `index.html`, upload it again, and test as a customer.

> ✅ **Checkpoint:**
> - Wrong passcode → `{"error": "Wrong passcode."}`
> - "Where is order 1001?" → shipped, £42.50, with a **source** showing the live order lookup
> - "Can you cancel order 1001?" → a polite **"Can't do that in chat"** card pointing to email support, **no action taken**

> ⚠️ **Never commit your passcode.** Keep it in an environment variable (`$PASSCODE`), not in the repo or in screenshots.

### Step 8: Clean up

Delete the CloudFront distribution, the chat API and Lambda, the S3 bucket and the CloudFormation stack (`aws cloudformation delete-stack --stack-name ops-lab-orders`) to avoid charges.

---

## 🛡️ Guardrails recap

| Layer | Guardrail |
|---|---|
| Copilot | Custom agent is read-only: it cannot deploy or delete |
| Change process | Fix is written to a template file and reviewed as a diff |
| Deployment | Always run by a human |
| Website | Private bucket, CloudFront only (origin access control), CORS locked to one domain |
| Chat API | Passcode header, throttling (burst 5, rate 2) |
| Chat assistant | Refuses actions such as cancelling orders and points to a person |

## 🗂️ Suggested repo structure

```
cloudops-copilot/
├── README.md
├── architecture.svg
├── orders-api.before.yaml     # the broken template
├── orders-api.yaml            # the fixed template
├── copilot/                   # steering rules + ops-copilot agent config
├── web/index.html             # Hearthwick page (no passcode inside)
├── lambda/                    # chat assistant function
├── docs/capstone-proposal.md
└── docs/screenshots/
```

## 🔮 Next steps

- Add a CloudWatch alarm so the copilot (and you) hear about a 500 before customers do
- Put the template in Git and deploy through a pipeline with a manual approval stage
- Add a policy test that fails if the agent's tool list ever includes a write action

---

## 🎓 About

Built as part of the **Cloudboosta Academy** AI on AWS course.
**Emmanuel Ekwonu**: Cloud / DevOps / SRE engineer.

`#LearningWithCloudboosta` `#KiroCLI` `#CloudFormation` `#AWS` `#SRE`
