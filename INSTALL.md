# Connect DataSay to Claude

With DataSay in Claude, you can ask Claude about your business: sales and P&L, ads, traffic, stock and returns. Claude gets the figures from your DataSay account. It can only read data. It cannot change data, settings or campaigns.

The setup takes about 5 minutes.

## Before you start

- You need a Claude Pro or Max plan and the Claude desktop app.
- You need a DataSay account with access to the Claude tools. Your DataSay contact turns on this access for you.

## Add the DataSay marketplace

**1. Open Plugins.** In the Claude desktop app, click **Plugins** in the left sidebar.

![The Plugins item in the left sidebar of the Claude app](images/step-01.jpg)

**2. Add a marketplace.** On the Plugins page, click **Add** at the top right, then click **Add marketplace**.

![The Add menu with Add marketplace](images/step-02.jpg)

**3. Choose "Add from a repository".** In the **Add marketplace** box, click **Add from a repository**. Do not choose "Browse Anthropic sources": DataSay is not in that list.

![The Add marketplace box with Add from a repository](images/step-03.jpg)

**4. Enter the DataSay marketplace.** In the box, type `DataVader-2025/datasay-claude-plugin`. If Claude shows **datasay-claude-plugin** under the box, click it.

![The box with DataVader-2025/datasay-claude-plugin typed in](images/step-04.jpg)

**5. Click Sync.** Claude shows a note: "Only add marketplaces you trust". This note is normal for every marketplace that is not from Anthropic. Click **Sync**.

![The Add marketplace box with the Sync button](images/step-05.jpg)

## Install the plugin

**6. Install the plugin.** Claude shows the **Datasay** plugin. Click **+** next to it. Then click the **Datasay** plugin to open its page.

If Claude shows the note "To sync it automatically, grant the Claude GitHub App access", close it. You do not need GitHub to use DataSay.

![The Datasay plugin with the + button](images/step-06.jpg)

## Connect your DataSay account

**7. Connect DataSay.** On the **Datasay** plugin page, under **Connectors**, click **Connect** next to **datasay** (or click **Finish setup** at the top right). You must do this step: the plugin alone does not connect to your data.

![The Datasay plugin page with the Connect button](images/step-07.jpg)

**8. Confirm the connector.** Claude shows the **Add custom connector** box. Make sure that the **MCP server URL** is `https://datasay.ai/api/mcp`. Claude also shows a note: "Only use connectors from developers you trust". This note is normal for connectors that are not from Anthropic. Click **Continue**.

![The Add custom connector box with the DataSay server URL](images/step-08.jpg)

**9. Add the connector.** Claude shows the sign-in settings for the connector. Do not change anything: the settings that Claude selected are correct. Scroll down if necessary and click **Add**.

![The sign-in settings of the connector with the Add button](images/step-09.jpg)

**10. Continue in your browser.** Claude opens a page in your web browser: "Finish connecting a connector?". This page is expected, because you started the connection in step 7. Click **Continue connecting**. If the page asks you to sign in to Claude, sign in with your Claude account.

![The Finish connecting a connector page in the browser](images/step-10.jpg)

**11. Sign in to DataSay.** The DataSay sign-in page opens. Check that the address of the page starts with `accounts.datasay.ai`. Sign in with the email address of your DataSay account, the same one that you use for the DataSay app, and complete the sign-in as you do in the DataSay app. If you are already signed in to DataSay in this browser, this page does not show. Do not click **Sign up**: a new account has no access to your business data.

![The DataSay sign-in page](images/step-11.jpg)

**12. Allow Claude to connect.** DataSay asks if Claude can connect to your account. Click **Allow**. Claude can then use the DataSay tools for you. The tools only read data. The orange note on this page is a standard note for every app that connects to an account.

You stay connected until you disconnect DataSay in Claude, or until you remove the access.

![The DataSay page that asks to allow Claude](images/step-12.jpg)

**13. Go back to the Claude app.** The browser shows "Finish in the desktop app". Check that **Sign-in provider** ends in `datasay.ai`. Click **Open desktop app**. If the browser asks to open Claude, click **Open**.

![The Finish in the desktop app page](images/step-13.jpg)

**14. Check the connection.** In the Claude app, the **datasay** connector now shows **Connected**. The setup is done.

![The datasay connector with the Connected status](images/step-14.jpg)

## Ask your first question

**15. Open a chat with DataSay.** On the **Datasay** plugin page, click **Try in chat**.

![The Try in chat button on the plugin page](images/step-15.jpg)

**16. Ask a question.** In the chat, type a question about your business and send it, for example _"How did sales change last month?"_. Claude answers with the figures of your business from DataSay. If Claude asks if it can use a DataSay tool, allow it.

Type `/investigate` before a question, as in the picture, to start an investigation of problems, possible reasons and actions for each team. Without it, Claude still uses the investigation for questions of that type.

![A question with /investigate in the chat box](images/step-16.jpg)

## Questions to try

- "How did sales and contribution margin (CM2) change last month compared with the month before?"
- "Which products are running out of stock?"
- "Which campaigns waste ad spend?"
- "Why did returns go up last month?"
- "What must each team do this week?"

If your question does not give a period, Claude uses this month: the 1st to the last complete day. On the 1st of a month, it uses last month. To use a different period, say it in the question, for example "in November".

## If something does not work

| Claude shows                                                     | What to do                                                                                               |
| ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| "Sign in to DataSay"                                             | Connect again: on the **Datasay** plugin page, click **Connect** (step 7).                               |
| "Your DataSay account does not have access to the DataSay tools" | Contact your DataSay contact. They turn on your access.                                                  |
| "DataSay cannot check your access now"                           | Wait one minute and try again.                                                                           |
| Claude does not use DataSay                                      | On the **Datasay** plugin page, make sure that the connector shows **Connected**. Then start a new chat. |

## Get new versions

When there is a new version of the plugin, open the **Datasay** plugin page and click **Update**.

## Your data

- Claude sends your questions to DataSay, and DataSay sends back the figures of your business. The tools only read data.
- Each person has a daily limit on how much data their questions can read.
- To remove DataSay, open **Plugins** and remove the **Datasay** plugin.
