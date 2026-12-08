# Webhook verification — questions for the technical team

## Context

The API Backoffice documentation describes two ways to enable a webhook:

- `webhook.enable` — `POST /Notification/Webhooks/{id}/Enable` enables the webhook without any verification of its URL.
- Enabling with verification, in two steps:
  1. `webhook.send-verification-code` — `GET /Notification/Webhooks/{id}/Verification?sendCode=true`. ProAbono sends a POST request carrying a verification code to the URL of the webhook. The call returns `200`, and its body is the content returned by the URL of the webhook.
  2. `webhook.verify` — `POST /Notification/Webhooks/{id}/Verification?code={code}&echo=true`. The code received at the URL is submitted back. If it is correct, the webhook is enabled.

These actions are documented in `shared/ProAbonoBO/resources/platform/webhook/`. The points below are still unknown, so the documentation of step 2 has no response section and does not explain `echo`.

## Questions

1. **GET without `sendCode=true`** — what does `GET /Notification/Webhooks/{id}/Verification` do when `sendCode` is absent or `false`? Does it return a verification state, or is `sendCode=true` mandatory?
2. **Request sent to the URL of the webhook** — what is the format of the body ProAbono posts to that URL, and which field carries the code? A real sample is welcome. What is the format of the code (characters, length)? Does the code expire? Does a new `GET …/Verification?sendCode=true` invalidate the previous code?
3. **`echo` parameter** — what does `echo=true` do on `POST /Notification/Webhooks/{id}/Verification`, and is it mandatory?
4. **Response of the POST** — when the code is correct, is the response `200` with the updated webhook and `StateLife` set to `Ok`, as for `webhook.enable`? When the code is wrong, which HTTP status and which body are returned?
