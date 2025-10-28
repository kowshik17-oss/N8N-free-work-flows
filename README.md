
# How to use the templates

1. Go to your **n8n** with installed **@devlikeapro/n8n-nodes-waha** node.
2. **Add new workflow**
3. Import one of the **templates** with either:
    1. **Copy & Paste** the template JSON
    2. **Import from URL** and paste the URL of the template JSON
4. Follow the **Set up steps** in the template README
5. Adjust the workflow to your needs

# Workflows Templates

<!-- toc -->

  * [WhatsApp Bot](#whatsapp-bot)
  * [WhatsApp Typebot Integration](#whatsapp-typebot-integration)
  * [WhatsApp Chatwoot Integration](#whatsapp-chatwoot-integration)
  * [Send WhatsApp QR code for authorization to Email](#send-whatsapp-qr-code-for-authorization-to-email)
  * [Send Bulk Messages API](#send-bulk-messages-api)
  * [Forward WhatsApp text messages to email](#forward-whatsapp-text-messages-to-email)
  * [Fetch image, Rotate and Send it back](#fetch-image-rotate-and-send-it-back)
  * [Send custom HTTP request to WAHA API](#send-custom-http-request-to-waha-api)
  * [Restart server at midnight](#restart-server-at-midnight)
  * [WAHA Trigger Explanation](#waha-trigger-explanation)
- [Contribute](#contribute)

<!-- tocstop -->

<hr>

## WhatsApp Bot

<p align="center">
    <img 
        src="./chatting-template/workflow.png"
        height=400
    />
</p>

Simple WhatsApp Bot template that replies with **"pong"** if received **"ping"** and sends Image if received
**"image"**.

[**Read more ->**](./chatting-template)

<hr>

## WhatsApp Typebot Integration

<p align="center">
    <img 
        src="./whatsapp-typebot/workflow.png"
        height=300
    />
    <img 
        src="./whatsapp-typebot/typebot.png"
        height=300
    />
</p>

Integrate [Typebot](https://typebot.io/) with [Self-Hosted WhatsApp API (WAHA)](https://waha.devlike.pro) to send
messages to WhatsApp via [n8n](https://n8n.io/).

[**Read more ->**](./whatsapp-typebot)

<hr>

## WhatsApp Chatwoot Integration
<p align="center">
    <img 
        src="./chatwoot/screenshot.png"
        height=300
    />
</p>

You can integrate
[WAHA](https://waha.devlike.pro)
with
[ChatWoot](https://www.chatwoot.com/)
to receive and send messages to WhatsApp via n8n.

[**Read more ->**](./chatwoot)

<hr>

## Send WhatsApp QR code for authorization to Email

<p align="center">
    <img 
        src="./send-qr-code-to-email/workflow.png"
        height=400
    />
</p>

Send **QR code** to **Email** when session it's in `SCAN_QR_CODE` status.

[**Read more ->**](./send-qr-code-to-email)

<hr>

## Send Bulk Messages API

<p align="center">
    <img 
        src="./send-bulk-messages/workflow.png"
        height=400
    />
</p>

Forward all WhatsApp incoming text messages to the Email.

[**Read more ->**](./send-bulk-messages)

<hr>

## Forward WhatsApp text messages to email

<p align="center">
    <img 
        src="./forward-all-text-messages-to-email/workflow.png"
        height=400
    />
</p>

Forward all WhatsApp incoming text messages to the Email.

[**Read more ->**](./forward-all-text-messages-to-email)

<hr>

## Fetch image, Rotate and Send it back

<p align="center">
    <img 
        src="./fetch-image-rotate-and-send-it-back/workflow.png"
        height=400
    />
</p>

[**Read more ->**](./fetch-image-rotate-and-send-it-back)

<hr>

## Send custom HTTP request to WAHA API

<p align="center">
    <img 
        src="./send-custom-http-request-to-waha/workflow.png"
        height=400
    />
</p>

Template how to send custom HTTP request to WAHA API. It sends video message on incoming message with text "video".

[**Read more ->**](./send-custom-http-request-to-waha)

<hr>

## Restart server at midnight
<p align="center">
    <img 
        src="./restart-server-at-midnight/workflow.png"
        height=400
    />
</p>

Restart server at midnight.

[**Read more ->**](./restart-server-at-midnight)

<hr>

## WAHA Trigger Explanation

<p align="center">
    <img 
        src="./waha-trigger-explanation/workflow.png"
        height=400
    />
</p>


Explanation of **WAHA Trigger** node

[**Read more ->**](./waha-trigger-explanation)

<hr>
