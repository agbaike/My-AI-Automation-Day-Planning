Setup Guide for My AI Automation Day Planning Workflow

This document provides detailed, step-by-step instructions for setting up the "My AI Automation Day Planning" workflow in n8n. It assumes you have a running n8n instance (self-hosted or cloud). If you're new to n8n, refer to the official n8n documentation for installation.

Prerequisites
An active n8n account/instance.

Accounts and API keys for the following services:
OpenAI (for AI model access).
Google (for Calendar and Gmail via OAuth2).
OpenWeatherMap (free API key).
SerpAPI (for Google search integration).
Telegram (Bot token and chat ID).

The workflow JSON file (provided in the repository or copied from the original setup).

Step 1: Import the Workflow into n8n
Log in to your n8n instance.
In the left sidebar, click Workflows to open the workflows dashboard.
Click the + New button in the top-right corner, then select Import from file/URL (or use the import icon if visible).

In the import dialog:
Paste the workflow JSON into the text area, or upload the JSON file.
Click Import.

The workflow will appear in the editor. Give it a name like "My AI Automation Day Planning" if not already set.
Click Save in the top-right to persist the workflow.

Note: If nodes appear red (missing), ensure your n8n version supports LangChain nodes (n8n 1.0+). Update n8n if needed via the settings menu.

Step 2: Create and Configure Credentials
n8n uses credentials to securely store API keys and OAuth details. Create these in the Credentials section.

In the left sidebar, click Credentials.
Click + Add Credential in the top-right.
For each service below, select the credential type, fill in details, and save. Assign meaningful names (e.g., "My OpenAI Key").

Required Credentials
OpenAI API (for the "OpenAI Summary generator" node):
Type: "OpenAI API".
Fields: Enter your OpenAI API key (from platform.openai.com).
In the workflow editor, open the "OpenAI Summary generator" node, go to the Credentials tab, and select this credential.

Google Calendar OAuth2 (for the "Fetch Calendar's Events" node):
Type: "Google Calendar OAuth2 API".
Follow the OAuth2 setup: Click Connect with Google, grant permissions for Calendar access.
Note: Enable the Google Calendar API in your Google Cloud Console if not already (under APIs & Services > Enabled APIs).
In the node, select this credential and set the Calendar ID (e.g., "primary" or a specific email).

OpenWeatherMap API (for the "OpenWeatherMap" node):
Type: "OpenWeatherMap API".
Fields: Enter your API key (sign up at openweathermap.org for a free key).
In the node, select this credential. The city is dynamic (AI-set), but test with "London" or your location.

SerpAPI (for the "Search info on Google" node):
Type: "SerpApi".
Fields: Enter your API key (from serpapi.com).
In the node, select this credential.

Gmail OAuth2 (for the "Send a message in Gmail" node):
Type: "Gmail OAuth2".
Follow OAuth2: Click Connect with Google, grant permissions for email sending.
Note: Enable the Gmail API in Google Cloud Console.
In the node, select this credential and set "sendTo" to your email (e.g., "your.email@example.com").

Telegram API (for the "Send a text message in Telegram" node):
Type: "Telegram API".
Fields: Enter your Bot Token (create a bot via @BotFather on Telegram) and optionally the Chat ID (get it by messaging your bot and checking updates via the API).
In the node, select this credential and set "chatId" to your personal or group Chat ID.

Pro Tip: After creating each credential, test it in the credential editor by clicking Test credential (if available) to verify connectivity.
Step 3: Configure Workflow Nodes

Open the imported workflow in the editor.
For each node (double-click to edit):
Assign the corresponding credential from Step 2.
Update placeholders:
In "Fetch Calendar's Events": Set "calendar" to your Calendar ID (click the list to select).
In "OpenWeatherMap": The city is AI-dynamic; leave as is or test statically.
In "Send a message in Gmail": Set "sendTo" to your email.
In "Send a text message in Telegram": Set "chatId" to your Telegram ID.
In "Daily 8am Trigger": Adjust the hour if needed (e.g., for a different time zone).

Review the AI Agent prompt: Double-click "Day planner AI Agent" and ensure the text aligns with your needs (e.g., city default).
Click Save after changes.

Step 4: Test the Workflow

In the workflow editor, click Execute Workflow (play button) in the top-right to run manually.
Monitor the canvas: Nodes should turn green as they succeed. Watch for outputs in the node previews (click the eye icon).
Check results:
Verify calendar events are fetched (output in "Fetch Calendar's Events").
Ensure the AI generates a summary (visible in the AI Agent node output).
Confirm email and Telegram messages are sent (check your inbox and Telegram app).

View execution logs: In the left sidebar, click Executions, select the run, and inspect inputs/outputs for each node.
If using the disabled "7am Daily Trigger" (chat-based), enable it, save, and test via the generated webhook URL (copy from the node and POST to it).

Expected Output: You should receive an email and Telegram message like the example in the README, with your calendar events and weather.
Step 5: Activate and Schedule

In the editor, toggle the Active switch in the top-right to "On".
The workflow will now run automatically at 8:00 AM daily (server time).
Monitor via the Executions tab for ongoing runs.

