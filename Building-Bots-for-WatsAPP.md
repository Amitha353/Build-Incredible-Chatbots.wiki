Application Created - BotWorthy HR
* BotWorth <-----> (Recruitment Questions) <-----> watsapp

* Google Sheets <----> Webhooks on AWS Lambda <---> Dialog Flow <---> twilio <----> watsapp.

Step 1: Create Agent in DialogFlow
----------------------------------
* Sign in [Dialogflow](https://console.dialogflow.com)
* Create an Agent - BotHRWorthyBot

Step 2: The Whatsapp Sandbox
-----------------------------
* Whatsapp for Business is an application that offers an API service.
* It runs as a docker container for on-premise deployment. Or, it can be setup on AWS using a pre-built CloudFormation template.
* Use MySQL for storing data.
* Whatsapp requires to register a phone number and that will serve requests using [twilio](https://www.twilio.com/console/sms/whatsapp/learn)
* Create a new project and Continue.
* Programmable sms section -> Whatsapp - activate the sandbox.
* Store the listed number and send the requested message - join the sandbox.

Step 3: Twilio and Dialogflow Integration
------------------------------------------
* WhatsApp Business API + twilio   ------------------  Dialogflow

