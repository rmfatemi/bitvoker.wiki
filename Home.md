Welcome to the **bitvoker** wiki!

bitvoker is a notification system that receives raw messages over TCP, processes them through configurable rules and optional AI, and delivers notifications to 100+ destinations. This wiki covers configuration details beyond the basics in the README.

## Authentication

### Web UI Login

Set the `BITVOKER_USERNAME` and `BITVOKER_PASSWORD` environment variables to require login for the web interface. When these are not set, the UI is accessible without authentication.

```yaml
environment:
  - BITVOKER_USERNAME=admin
  - BITVOKER_PASSWORD=your_secure_password
```

Tokens are signed with HMAC-SHA256 and expire after 24 hours.

### TCP Message Authentication

To require authentication for incoming TCP messages, configure a `message_token` in the settings page. When a token is set, messages must be prefixed with the token:

```
TOKEN:your_secret:your actual message here
```

Messages without a valid token prefix will be rejected. If no `message_token` is configured, all messages are accepted.

## AI Configuration

bitvoker supports two AI providers for message processing:

### Meta LLAMA4 (default)

No configuration required. bitvoker connects to [meta.ai](https://www.meta.ai/) for free cloud-based processing. Subject to rate limits and regional availability.

### Ollama (self-hosted)

For local AI processing, configure the Ollama provider in settings:
- **Provider**: `ollama`
- **Model**: any model available in your Ollama instance (e.g., `gemma3:1b`)
- **URL**: your Ollama server URL (e.g., `http://localhost:11434`)

## Rule Configuration

Rules allow you to define precisely how incoming messages are processed, when AI should be involved, and where notifications should be sent. Rules are defined in YAML format.

> [!Important]
> All keys shown in the rule reference below are **required** for every rule definition. Make sure your rule configurations are complete by including every field, and leave the key empty if no customization is required (e.g., for regex fields to match any text, or an empty list for `sources` to match all sources).

### Rule Reference Structure

Here's the standard structure for a single rule. You can define multiple rules in a list.

```yaml
- name: example-rule-1             # Unique rule identifier (e.g., "critical-db-alerts")
  enabled: true                    # Enable or disable this rule (true/false - overrides all conditions below)
  preprompt: "briefly summarize logs" # Instructions prompt sent to the AI model along with the original received text
  match:                           # Rule matching conditions; all conditions must be met to trigger (combined using an AND operator)
    sources:                       # Source identifier; triggers if sender matches any of the listed IPs or hostnames.
                                   # Leave empty (e.g., sources: []) or null (e.g., sources: null) to match all senders.
      - "192.168.20.112"           # Sample source using IP address
      - "pve.home"                 # Sample source using hostname
    og_text_regex: "10\\.0\\.0\\.\\d+" # Regex to apply to the original received text.
                                   # Leave empty (og_text_regex: "") or null to match all text. (Note: \d+ matches one or more digits)
    ai_text_regex: "WARNING"       # Regex to apply to the AI-processed text.
                                   # Leave empty (ai_text_regex: "") or null to match all text.
  notify:                          # Conditions and destinations for sending notifications
    destinations:                  # Notification destinations.
                                   # Leave empty (destinations: []) or null to send to all configured and enabled destinations.
      - "Telegram"                 # Sample destination (must be enabled in global destinations settings)
      - "Slack"                    # Sample destination
    send_og_text:                  # Conditions for sending original received text
      enabled: false               # Enable/disable including original text in the notification (true/false)
      og_text_regex: ""            # Only send OG text if this regex matches OG text. Empty/null to always allow (if enabled).
      ai_text_regex: ""            # Only send OG text if this regex matches AI text. Empty/null to always allow (if enabled).
    send_ai_text:                  # Conditions for sending AI-processed text
      enabled: true                # Enable/disable including AI text in the notification (true/false)
      og_text_regex: "\\d+ alerts"  # Only send AI text if this regex matches OG text. Empty/null to always allow (if enabled).
      ai_text_regex: ""            # Only send AI text if this regex matches AI text. Empty/null to always allow (if enabled).
```

### Key Concepts

* **Matching (`match` block):**
    * All conditions within the `match` block (`sources`, `og_text_regex`, `ai_text_regex`) must be true for the rule to be triggered (they are combined with an AND operator).
    * For `sources`, if any of the listed IPs or hostnames match the sender, this condition is met (items in the list are ORed). If `sources` is empty (`[]`) or `null`, it matches any source.
    * `og_text_regex` and `ai_text_regex` use regular expressions to match patterns in the text. If a regex field is an empty string (`""`) or `null`, it matches any text for that condition.
        * *Regex Tip:* In the example `10.0.0.d+`, it should typically be `10\\.0\\.0\\.\\d+` to correctly match an IP address segment (escaping dots and using `\d+` for one or more digits). Similarly, `d+ alerts` should be `\\d+ alerts`.
* **Notifications (`notify` block):**
    * `destinations`: If this list is empty (`[]`) or `null`, the notification is sent to *all* destinations that are configured and enabled in bitvoker's main settings. If specific destinations are listed (e.g., `["Telegram"]`), the notification only goes to those, provided they are also globally enabled.
    * `send_og_text` & `send_ai_text`: These blocks control whether the original message and/or the AI-processed message are included in the notification.
        * The `enabled` flag is the master switch for sending that piece of text.
        * The nested `og_text_regex` and `ai_text_regex` within these blocks provide further *conditional* sending. For example, you might only want to send the AI text if the original text contained "URGENT". If these nested regex fields are empty/`null`, they don't impose additional restrictions beyond the main `enabled` flag.

### Example: Summarize Critical Errors

Here's a straightforward rule to summarize any incoming message containing "CRITICAL" from any source, and send only the AI summary to all enabled notification platforms:

```yaml
- name: summarize-critical-alerts
  enabled: true
  preprompt: "Provide a concise one-sentence summary of this critical alert."
  match:
    sources: null                  # Matches any source
    og_text_regex: "CRITICAL"      # Must contain "CRITICAL" in the original text
    ai_text_regex: null            # AI text can be anything for the rule to match
  notify:
    destinations: null             # Send to all configured and enabled destinations
    send_og_text:
      enabled: false               # Do not send the original text
      og_text_regex: null
      ai_text_regex: null
    send_ai_text:
      enabled: true                # Send the AI-processed text
      og_text_regex: null          # No extra condition based on original text for sending AI text
      ai_text_regex: null          # No extra condition based on AI text for sending AI text
```

### Special Considerations

1.  **Running bitvoker and Senders on the Same Host (Docker):**
If you are running bitvoker in a Docker container on the same server that generates the messages you intend to send to bitvoker (e.g., local log files or scripts), it's often recommended to run your bitvoker container using Docker's **`host` network mode** (`--network host`).
    * **Why?** Docker bridge networking will cause complications when trying to understand if the sender is the same as bitvoker's Docker host.
    * **Rule Configuration:** When using `host` network mode and sending messages from the host machine to bitvoker, you can then use `localhost` in the `sources` list of your rule to correctly identify messages originating from the host itself.
    For example:
    ```yaml
    match:
      sources:
        - "localhost"
    # ... rest of the rule
    ```
    If you still want to use bitvoker in bridge mode for networking, use `172.17.0.1` to match the incoming messages from the same host.

2.  **Generating Rules with AI Assistance:**
    If you're not entirely comfortable with YAML syntax or writing regular expressions, you can get help from an AI assistant!
    * **How?** Provide the complete **Rule Reference Structure** (the commented YAML example shown above) to a capable AI model (like Google's Gemini, OpenAI's ChatGPT, etc.).
    * Then, clearly describe what you want your rule to achieve. For instance:
        > "Using the provided bitvoker rule reference, create a rule named 'high-cpu-warning'. It should trigger if the original text from 'server-01' or 'server-02' contains 'CPU utilization over 90%'. The preprompt for the AI should be 'Explain the potential impact of sustained high CPU'. The notification should only send the AI-processed text to the 'Telegram' destination. The original text should not be sent."
    * The AI should then be able to generate the required YAML configuration for you to review and use.

It is recommended to test your rules multiple times before relying on them to make sure they behave as expected!
