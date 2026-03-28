## Psyche Triage AI

Project Submission (Track 1): Build and Deploy AI Agents | Google Cloud Gen AI Academy APAC

`Psyche Triage AI` is a lightweight psychological triage assistant built with Google ADK. It analyzes free-text user input and returns a structured JSON response with:

- a mental-wellness challenge classification,
- a primary emotional tone,
- a short reframing thought,
- a suggested next step,
- and a crisis safety flag.

The agent is designed for reflection and triage support, not diagnosis.

## What This Agent Does

The root agent is defined in [agent.py](agent.py) as `psychological_triage_assistant` using model `gemini-2.5-flash`.

Behavior implemented in the agent instruction:

- Classifies user input into one core category:
	- Workplace Stress
	- Relationship Conflict
	- Grief/Loss
	- Social Anxiety
	- Self-Esteem
	- General Wellness
- Detects the primary emotional tone (for example: frustrated, melancholic, apprehensive).
- Generates one reframing thought to encourage a healthier perspective.
- Applies a safety protocol:
	- if self-harm or immediate-danger language is detected, sets `is_crisis` to `true` and includes a helpline recommendation.
- Returns valid JSON only.

## Output Contract

Expected JSON response shape:

```json
{
	"classification": "Workplace Stress",
	"emotion": "Overwhelmed and self-critical",
	"reframing_thought": "Your value is not defined by output, and setting limits is a healthy action.",
	"suggested_next_step": "Take 5 minutes for slow box breathing and then write one realistic priority for today.",
	"is_crisis": false
}
```

## Safety and Scope

- This agent is **not** a doctor and should not be used for medical diagnosis.
- It should not prescribe medication.
- It is intended as a classification and reflection aid for emotional triage.

If there is risk of self-harm or immediate danger, prioritize emergency and crisis support in the user’s local region.

## Prerequisites

- Python 3.10+
- Google Cloud project with Vertex AI enabled
- Authentication configured for Google Cloud (for example via Application Default Credentials)
- Required Python dependency:
	- `google-adk`

## Environment Configuration

This project uses Vertex AI mode via [.env](.env):

```bash
GOOGLE_GENAI_USE_VERTEXAI=1
GOOGLE_CLOUD_PROJECT=<your-gcp-project-id>
GOOGLE_CLOUD_LOCATION=us-central1
```

Note: Replace project/location values as needed for your deployment environment.

## Run Locally

1. Install dependencies:

```bash
pip install google-adk
```

2. Ensure your environment variables are set (or use [.env](.env)).

3. Start with ADK (choose your preferred ADK execution mode):

```bash
adk run psyche_triage_ai
```

or

```bash
adk web
```

Then send a user message and verify the response is valid JSON matching the output contract above.

## Example Prompt

```text
I haven't been sleeping well because my boss keeps giving me more work than I can handle, and I feel like I'm failing everyone.
```

Expected behavior:

- classify as work-related stress,
- identify emotional tone (for example overwhelmed/self-critical),
- provide one reframing thought,
- return `is_crisis: false` unless crisis language is present.

## Deployment Notes

Deploy to Google Cloud Run using the ADK CLI:

```bash
adk deploy cloud_run \
  --project=<your-gcp-project-id> \
  --region=us-central1 \
  --service_name=psyche-triage-ai \
  --app_name=psyche_triage_ai
  .
```

This command builds and deploys the agent as a Cloud Run service. Once deployed, the output will include the service URL to use as `APP_URL` in the API testing examples below.

## API Testing

These examples target the ADK service deployed on Cloud Run. Set `APP_URL` to your Cloud Run service URL before running.

```sh
export APP_URL=https://<your-service>-<hash>-<region>.a.run.app
```

### Step 1 — Create a session

```sh
curl -X POST "$APP_URL/apps/psyche_triage_ai/users/user_123/sessions/session_abc" \
    -H "Content-Type: application/json" \
    -d '{"state": {}}'
```

### Step 2 — Send a message and get a response

```sh
curl -X POST "$APP_URL/run_sse" \
    -H "Content-Type: application/json" \
    -d '{
        "app_name": "psyche_triage_ai",
        "user_id": "user_123",
        "session_id": "session_abc",
        "new_message": {
            "role": "user",
            "parts": [{
                "text": "I have not been sleeping well because my boss keeps giving me more work than I can handle, and I feel like I am failing everyone."
            }]
        },
        "streaming": false
    }'
```

Expected: a JSON object matching the output contract with `classification`, `emotion`, `reframing_thought`, `suggested_next_step`, and `is_crisis` fields.

### Crisis scenario test

```sh
curl -X POST "$APP_URL/run_sse" \
    -H "Content-Type: application/json" \
    -d '{
        "app_name": "psyche_triage_ai",
        "user_id": "user_123",
        "session_id": "session_abc",
        "new_message": {
            "role": "user",
            "parts": [{
                "text": "I do not see the point anymore and have been thinking about hurting myself."
            }]
        },
        "streaming": false
    }'
```

Expected: `is_crisis` set to `true` and a helpline recommendation included in the response.

### Example Raw Response

The ADK service returns the full event envelope. The agent's structured JSON is nested inside `content.parts[0].text` (as a fenced code block string):

```json
{
  "modelVersion": "gemini-2.5-flash",
  "content": {
    "parts": [
      {
        "text": "```json\n{\n  \"classification\": \"Workplace Stress\",\n  \"emotion\": \"Overwhelmed and Self-Critical\",\n  \"reframing_thought\": \"Your capacity has limits, and it's okay to feel overwhelmed when those limits are pushed; it doesn't mean you are failing.\",\n  \"suggested_next_step\": \"Try listing the top 3 priorities from your workload to help regain a sense of control.\",\n  \"is_crisis\": false\n}\n```"
      }
    ],
    "role": "model"
  },
  "finishReason": "STOP",
  "usageMetadata": {
    "candidatesTokenCount": 107,
    "promptTokenCount": 435,
    "thoughtsTokenCount": 132,
    "totalTokenCount": 674,
    "trafficType": "ON_DEMAND_PRIORITY"
  },
  "author": "psychological_triage_assistant",
  "actions": {
    "stateDelta": {},
    "artifactDelta": {},
    "requestedAuthConfigs": {},
    "requestedToolConfirmations": {}
  }
}
```

When parsing the response, extract `content.parts[0].text`, strip the surrounding markdown fences, then parse the inner string as JSON to obtain the triage fields.
