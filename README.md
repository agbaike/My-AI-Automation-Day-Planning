My AI Automation Day Planning

Overview

This n8n workflow, named "My AI Automation Day Planning," is an automated daily planner powered by AI. It runs every morning at 8:00 AM to generate a personalized summary of your day's events from Google Calendar, includes a brief weather update for a specified city (defaulting to London or customizable via AI input), and delivers the plan via email (Gmail) and instant message (Telegram). The AI agent ensures the output is clear, positive, and organized, making it easy to start your day informed and motivated.

The workflow leverages n8n's AI capabilities to process data intelligently, fetch real-time information, and handle notifications seamlessly. It's designed for users who want a hands-off approach to daily organization, integrating calendar management, weather insights, and communication tools into a single automated process.

What It Does

Triggers Daily: Activates automatically at 8:00 AM every day using a schedule trigger.
Fetches Calendar Events: Pulls upcoming events from your Google Calendar for the current day and the next week (up to 10 events).

Retrieves Weather Data: Gets current weather conditions for a city (e.g., London) using the OpenWeatherMap API.

Generates a Plan Summary: An AI agent, powered by OpenAI's GPT-4o-mini model, compiles the calendar events into a concise, positive summary. It includes:
Date and time context.
A list of key events.
A short weather note.
Supportive language to encourage productivity.

Sends Notifications: Delivers the summary via:
Gmail as an email.
Telegram as a text message.

Optional Search Capability: If needed, the AI can perform Google searches via SerpAPI for additional context (e.g., event-related details).
Memory Management: Uses a simple memory buffer to retain context across interactions, limited to the last 7 messages for efficiency.

The AI follows strict writing guidelines: simple English, short paragraphs, clear headings, and a positive tone without negative or specific forbidden words.

Note: There is a disabled chat-based trigger (set for 7:00 AM) and unused nodes (e.g., Google Gemini model and a direct HTTP request for weather) in the workflow JSON. These can be enabled or removed as needed for customization.

Tools Used and Why

This workflow integrates several n8n nodes and external services to handle triggering, data fetching, AI processing, and output delivery. Here's a breakdown:

Schedule Trigger (n8n-nodes-base.scheduleTrigger): Used to start the workflow automatically at 8:00 AM daily. Chosen for its reliability in time-based automation, ensuring the plan is ready first thing in the morning without manual intervention.

AI Agent (n8n-nodes-langchain.agent): The core brain of the workflow. It processes inputs, calls tools, and generates the plan summary based on a custom prompt. Selected because it allows flexible AI orchestration, combining language models with tools for dynamic decision-making.

OpenAI Chat Model (n8n-nodes-langchain.lmChatOpenAi, GPT-4o-mini): Powers the AI agent for natural language generation. Chosen for its efficiency (low temperature of 0.2 for consistent outputs), cost-effectiveness, and strong performance in summarization tasks. It's configured with a system prompt for a "helpful assistant" role.

Memory Buffer (n8n-nodes-langchain.memoryBufferWindow): Maintains short-term context (last 7 interactions) using the workflow ID as a session key. Included to make the AI agent stateful, allowing it to reference prior data if the workflow evolves or runs multiple times.

Google Calendar Tool (n8n-nodes-base.googleCalendarTool): Fetches events from a specified calendar between the current day and one week ahead. Essential for integrating personal scheduling data, as it's the primary source for the daily plan.

OpenWeatherMap Tool (n8n-nodes-base.openWeatherMapTool): Retrieves weather data for a city provided by the AI. Preferred over custom HTTP requests for its built-in handling of API calls, error management, and simplicity in n8n.

SerpAPI Tool (n8n-nodes-langchain.toolSerpApi): Enables Google searches within the AI agent. Added for flexibility—if the plan requires additional real-time info (e.g., news or details about an event), the AI can query it without external intervention.

Gmail Tool (n8n-nodes-base.gmailTool): Sends the generated summary as a plain text email. Chosen for direct integration with Google services, allowing secure and reliable email delivery to a specified address.

Telegram Tool (n8n-nodes-base.telegramTool): Sends the summary as a text message to a specified chat ID. Selected for instant notifications on mobile devices, complementing email for quicker access.

Unused or disabled tools (e.g., Google Gemini for alternative LLM, direct HTTP Request for weather, and Chat Trigger) are present in the JSON but not active in the main flow. They could be alternatives or for future expansion (e.g., switching LLMs or enabling chat-based triggering).

![Workflow](docs/screenshots/image.png)

