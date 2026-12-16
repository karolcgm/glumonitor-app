# Privacy policy

Last updated: 16 December 2026.

## The downloadable apps today
- Your glucose and pump data go from Medtronic CareLink straight to your own device. Anomaly Labs receives none of it.
- You sign in on Medtronic's page. Session tokens stay on your device. The optional automatic sign-in on Windows stores your login encrypted by Windows, on that computer only.
- History and logs are kept locally on your device. Logs mask passwords, tokens and e-mail addresses.
- The Windows program asks GitHub once a day whether there is a newer release. It sends none of your data; you can turn this off.
- No advertising and no analytics.

## The AI consultation service (in preparation, not in the current download)
It is off until you switch it on and enter an access code. When you ask a question, the app sends to our server:
- glucose readings, insulin doses, entered carbohydrates and events (activity, infection, fast sugar),
- the meal description or question you typed, and the settings you filled in for the consultation,
- a one-way hash of the followed patient's CareLink account name, so that one code serves one family.

No names, passwords or device serial numbers are sent. Please do not type names into questions. The answer is produced with an AI model provided by Anthropic.

- A conversation is kept for up to 15 minutes so that you can ask follow-up questions, then deleted.
- Only if you agree to help improve the engine, the conversation is kept for 24 hours, without a link to your code, where the author may read it. After that it is deleted automatically. You can withdraw it earlier in the app.
- Health data is processed only with your consent; for a child, the consent of a parent or guardian is required.

## Contact
Open an issue in this repository or write to the address given in the README.
