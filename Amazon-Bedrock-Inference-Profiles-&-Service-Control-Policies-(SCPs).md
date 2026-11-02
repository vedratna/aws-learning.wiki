# AWS Generative AI Architecture: Bedrock Inference Profiles & Service Control Policies (SCPs)

An advanced technical architectural breakdown of **Amazon Bedrock Inference Profiles** and how to configure exceptions for regional restrictions in **AWS Organizations Service Control Policies (SCPs)**.

---

## 🛠️ Part 1: What is `bedrock:InferenceProfileArn`?

**Amazon Bedrock Inference Profiles** allow you to route model requests dynamically across multiple AWS regions to reduce throttling, save costs, or bypass local capacity bottlenecks. There are three types of inference profiles:

1. **System/Geographic Profiles:** (e.g., prefix `us.` or `eu.`) Used to keep data processing within specific geopolitical borders.
2. **Global Profiles:** (e.g., prefix `global.`) Dynamically routes traffic worldwide to take advantage of idle capacity, typically offering a ~10% cost discount.
3. **Application Profiles:** Custom profiles created by your team to isolate distinct workloads or track granular cross-organizational costs.

### The IAM Condition Key Mechanics
`bedrock:InferenceProfileArn` is a specialized **IAM condition key**. 

When a user calls Bedrock to generate text using an inference profile, AWS evaluates permissions for two distinct resources simultaneously:
* The **Inference Profile resource** (the routing manager).
* The underlying **Foundation Model resource** (the actual AI model executing the tokens).

Whenever a model is invoked via an inference profile, AWS injects the ARN of that profile into the `bedrock:InferenceProfileArn` condition key during the evaluation of the Foundation Model resource. If the model is invoked directly *without* a profile, this condition key evaluates to `Null`.

---

## 🛑 Part 2: The Problem with Region-Locking (SCPs)

Many enterprise security teams use a **Service Control Policy (SCP)** at the AWS Organizations level to lock accounts down to a single approved region (e.g., `us-east-1`) using a `Deny` statement coupled with the `aws:RequestedRegion` condition.

Cross-region and global inference break this security design pattern:
* For **Geographic inference**, Bedrock evaluates permissions in the *destination regions* where the model computing actually occurs.
* For **Global inference**, Bedrock dynamically routes traffic worldwide, which forces AWS to set the `aws:RequestedRegion` context key to the literal string **`unspecified`**.

If your company's global SCP blocks anything outside `us-east-1`, it will immediately break cross-region and global inference calls. To fix this, an explicit exception must be written into the SCP.

---

## ⚖️ Part 3: Statement 1 vs. Statement 2 (The Key Differences)

The two statements represent **two entirely different approaches to writing an SCP security exception**. One scopes the exception to *who/what is allowed to route cross-region*, while the other focuses on *intercepting a specific regional payload value*.

### 📊 Direct Comparison Matrix

| Metric | 📝 Statement 1 | 📝 Statement 2 |
| :--- | :--- | :--- |
| **Core Permission Focus** | **The Profile Resource.** Explicitly allows the principal to invoke the Profile resource in `us-east-1`. | **The Model Resource.** Explicitly allows the principal to invoke the raw Foundation Model resource in `us-east-1`. |
| **Routing Exception Mechanism** | Looks at the condition `bedrock:InferenceProfileArn` to see which specific profile is requesting cross-region movement. | Looks specifically at the context string `aws:RequestedRegion` == `unspecified`. |
| **What it allows** | Bypasses region locks **only when using an approved inference profile**, regardless of where Bedrock decides to route the workload. | Bypasses region locks **only when a request hits global routing** (`unspecified`), provided they pass a profile ARN. |
| **Architectural Impact (Security vs. Bypass)** | **High Security (AWS Recommended).** Keeps your overall region-deny strict for all other services. It tells AWS: *"If an authorized Bedrock Inference Profile is running this call, let it route."* | **Loose / Specific to Global Profiles.** It target-fixes the `unspecified` region bug required for Global profiles, but requires manual modification if you add geographic profiles later. |

---

### 🔍 Deep Dive: Statement 1
> *"Allow profile invocation in us-east-1 in the SCP. Also add an unspecified aws:RequestedRegion exception scoped by bedrock:InferenceProfileArn for runtime calls."*

* **How it works:** Your SCP says: *"Deny all requests outside `us-east-1`, **UNLESS** the request has a valid `bedrock:InferenceProfileArn` value present."*
* **Architectural Value:** This is the most robust and secure AWS-recommended approach. It uses the presence of the Bedrock profile to allow the system to bypass the regional rule safely, allowing both Geographic and Global profile routing without weakening your corporate region boundaries for standard resources like EC2, S3, or RDS.

### 🔍 Deep Dive: Statement 2
> *"Allow foundation model invocation in us-east-1 in the SCP. Also add a profile ARN exception only when aws:RequestedRegion is unspecified for runtime calls."*

* **How it works:** Your SCP says: *"Deny all requests outside `us-east-1`, **UNLESS** the `aws:RequestedRegion` is specifically marked as `unspecified` AND an inference profile ARN is attached."*
* **Architectural Value:** This is a highly specific structural fix used primarily to allow **Global Inference Profiles** (which explicitly require the `unspecified` region handling). It acts as a strict programmatic gate ensuring that standard regional traffic stays inside `us-east-1`, but opens the back-door precisely when the global token router flips the location variable to `unspecified`.
