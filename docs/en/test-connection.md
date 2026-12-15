# Test connection

The **Test connection** button on the settings screen checks the token and the device against the Whats360 API before the merchant relies on alerts.

## What it sends

```
GET {api base URL}/instances/status?token={token}&instance_id={instance_id}
```

Connect timeout 10 seconds, total timeout 20 seconds, TLS verification on.

## What it reports

| Result | Message |
| --- | --- |
| HTTP 200 and the API did not answer `success: false` | Connection OK: the token and device answered. The raw API answer is shown under the message. |
| HTTP 401 | The API token was rejected (401). Check it in the Whats360 dashboard. |
| Any other HTTP 4xx/5xx | `Whats360 answered HTTP <code>: <error>` |
| `success: false` in a 200 answer | The API error text |
| Network failure | `Could not reach Whats360: <curl error>` |
| Token or device ID empty | Fill the API token and the device ID first. |

A passing test means the credentials answer; it does not prove that WhatsApp delivery works. Send a real order to confirm end to end.
