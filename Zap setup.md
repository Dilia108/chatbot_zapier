# Zap setup

### Step 1 — Start the Zap

* Open Zapier dashboard, click Create → Zaps.

### Step 2 — Set the Trigger

* 1.- Select Zapier chatbot:

![Zapier Chatbot](Screenshots/image-1.png)

* 2.- Select trigger event: 

**New Chatbot Conversation** (naming may show as "New Conversation" or "Conversation Completed" depending on your account version — pick whichever matches "a conversation just happened")

* 3.- Select Chatbot in Configure step:

![Configure](Screenshots/image-2.png) 

* 4.- Testing Trigger setup:

![Trigger node](Screenshots/image.png)

**Note:** If it does not work open the url in incognito and test again (might because if the test is often sandboxed and doesn't fire real trigger events).

### Step 3 — Add the Action

* 1.- Select Google sheets:

![google sheet](Screenshots/image-3.png)

* 2.- Choose the action event: Create Spreadsheet Row

![action event](Screenshots/image-4.png)

* 3.- Connect your Google account and configure it

![spreadsheet](Screenshots/image-5.png)

![Mapping](Screenshots/image-6.png)

* After testing, I proceeded to re-map:

![re-mapping](Screenshots/image-7.png)


![Test](Screenshots/image-8.png)

### Step 4 — Test and publish

![Spreadsheet with test](Screenshots/image-9.png)

* Worklow:

![v2_workflow](Screenshots/image-10.png)

* Zapier dashboard:

![dashboard](Screenshots/image-11.png)

* Zapier history:

![zap_history](Screenshots/image-12.png)

**Zap Name:** Chatbot Conversation to Google Sheets Row

Currently as per setup, the line in google sheet will only be added once the exchange is considered completed - the trigger fires exactly 5 minutes after the last message is sent. Real-time per-message, is a limitation. 

