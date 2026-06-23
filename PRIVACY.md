# Privacy Policy

The Salesforce Inspector Ultra Safari extension communicates directly between the user's browser (Safari on macOS, iOS, or iPadOS) and the Salesforce servers. No data is sent to other parties, except when the user explicitly triggers an AI feature (see below).

## Data Handling

We save some information in browser storage to avoid redundant queries and preserve user extension preferences. None of the saved elements are related to Salesforce SObject data (Account, Contact, etc.).

The extension communicates via the official Salesforce webservice APIs on behalf of the currently logged in user. This means the extension will be capable of accessing nothing but the data and features the user has been granted access to in Salesforce.

On macOS, all Salesforce API calls from the Inspector re-use the access token/session used by the browser to access Salesforce (or a token generated via the connected-app OAuth flow if API Access Control is enabled). To acquire this access token the extension requires permission to read browser cookie information for Salesforce domains.

On iOS and iPadOS, cookie reuse may be restricted by Safari's privacy protections. In this case, the extension uses the connected-app OAuth flow to obtain a session token.

## AI Feature Data Disclosure

This extension includes optional AI-powered features:

- **AI SOQL** — generates SOQL queries from natural-language prompts.
- **AI Debug Log Chat** — answers questions about an open Apex debug log.

### These features are opt-in and inert by default.

They only activate when you:

1. Configure an API key for a supported provider (Anthropic Claude, OpenAI, Google Gemini, or DeepSeek) in the extension's Options page.
2. Manually trigger a request by clicking a button or sending a prompt.

### What is sent to the AI provider

When you trigger an AI feature, the following data is included in the API request to your chosen provider:

- Your natural-language question or prompt.
- **For AI SOQL:** Salesforce schema metadata (SObject names, field names, field types) needed to generate an accurate query. This is metadata only — no record-level data.
- **For AI Debug Log Chat:** The content of the currently open Apex debug log. Debug logs may contain class names, method names, variable values, SOQL queries, and other execution details from your org.

### What is NOT sent

- Your Salesforce session token, password, or credentials.
- Salesforce record data (Account, Contact, Opportunity, etc.) — unless it happens to appear in a debug log you have open.
- Browsing history, extension configuration, or usage analytics.
- Data to any server other than the provider's official API endpoint.

### Your API key

Your API key is stored locally in browser storage. It is transmitted only to the provider you configured — never to any intermediary, proxy, or third-party service.

### Provider data handling

By using the AI features, you acknowledge that prompt content is sent to a third-party AI provider and is subject to that provider's terms of service and data handling policies. Review your provider's privacy policy before use:

- [Anthropic (Claude) Privacy Policy](https://www.anthropic.com/privacy)
- [OpenAI Privacy Policy](https://openai.com/policies/privacy-policy)
- [Google AI (Gemini) Privacy Policy](https://ai.google.dev/gemini-api/terms)
- [DeepSeek Privacy Policy](https://www.deepseek.com/privacy)

If your Salesforce org contains regulated, sensitive, or personal data, consult your organization's data governance policies before enabling AI features.

## Local Storage Policy

Local storage objects are sets of data that can be stored on your browser by this extension. We use local storage to remember your:

- Query History
- Saved Queries
- Environment type (PROD or Sandbox)
- Client Id @ Session Id (only if you're using the extension with a Connected App)
- AI Provider selection and API key (only if you configure AI features)
- Extension preferences and UI customization settings

We do not use local storage for any other purpose. You may erase local storage data through Safari's settings:

- **macOS:** Safari → Settings → Privacy → Manage Website Data.
- **iOS/iPadOS:** Settings → Apps → Safari → Clear History and Website Data, or manage per-site data in Safari settings.

## No Telemetry

This extension does not collect, transmit, or store any analytics, telemetry, crash reports, or usage data. There is no "phone home" behavior of any kind.

To validate the accuracy of this description, inspect the source code or monitor the network traffic in Safari's Web Inspector.
