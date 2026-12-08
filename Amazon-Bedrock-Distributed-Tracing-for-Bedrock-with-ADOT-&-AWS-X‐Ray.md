# AWS Generative AI Architecture: Distributed Tracing for Bedrock with ADOT & AWS X-Ray

An architectural troubleshooting scenario detailing how to achieve granular, per-call observability in **AWS X-Ray** for multi-step **Amazon Bedrock Converse API** workflows using the **AWS Distro for OpenTelemetry (ADOT)** Lambda layer.

---

## ❓ The Architecture Question

A bank's AWS Lambda function, written in Python, drafts each loan letter with three calls to a model through the Amazon Bedrock Converse API. Each call uses its own prompt template, and the team stores a name and a version number with each template. New template versions ship every week.

After some releases, a few letters take far longer or fail. The team uses AWS X-Ray, but each trace shows only the function itself. When the team opens a slow trace, it must see each model call with the template name and version that this call used.

### What should the team change in the function?

1. Send the template name and version in the `requestMetadata` of each Converse call, turn on model invocation logging, and find the slow calls with CloudWatch Logs Insights.
2. Publish a CloudWatch custom metric with the duration of each Converse call, add the template name and version as dimensions, and graph the slow calls on a dashboard.
3. **Add an ADOT Lambda layer to the function, wrap each Amazon Bedrock call in its own span, and set the template name and version as attributes on that span.** *(Correct)*
4. Add an ADOT Lambda layer to the function, keep the Amazon Bedrock calls as they are, and set all three template names and versions as attributes on the root span.

---

## 💡 Detailed Explanation of the Solution

The bank's core requirement is strict and specific: **"When the team opens a slow trace [in AWS X-Ray], it must see each model call with the template name and version that this call used."**

By default, AWS X-Ray only captures the outer execution envelope of an AWS Lambda invocation (the root segment), which is why the trace currently shows *"only the function itself."* To inspect individual downstream API calls directly within the X-Ray trace timeline, you need **distributed tracing instrumentation**:

### 1. AWS Distro for OpenTelemetry (ADOT) Lambda Layer
Adding the ADOT Python layer automatically instruments outgoing AWS SDK (`boto3`) calls—including Amazon Bedrock `Converse` requests—so they appear as distinct child segments/subsegments inside the X-Ray trace timeline. This exposes the exact latency and success/failure status of each of the three calls.

### 2. Custom Spans & Span Attributes
Because each of the three `Converse` calls uses a different prompt template and version, wrapping each call in its own OpenTelemetry **span** and attaching the `template_name` and `template_version` as **span attributes** (which X-Ray translates into searchable annotations/metadata) binds that exact prompt metadata directly to the specific model call in the trace view.

```python
# Conceptual OpenTelemetry Instrumentation Pattern in Python
from opentelemetry import trace

tracer = trace.get_tracer(__name__)

def invoke_loan_step(bedrock_client, messages, template_name, template_version):
    # Wrap each Bedrock call in its own dedicated span
    with tracer.start_as_current_span(f"bedrock_converse_{template_name}") as span:
        # Attach prompt metadata directly to this specific span
        span.set_attribute("prompt.template_name", template_name)
        span.set_attribute("prompt.template_version", template_version)
        
        response = bedrock_client.converse(
            modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
            messages=messages
        )
        return response
```

---

## ⚖️ Evaluation of Options

### Option 3 is CORRECT
* **Directly Updates the X-Ray Trace:** Captures each individual Bedrock call as a distinct step inside the X-Ray trace timeline so the team can see which of the three calls was slow or failed.
* **Accurate Per-Call Attribution:** Attaching the template name and version to each individual span ensures each model call displays its exact corresponding prompt metadata.

### Option 1 is INCORRECT
* **Wrong Tooling:** While `requestMetadata` and Bedrock Model Invocation Logging allow you to search logs in CloudWatch Logs Insights, it does **not** add child segments or prompt version metadata to the **AWS X-Ray trace** itself, failing the requirement to see this information *"when the team opens a slow trace."*

### Option 2 is INCORRECT
* **No Trace-Level Visibility & High Cardinality:** CloudWatch custom metrics aggregate numerical data over time on dashboards; they do not populate individual request traces in AWS X-Ray. Furthermore, adding weekly changing version numbers as metric dimensions creates high-cardinality custom metrics, driving up costs unnecessarily.

### Option 4 is INCORRECT
* **Lacks Per-Call Granularity:** Dumping all three template names and versions onto the single **root span** makes it impossible to tell which specific template version caused which specific slow or failed call when inspecting the trace, violating the requirement to *"see each model call with the template name and version that this call used."*