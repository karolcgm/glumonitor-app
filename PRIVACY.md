# Privacy policy

Last updated: 18 December 2026 (version 0.9.3).

## The apps
- Your glucose and pump data go from Medtronic CareLink straight to your own device.
- You sign in on Medtronic's page. Session tokens stay on your device. The optional automatic sign-in on Windows stores your login encrypted by Windows, on that computer only.
- History, notes, the meal journal and logs are kept locally on your device. Logs mask passwords, tokens and e-mail addresses.
- The Windows program asks GitHub once a day whether there is a newer release. It sends none of your data; you can turn this off.
- The phone counts steps only if you allow the physical activity permission; they are kept on the phone for up to 100 days.
- No advertising and no analytics.
- Unless you switch on the AI consultation or shared family markers, or send app feedback, Anomaly Labs receives none of your data.

## The AI consultation service (phone, optional)
It is off until you switch it on and accept the terms in the app. An access code is then created automatically for the followed account.

When you ask a question, the app sends to our server:
- glucose readings, insulin doses, entered carbohydrates and events (activity, infection, fast sugar, reservoir change, pump alarm "insulin flow blocked") from up to the last 30 days,
- the meal description or question you typed or dictated, and up to two photos you choose to attach (of the meal or a nutrition table), your earlier notes and meal advice saved on the phone, and the settings you filled in for the consultation (including, if you entered them, age, weight, height, food allergies, health conditions such as coeliac disease and favourite foods),
- if the phone is marked as the patient phone: step counts from the last two hours,
- a one-way hash made from the followed patient's CareLink account name and pump number, so that one code serves one family; the account name and the pump number themselves are never sent,
- a public key generated on your device, used to sign requests.

No names, passwords or device serial numbers are sent. Please do not type or say names, and keep faces and documents out of photos. Requests and answers are encrypted end to end between the app and our server.

Photos are passed to the AI model to prepare the answer and are not stored on the server. The microphone is used only while you dictate: speech is turned into text by the speech recognition service of your phone (on most phones Google's, which may process the audio online under its own privacy policy). Our server receives only the text. The answer is produced with an AI model provided by Anthropic, which receives a summary of the data above and your text.

For food from shops or restaurant chains the AI model may run a web search for the nutrition data; the search query contains the product or restaurant name, not your glucose data.

- Raw readings and doses are used only to prepare the answer and are not stored on the server.
- The conversation (the summary sent to the model, your text and the answers) is kept encrypted for up to 15 minutes so that you can ask follow-up questions, then deleted.
- Only if you agree in the app to help improve the engine, the conversation is kept encrypted for 24 hours, so that it can be used to improve the engine (the administration panel does not display its content). It is tied only to your anonymous access code, so that you can withdraw it. After 24 hours it is deleted automatically. In return the daily limit of questions is doubled.
- The server keeps counters of questions per access code and per day to enforce limits.
- Health data is processed only with your consent; for a child, the consent of a parent or guardian is required. You can switch the service off at any time in Options → AI.

## Shared family markers (phone, optional)
Off until you switch it on in Options → General, separately on each phone. Fast sugar, activity and illness markers, meals with the advice you received, your notes and, from the patient phone, step counts in five-minute steps are then sent to our server so that the other phones following the same patient can download them. Each phone downloads an entry once and keeps it locally. On the server the entries are stored encrypted and deleted after 24 hours at the latest. Requests carry the same account hash, access code and device key as the AI consultation.

## App feedback (optional)
What you write under "App feedback" is sent to our server together with the app version and language, stored encrypted, read by the author and deleted after 180 days. Do not include names or glucose results.

## Contact
Open an issue in this repository or write to the address given in the README.