Setup Steps

To set up this workflow in your n8n instance, follow these steps:

Install n8n: If not already done, install n8n (self-hosted or cloud version). Ensure you have version compatible with the node types (e.g., langchain nodes require n8n 1.0+).

Import the Workflow:
Copy the provided JSON.
In n8n, go to the Workflows tab, click "Import from JSON," and paste the JSON.
Save the workflow.

Configure Credentials:
Replace all placeholders like "REPLACE_WITH_YOUR_CREDENTIAL" with actual credential IDs from n8n.

Set up the following credentials in n8n's Credentials section:
OpenAI API: API key for GPT-4o-mini.
Google Calendar OAuth2: OAuth2 credentials for calendar access.
OpenWeatherMap API: API key from openweathermap.org.
SerpAPI: API key from serpapi.com.
Gmail OAuth2: OAuth2 for Gmail sending.
Telegram API: Bot token and chat ID from Telegram.

In nodes:
Update "calendar" in Fetch Calendar's Events to your Google Calendar ID (e.g., primary or a specific calendar).
Set "sendTo" in Send a message in Gmail to your email address.
Set "chatId" in Send a text message in Telegram to your Telegram chat ID.
In OpenWeatherMap, the city is dynamically set by the AI (default to London if not specified).
Replace "YOUR_OPENWEATHERMAP_API_KEY" if using the HTTP Request node (though it's unused).

Customize Parameters (Optional):
Adjust the prompt in the AI Agent for different writing styles or additional features.
Change the schedule time in Daily 8am Trigger.
Enable the disabled 7am Chat Trigger if you want a conversational start (requires webhook setup).

Test the Workflow:
Click "Execute Workflow" in n8n to run a manual test.
Verify data flows: Check console for errors, ensure tools fetch data correctly, and confirm outputs are sent.

Activate: Toggle the workflow to "Active" in n8n for automatic daily runs.

Prerequisites:
Active accounts for OpenAI, Google (Calendar/Gmail), OpenWeatherMap, SerpAPI, and Telegram.
n8n instance with internet access for API calls.

How to Run

Manual Run: In n8n, open the workflow and click "Execute Workflow." This simulates the 8:00 AM trigger.
Automatic Run: Once activated, it runs daily at 8:00 AM (based on your server's timezone). No further action needed.
Monitoring: Use n8n's executions log to view past runs, inputs/outputs, and any errors.
Debugging: If issues arise, enable debug mode in nodes or check credential permissions.

What the Output Looks Like
The output is a concise, positive daily plan summary sent via email and Telegram.

Email Output
A structured message including:
Greeting
Date context
Weather summary
Ordered event list
Helpful reminders

Example structure:

Good morning,

Here is your plan for today, Monday, February 9, 2026:

1. Interview: Technical Support Engineer - CloudBridge Systems
   - Time: 9:00 AM to 10:00 AM
   - Location: Hamburg
   - Focus: SaaS troubleshooting, API diagnostics, identity access management, and client guidance.

2. Gym Workout Session
   - Time: 12:00 PM to 1:00 PM
   - Location: Hamburg
   - Activity: Strength and mobility training.

3. Interview: CRM Solutions Specialist - HubAxis Consulting
   - Time: 3:00 PM to 4:00 PM
   - Location: Hamburg
   - Focus: HubSpot architecture, automation workflows, pipeline configuration, and lifecycle design.

4. AI Automation Build Session
   - Time: 6:00 PM to 7:30 PM
   - Location: Hamburg
   - Activity: Enhancing workflow logic and event triggers for calendar synchronization testing.

Weather Note for New York:

- Clear sky
- Temperature around -5°C (feels like -11°C)
- Light wind from the northwest

Have a wonderful and productive day! Stay positive and enjoy every moment.
![Email Output](docs/screenshots/image-1.png)

Telegram Output
A concise version suitable for quick viewing:

Good morning! Here is your plan for Monday, February 9, 2026:

- 9:00-10:00 AM: Interview for Technical Support Engineer in Hamburg.
- 12:00-1:00 PM: Gym workout session in Hamburg.
- 3:00-4:00 PM: Interview for CRM Solutions Specialist in Hamburg.
- 6:00-7:30 PM: AI Automation Build Session in Hamburg.

Weather in New York: Clear sky, around -5°C, feels like -11°C, light northwest wind.

Have a great day filled with success and joy!
![Telegram Output](docs/screenshots/image-2.png)

Quick Tips
Stay energized and make the most of your day. You've got this!

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
