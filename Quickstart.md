# Sending Your First Signature Request

## Prerequisites

* A [HelloSign.com](https://hellosign.com) account (they're free!).

* An API app. You can create one [here](https://app.hellosign.com/oauth/createAppForm).

* An API key. Visit the [API section](https://app.hellosign.com/home/myAccount#api) of your account settings and click **Reveal Key** to see yours.

* A file to sign (`.pdf`, `.doc`, `.word`, etc.).


## Creating the signature request

Before you can sign a document using HelloSign Embedded, you first need a document to sign. Let's create a new signature request with your API Client using the HelloSign API (v3).

1. With your **API Key** and your app's **Client ID** handy, let's make an API call to HelloSign's [`POST /signature_request/create_embedded`](https://app.hellosign.com/api/reference#send_embedded_signature_request) endpoint to create the embedded signature request. For this step we'll be using a simple cURL call through the command line, but you can also use the [HelloSign Node.js SDK](https://npmjs.com/package/hellosign-sdk) or any one of [HelloSign's other official SDKs](https://app.hellosign.com/api/libraries).

    Copy the code below and be sure to replace some fields with your own information.

    ```bash
    curl 'https://api.hellosign.com/v3/signature_request/create_embedded' \
      -u 'YOUR API KEY:' \
      -F 'client_id=YOUR CLIENT ID' \
      -F 'subject=My first signature request' \
      -F 'signers[0][email_address]=YOUR EMAIL' \
      -F 'signers[0][name]=YOUR NAME' \
      -F 'signers[0][order]=0' \
      -F 'file[0]=@YOUR FILE' \
      -F 'test_mode=1'
    ```

    When you're done, your API call should look something like this:

    ```bash
    curl 'https://api.hellosign.com/v3/signature_request/create_embedded' \
      -u 'abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789:' \
      -F 'client_id=abcdef0123456789abcdef0123456789' \
      -F 'subject=My first signature request' \
      -F 'signers[0][email_address]=alice@example.com' \
      -F 'signers[0][name]=Alice' \
      -F 'signers[0][order]=0' \
      -F 'file[0]=@document.pdf' \
      -F 'test_mode=1'
    ```

2. Send the API call. If all goes well, you should receive a response that looks something like this:

    ```
    {
      "signature_request": {
        "signature_request_id": "abcdef0123456789abcdef0123456789abcdef01",
        "test_mode": true,
        "title": "My first signature request",
        [...]
        "requester_email_address": "alice@example.com",
        "signatures": [
          {
            "signature_id": "abcdef0123456789abcdef0123456789",
            "has_pin": false,
            "signer_email_address": "alice@hellosign.com",
            "signer_name": "Alice",
            "order": null,
            "status_code": "awaiting_signature",
            "signed_at": null,
            "last_viewed_at": null,
            "last_reminded_at": null,
            "error": null
          }
        ]
      }
    }
    ```

1. Install the [HelloSign Embedded library](https://npmjs.com/package/hellosign-embedded) via [npm](https://npmjs.com/).

    ```
    npm install hellosign-embedded
    ```

2. Import the HelloSign Embedded library into your frontend app and instantiate a new client instance with your API client ID.
    
    ```js
    import HelloSign from 'hellosign-embedded';

    const client = new HelloSign({
      clientId: 'Your API client ID'
    });
    ```

3. Display the HelloSign Embedded iFrame to the user.


    ```js
    client.open(signUrl);
    ```