# GA4 Measurement Protocol Wascer

A Google Tag Manager **server** tag that sends the purchase event to Google
Analytics 4 through the Measurement Protocol. It carries the session, the buyer
location and the buyer data, so a sale reported by the server lands in the right
session and in the right place on the map.

Built by [Wascer](https://wascer.com) for the server containers we host, and free
for anyone to use.

## What the template does

1. Sends `purchase` to GA4 through the Measurement Protocol.
2. Carries `client_id` and `session_id`, so the sale joins the session that started it.
3. Builds `user_location` from city, state and country. The state can come as
   `SP`, `São Paulo` or `BR-SP`, and leaves as the `BR-SP` format GA4 accepts.
4. Normalizes and hashes buyer data with SHA-256. Values that are already hashed
   pass through unchanged.
5. Carries tax, shipping, coupon, affiliation and payment type when you map them.
6. Accepts `consent`, `device`, `user_properties` and your own purchase parameters.
7. Has a test mode that validates the sale against GA4 without recording it.

## Installation

1. In your **server** container, open **Templates**, then **Tag Templates**,
   then **New**.
2. Open the three dot menu and choose **Import**.
3. Pick `template.tpl` from this repository and save.
4. Create a tag from the template, fill in the fields below, and attach a trigger.

The field labels inside the template are in Portuguese. The table below gives
each one in English.

## Fields

| Field | Type | What it does |
|---|---|---|
| Measurement ID | Text | The web stream the sale goes to, as `G-XXXXXXX`. |
| API Secret | Text | Measurement Protocol secret created in the same stream. |
| Sessão (Session) | Group | `client_id` and `session_id`, plus optional session number, user id, timestamp, IP override and engagement time. |
| Venda (Purchase) | Group | `transaction_id`, `value`, `currency` and `items`, plus optional tax, shipping, coupon, affiliation and payment type. |
| Localização (Location) | Group | City, state and country, or a ready `user_location` object. Default country, and an option to fall back to the buyer address when there is no location and no IP. |
| Dados do comprador (Buyer data) | Group | Email, phone, first name, last name, street, city, state, postal code and country, or a ready `user_data` object. Hashed before sending. |
| Mais opções (More options) | Group | `consent`, `device` and `user_properties` objects, custom purchase parameters, and the test mode. |

## Requirements

A Google Tag Manager **server** container, and a GA4 web stream with a
Measurement Protocol API secret.
Templates published by Wascer are tested against the container images we host.

## Support

Open an issue in this repository, or reach the team at
[wascer.com](https://wascer.com). If you host your server container with Wascer,
support is included in your plan.

## License

Apache License 2.0. See [LICENSE](LICENSE).