Common Errors and Fixes

Error: "Invalid Credentials" or "Authentication Failed"
Fix: Double-check API keys/OAuth grants. Re-create credentials and re-authenticate. Ensure scopes are correct (e.g., Google needs "calendar.readonly" for events).

Error: "Node Not Found" or Red Nodes
Fix: Update n8n to the latest version (Settings > About > Check for updates). Install missing community nodes if using extras.

Error: "API Rate Limit Exceeded" (e.g., OpenAI or OpenWeatherMap)
Fix: Check usage in the service dashboard. Use a paid tier or add delays (via a Wait node). For testing, reduce limits in nodes.

Error: "No Events Fetched" from Google Calendar
Fix: Ensure the Calendar ID is correct and has events in the time range. Test the node standalone by clicking Execute Node.

Error: "City Mismatch in Weather" (e.g., wrong location reported)
Fix: In the AI Agent prompt, add explicit instructions like "Use the most common location from events for weather." Or hardcode city in OpenWeatherMap node for testing.

Error: "Email/Telegram Not Sent"
Fix: Verify "sendTo" and "chatId" are correct. Check spam folders. For Telegram, ensure the bot is added to your chat and has send permissions.

General Timeout or Connection Issues
Fix: Ensure your n8n instance has internet access. Restart n8n. For self-hosted, check firewall/proxy settings.

AI Output Not Positive/Formatted Correctly
Fix: Edit the prompt in "Day planner AI Agent" to reinforce rules (e.g., add "Always use Hamburg for weather if events are there").

Error: Telegram 404 Not Found (e.g., when calling api.telegram.org/bot<token>/getUpdates)
Why: Incorrect or incomplete bot token, missing characters, extra spaces, wrong part copied, bot deleted, or URL typo (e.g., getUpdatet instead of getUpdates).
Fix:
Verify token in BotFather: Send /mybots, select bot, click API Token, copy carefully.
Rebuild URL: https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates (no spaces, HTTPS, bot prefix).
Test in browser; expect {"ok":true,"result":[]}.
If still 404, regenerate token via /token in BotFather, or confirm bot exists by sending a message.
In n8n HTTP Request: Use GET, correct URL; execute node.

Error: OpenAI "Insufficient quota detected"
Why: API key credits used up, billing not active, monthly limit reached.
Fix:
Identify provider in Day planner AI Agent node (Credentials/Model).
For OpenAI: Check https://platform.openai.com/usage for balance; https://platform.openai.com/account/billing to add payment; https://platform.openai.com/account/billing/limits to set soft/hard limits (e.g., $5/$10).
Create new API key at https://platform.openai.com/api-keys.
Update n8n OpenAI credential with new key.
Switch to lighter model (e.g., gpt-4o-mini) if needed.
Execute workflow to test.

Error: OpenWeatherMap 401 Invalid API key
Why: Incorrect URL formatting (e.g., units glued to key), subscription/endpoint mismatch (e.g., using /data/2.5/weather with One Call 3.0 plan), hidden spaces in key, key not activated, or wrong plan.
Fix:
Test correct URL in browser: https://api.openweathermap.org/data/2.5/weather?q=London&units=metric&appid=<YOUR_KEY> (ensure & separators).
If mismatch, subscribe to correct plan (e.g., Current Weather Data for /2.5; One Call by Call for /3.0).
Create new key in OpenWeatherMap dashboard if needed.
In n8n, prefer HTTP Request node over OpenWeatherMap node: GET, URL https://api.openweathermap.org/data/2.5/weather, Query: q=London (or dynamic {{$json.city || "Berlin"}}), units=metric, appid=<KEY>. Set Authentication to None.
Use Import cURL for exact setup: curl -X GET "https://api.openweathermap.org/data/2.5/weather?q=London&units=metric&appid=<KEY>".
For dynamic city: Use expression in q, e.g., {{$json.chatInput || "Berlin"}}; run previous nodes first for preview.

Error: "Couldn't connect with these settings" (OpenWeatherMap credential)
Why: Credential validation fails due to plan limits or endpoint issues, even if key works elsewhere.
Fix: Switch to HTTP Request node with direct key (as above); avoid built-in credential for flexibility.

Error: "Execute previous nodes for preview" or No Items Sent
Why: Node lacks input data from previous nodes; common with expressions like {{$json.chatInput}}.
Fix: Temporarily hardcode values (e.g., q=London); execute previous nodes first; or use fallback in expressions.

Error: AI Agent Fails with Simple Memory Sub-Node Error
Why: Invalid systemMessage (e.g., "=" alone as expression), missing Session ID.
Fix:
In Day planner AI Agent: Set systemMessage to valid text (e.g., "You are a helpful assistant") without leading =, or leave blank.
In Simple Memory: Set Session ID to "day-planner" or {{$workflow.id}} or {{$now.format('YYYY-MM-DD')}}.

If issues persist, check n8n's community forum or enable debug logging in nodes for more details. For advanced troubleshooting, export execution data and review JSON outputs.
