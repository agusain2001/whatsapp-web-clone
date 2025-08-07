# Sample WhatsApp Webhook Payloads

This folder contains sample JSON files that simulate WhatsApp Business API webhook payloads.

## Files Structure

- `webhook_payload_01.json` to `webhook_payload_15.json`: Message payloads with different types
- `webhook_payload_16.json` to `webhook_payload_25.json`: Status update payloads

## Message Types Included

1. **Text Messages**: Plain text messages with various content
2. **Image Messages**: Photo sharing with captions
3. **Audio Messages**: Voice messages and audio files
4. **Document Messages**: PDF, DOCX, XLSX, PPTX files
5. **Video Messages**: Video files with captions

## Status Updates

The payloads include status updates for:
- `sent`: Message was sent
- `delivered`: Message was delivered to recipient
- `read`: Message was read by recipient

## Usage

Run the payload processor to insert these into MongoDB:

```bash
cd server
node processPayloads.js
```

This will:
1. Read all JSON files from this folder
2. Process message payloads and insert into `processed_messages` collection
3. Process status payloads and update message statuses
4. Create user records in the database

## Payload Structure

Each payload follows the WhatsApp Business API webhook format:

```json
{
  "object": "whatsapp_business_account",
  "entry": [
    {
      "id": "BUSINESS_ACCOUNT_ID",
      "changes": [
        {
          "value": {
            "messaging_product": "whatsapp",
            "metadata": {...},
            "contacts": [...],
            "messages": [...] // or "statuses": [...]
          },
          "field": "messages"
        }
      ]
    }
  ]
}
```

## Contact Information

Sample users included in the payloads:
- John Doe (919876543210)
- Sarah Wilson (918765432109)  
- Mike Johnson (917654321098)
- Emma Davis (916543210987)
- Alex Chen (915432109876)
