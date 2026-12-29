# SOC Projects

Hands-on SOC analyst projects.

## SOC Automation Project

A home lab that sends a Splunk alert through an n8n workflow, has ChatGPT write a first-pass triage summary, and posts
it to Slack for an analyst to read.

The write-up with screenshots is available as
[PDF](Soc%20Automation%20Project.pdf) and [Word](Soc%20Automation%20Project.docx).

```mermaid
flowchart LR
    VM[Windows 10 VM] -->|event logs| SP[Splunk<br/>saved search + alert]
    SP -->|webhook POST| N8N[n8n webhook]
    N8N --> GPT[ChatGPT API<br/>gpt-4.1-mini]
    GPT --> SL[Slack channel]
```

### What was built

| Component | Role |
|---|---|
| Windows 10 VM | Generates Windows event logs |
| Splunk | Collects the logs in a project index; a saved search raises the alert |
| n8n | Runs in Docker Compose; receives the alert on a webhook and runs the workflow |
| ChatGPT API | Summarizes the alert |
| Slack | Receives the summary |

### Steps

1. Create the Windows 10 VM and forward its event logs to Splunk.
2. Create a saved search in Splunk with a webhook alert action.
3. Run n8n with Docker Compose and add a Webhook node to receive the alert.
4. Pass the alert name and result fields to the ChatGPT node. The prompt asks a "Tier 1 SOC analyst assistant" for a
   summary, IOC enrichment, a severity rating with MITRE ATT&CK mapping, and recommended actions.
5. Post the reply to a Slack channel.
6. Trigger a test alert and follow it through each stage.

### The detection

The test alert is named `Test-Brute-Force`. The Splunk screenshots show Windows Security events 4624 (successful logon)
and 4672 (special privileges assigned), and the sample alert passed to ChatGPT is a 4624 event. It was used to test the
pipeline. A real brute-force rule would count failed logons (event 4625) per account or source over a time window.

### Limitations

- The search query, alert settings, `docker-compose.yaml` and n8n workflow export are not in this repo, only screenshots.
- No threat intelligence source is connected in the workflow shown, so "IOC enrichment" would come from the model
  itself and has to be checked by an analyst.
- The Slack message on the last page shows a different host and user from the lab VM. Read it as an example of the
  output format, not as a result from this lab.
- n8n runs over plain HTTP with secure cookies turned off. That is acceptable only on a private lab network.
- Alert data is sent to an outside API, which needs approval and redaction in a real environment.
- `environment` is misspelled in the Compose file screenshot. Docker Compose needs the correct spelling.

### Later work

- [n8n-IR-Workflow](https://github.com/BryanJ417/n8n-IR-Workflow): the larger version of this idea, with separate
  playbooks by alert category
- [Detection-Rules](https://github.com/BryanJ417/Detection-Rules): Splunk detection rules, including brute force
