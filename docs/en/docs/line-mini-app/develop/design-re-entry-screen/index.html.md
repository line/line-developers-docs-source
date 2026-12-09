# Design screens for user re-entry

LINE MINI Apps are accessed repeatedly through multiple entry points beyond the initial launch path, such as history and favorites in the **MINI Apps** tab of the LINE app, as well as the [multi-tab view](https://developers.line.biz/en/docs/line-mini-app/discover/builtin-features/#multi-tab-view). If only an error message is displayed when a user re-enters a LINE MINI App, the user can't understand the situation and will leave without taking further action.

To help improve the user experience, this page provides screen design guidelines for when users re-enter with an invalid session and when they access the app after a service or campaign has ended.

<!-- table of contents -->

## Handling re-entry with an invalid session 

In LINE version 15.12.0 or later, even after closing a LINE MINI App, users can resume it from the multi-tab view within 12 hours if it's included in the 10 most recent usage items. When users resume or reopen a LINE MINI App from the multi-tab view, or re-enter it from history or favorites in the **MINI Apps** tab, a session may be determined to be invalid and an error-only screen may be displayed in the following cases:

- The user resumes the LINE MINI App from the multi-tab view within 12 hours of closing it, but the session expiration period defined by the LINE MINI App is shorter than 12 hours and has already passed at the time of resumption.
- The user reopens the LINE MINI App from the multi-tab view after more than 12 hours have passed.
- The user re-enters the LINE MINI App from history or favorites in the **MINI Apps** tab without a valid session.

Even when a user re-enters with an invalid session, we recommend using the following designs depending on your app's specifications rather than displaying an error-only screen.

### Show the current status and steps to resume 

Instead of leaving users unable to take any action on an error-only screen, display guidance that helps them understand what to do next, such as the current status and how to resume using the service.

The following example for a restaurant app shows a case where content can't be displayed without a valid session. It guides the user to scan the QR code at their table and explains what features become available by scanning it (such as viewing the menu and placing orders).

![](https://developers.line.biz/media/line-mini-app/develop/design-re-entry-screen/example-resume-steps-en.webp)

### Keep features that don't require authentication or a specific session available 

Even when a session is invalid, don't restrict access to the entire app with an error-only screen. Keep content that doesn't require authentication or a specific session available. In addition, display the steps to resume on the screen, or guide users through re-authentication or resumption at an appropriate time only when they perform actions that require authentication or a valid session, such as placing an order or making a reservation.

In the following example for a restaurant app, session-independent content and features such as browsing the menu remain available even when the session is invalid. While clearly showing how to order by placing a prompt to scan the QR code at the top of the screen (outlined in red), this design also encourages repeat visits and continued use by letting users check the menu before visiting.

![](https://developers.line.biz/media/line-mini-app/develop/design-re-entry-screen/example-content-and-resume-guide-en.webp)

As shown above, providing navigation suited to the nature of your service—such as a re-authentication link or a button to return to the app's top screen for reservations, e-commerce, membership services, or in-store ordering—encourages smooth resumption, repeat visits, and continued use.

## Handling access after a service or campaign ends 

Even when a LINE MINI App is for a limited-time campaign or a discontinued service, entry points may remain in places such as history or favorites in the **MINI Apps** tab, and users may still access the app after the campaign or service ends.

If you don't prepare an end notice page, a screen indicating only that the service is unavailable—such as an HTTP 503 error screen—will be displayed on re-entry, preventing users from realizing that the service or campaign has ended.

### Provide an end notice page and next-action links 

Anticipating that users may still access your LINE MINI App after a service or campaign ends, we recommend taking the following steps:

- **Provide an end notice page**: Instead of an error-only screen, display an announcement page that clearly states that the service or campaign has ended.
- **Provide links to next available actions**: Where possible, along with the end notice, include links to other resources users can access next, such as another LINE MINI App or a LINE Official Account offered by the same provider. Also stating what users can check or use at the destination makes it easier for them to choose their next action.

The following example clearly states that the campaign has ended, describes what information users can check at the destination, and includes a button linking to the LINE Official Account. When discontinuing a LINE MINI App service itself, similarly inform users that the service has ended and provide relevant links.

![](https://developers.line.biz/media/line-mini-app/develop/design-re-entry-screen/design-examples-ended-service-en.webp)
