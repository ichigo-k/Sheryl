# Sheryl

[![Java](https://img.shields.io/badge/Java-21-blue)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3-green)](https://spring.io/projects/spring-boot)
[![Spring AI](https://img.shields.io/badge/Spring%20AI-Bedrock-orange)](https://spring.io/projects/spring-ai)

Sheryl is a personal assistant you talk to on WhatsApp. Send her a message like *"what's on my calendar tomorrow?"* or *"reply to the last email from my lecturer and say I'll be there"*. She works out which tools to call, runs them against your Gmail and Google Calendar, and replies on WhatsApp.

It's a Spring Boot service built on Spring AI. The model runs on AWS Bedrock (Converse API), and Twilio carries the WhatsApp messages.

## How it works

```
WhatsApp ──▶ Twilio webhook ──▶ POST /sheryl/whatsapp-listen
                                        │
                                        ▼
                                 AgentService (Spring AI ChatClient + Bedrock)
                                        │  picks tools
              ┌─────────────────────────┼─────────────────────────┐
              ▼                         ▼                         ▼
        GmailTools               CalendarTools              WhatsAppTools
   list / send / reply /     list / create / update /    message / react /
   flag / delete / mark read   delete / search events       send file
                                        │
                                        ▼
                               reply sent back on WhatsApp
```

The model gets **14 tools**, each a Spring AI `@Tool` method:

| Area | Tools |
| --- | --- |
| Gmail | `list_gmail_messages`, `send_gmail_message`, `reply_gmail_message`, `flag_gmail_message`, `delete_gmail_message`, `mark_gmail_as_read` |
| Calendar | `list_calendar_events`, `create_calendar_event`, `update_calendar_event`, `delete_calendar_event`, `search_calendar_events_advanced` |
| WhatsApp | `whatsapp-message-tool`, `whatsapp-react-tool`, `whatsapp-send-file-tool` |

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/sheryl/whatsapp-listen` | Twilio webhook for incoming WhatsApp messages |
| `POST` | `/sheryl` | Send the agent a prompt directly (handy for testing) |
| `GET` | `/api/gmail/callback` | Google OAuth callback for Gmail and Calendar access |

## Running it

You need Java 21, an AWS account with Bedrock model access, a Twilio account with the WhatsApp sandbox or a WhatsApp sender, and a Google Cloud OAuth client with the Gmail and Calendar APIs enabled.

Set these environment variables:

```bash
AWS_REGION=us-east-1
AWS_ACCESS_KEY=...
AWS_SECRET_KEY=...
AWS_AI_MODEl=anthropic.claude-3-sonnet-20240229-v1:0   # any Bedrock Converse model id
TWILIO_ACCOUNT_SID=...
TWILIO_AUTH_TOKEN=...
TWILIO_PHONE_FROM=whatsapp:+14155238886
GMAIL_REDIRECT_URI=http://localhost:8080/api/gmail/callback
```

Put your Google OAuth client file at `src/main/java/com/sheryl/slackagent/services/credentials.json`. Don't commit the real one.

Then run:

```bash
./mvnw spring-boot:run
```

Or with Docker:

```bash
docker build -t sheryl .
docker run -p 8080:8080 --env-file .env sheryl
```

To receive messages, expose port 8080 (for example with `ngrok http 8080`). Then set the Twilio WhatsApp "when a message comes in" webhook to `https://<your-host>/sheryl/whatsapp-listen`.

## Tech stack

Java 21 · Spring Boot 3 · Spring AI (Bedrock Converse) · Google Gmail & Calendar APIs · Twilio · Docker
