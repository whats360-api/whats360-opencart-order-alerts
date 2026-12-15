# Link the WhatsApp device (QR)

The **Open QR to link device** button returns the interactive QR page for the configured device and opens it in a new tab:

```
GET {api base URL}/instances/qr-page?token={token}&instance_id={instance_id}
```

Scan the code from the phone that carries the WhatsApp number: **WhatsApp → Settings → Linked devices → Link a device**. Once the device is linked, order alerts are sent from that number.

The button needs the API token and the device ID on the screen first; otherwise it answers "Fill the API token and the device ID first."

This links a device to the merchant's own Whats360 account. It does not use the Meta Cloud API and there is no per-message fee from Whats360.
