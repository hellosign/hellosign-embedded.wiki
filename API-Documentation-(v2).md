> ⚠️ **Note:** This article is intended for HelloSign Embedded **v2**. If you are using an older version of HelloSign Embedded, please refer to [the documentation on our website](https://hellosign.com/api/documentation).

<br/>

###### Table of Contents
* [Class: HelloSign](#class-hellosign)
  * [Methods](#methods)
    * [`open()`](#open)
    * [`close()`](#close)
    * [`on()`](#on)
    * [`once()`](#once)
    * [`off()`](#off)
  * [Events](#events)
* [Type: Signature](#type-signature)
* [Type: SignerRole](#type-signerrole)
* [Type: Options](#type-options)

---

# Class: HelloSign

**`new HelloSign([options])`**

Create a new HelloSign Embedded client instance in order to embed a signature request into your webapp. In most cases, only one instance of HelloSign should exist per application. Any options specified when instantiating a new HelloSign Embedded client instance will be used as the config base when calling [`client.open()`](#open).

**Note:** It should not be necessary to create a new client instance every time you want to call `client.open()`. 

###### Static Properties

* `classNames` *Object*

  > An enum of class names used by HelloSign Embedded. 

* `events` *Object*

  > An enum of events emitted by a HelloSign Embedded client instance.

* `locales` *Object*

  > An enum of locale codes supported by HelloSign.

* `messages` *Object*

  > An enum of window event message types sent by the HelloSign app.

* `version` *string*

  > The current version of HelloSign Embedded.


###### Instance Properties

* `element` *HTMLElement*

  > The base element for HelloSign Embedded (if it is in the DOM).

* `isOpen` *boolean*

  > Whether or not HelloSign Embedded is open.

* `isReady` *boolean*

  > Whether or not the HelloSign app has initialized and is ready for signing.


###### Parameters

* `options` *Object* (optional)

  > See [Type: Options](#type-options).


###### Examples

* Instantiate a new HelloSign Embedded client.

  ```js
  const client = new HelloSign();
  ```

* Instantiate a new HelloSign Embedded client with options.

  ```js
  const client = new HelloSign({
    clientId: 'Your client ID',
    debug: true,
    locale: HelloSign.locales.ZH_CN
  });
  ```

[Back to top]

<br/>

## Methods

A HelloSign Embedded `client` instance has the following public methods:

<br/>

### open()

**`client.open(url[, options])`**

Opens the HelloSign Embedded signature request window with the given URL. The provided URL can either be a signature `sign_url`, a signature request template `edit_url`, or a `claim_url`. See the [HelloSign API documentation](https://app.hellosign.com/api/documentation) for more information. Options specified here will be merged with options specified when the client was instantiated (if any). 

Emits [`open`](#event-open).

###### Parameters

* `url` *string*

  > The url to open with HelloSign Embedded.

* `options` *Object* (optional)

  > See [Type: Options](#type-options).


###### Examples

* Open the `signUrl` in the HelloSign Embedded client.

  ```js
  client.open(signUrl);
  ```

* Open the `signUrl` in the HelloSign Embedded client with options.

  ```js
  client.open(signUrl, {
    allowCancel: false,
    debug: true,
    locale: HelloSign.locales.ZH_CN
  });
  ```

[Back to top]

<br/>

### close()

**`client.close()`**

Closes the HelloSign Embedded signature request window if it is open.

Emits [`close`](#event-close).

###### Example

```js
client.close();
```

[Back to top]

<br/>

### on()

Inherited from [`tiny-emitter`](https://www.npmjs.com/package/tiny-emitter). Documentation can be found [here](https://www.npmjs.com/package/tiny-emitter#onevent-callback-context).

###### Examples

* Log when the signature request has been signed.

  ```js
  client.on('sign', (data) => {
    console.log('The signature request was signed!');
  });
  ```

* Log when the signature request has been reassigned.

  ```js
  client.on('reassign', (data) => {
    console.log(`The signature request was reassigned to ${data.email}`);
  });
  ```

[Back to top]

<br/>

### once()

Inherited from [`tiny-emitter`](https://www.npmjs.com/package/tiny-emitter). Documentation can be found [here](https://www.npmjs.com/package/tiny-emitter#onceevent-callback-context).

###### Examples

* Only once log when the signature request has been signed.

  ```js
  client.once('sign', (data) => {
    console.log('The signature request was signed!');
  });
  ```

* Only once log when the signature request has been reassigned.

  ```js
  client.once('reassign', (data) => {
    console.log(`The signature request was reassigned to ${data.email}`);
  });
  ```

[Back to top]

<br/>

### off()

Inherited from [`tiny-emitter`](https://www.npmjs.com/package/tiny-emitter). Documentation can be found [here](https://www.npmjs.com/package/tiny-emitter#offevent-callback).

###### Examples

* Unsubscribe a single `sign` event listener.

  ```js
  const handleSign = (data) => {
    console.log('The signature request was signed!');
  };

  client.off('sign', handleSign);
  ```

* Unsubscribe **all** `sign` event listeners.

  ```js
  client.off('sign');
  ```

[Back to top]

<br/>
<br/>

## Events

A HelloSign Embedded `client` instance emits the following events:

* [`cancel`](#event-cancel)
* [`close`](#event-close)
* [`createTemplate`](#event-createtemplate)
* [`decline`](#event-decline)
* [`error`](#event-error)
* [`finish`](#event-finish)
* [`message`](#event-message)
* [`open`](#event-open)
* [`ready`](#event-ready)
* [`reassign`](#event-reassign)
* [`send`](#event-send)
* [`sign`](#event-sign)

<br/>

### Event: 'cancel'

Emitted when the signature request or template was canceled by the user by either pressing the close button or selecting "close" from the "⋮" dropdown list.

###### Example

```js
client.on('cancel', () => {
  console.log('The signature request was canceled');
});
```

[Back to top]

<br/>

### Event: 'close'

Emitted when the HelloSign Embedded window has closed.

###### Example

```js
client.on('close', () => {
  console.log('The signature request window was closed');
});
```

[Back to top]

<br/>

### Event: 'createTemplate'

Emitted when the user has finished the template creation flow and it has been sent to HelloSign for processing. **Note:** the template might not be ready to use immediately. Before using a newly-created template, it is recommended that you first use the HelloSign SDK to determine the status of the template.

###### Data

* `templateId` *string*

  > The template ID.

* `templateInfo` *Object*
  * `title` *string*

    > The signature request template title.

  * `message` *string*

    > The signature request template message.

  * `signerRoles` *SignerRole[]*

    > The signature request template signer roles. See [Type: SignerRole](#type-signerrole).

  * `ccRoles` *string[]*

    > The signature request template CC roles.


###### Example

```js
client.on('createTemplate', (data) => {
  console.log(`The signature request template "${data.templateInfo.title}" was created!`);
});
```

[Back to top]

<br/>

### Event: 'decline'

Emitted when the user declines the signature request by selecting "decline" from the "⋮" dropdown list (if `allow_decline=1`).

###### Data

* `signatureId` *string*

  > The signature ID.

* `reason` *string*

  > The reason given by the user why the signature request was declined.


###### Example

```js
client.on('decline', (data) => {
  console.log(`The signature request was declined because "${data.reason}"`);
});
```

[Back to top]

<br/>

### Event: 'error'

Emitted when the HelloSign app encounters an error.

###### Data

* `signatureId` *string*

  > The signature ID.

* `code` *string*

  > One of the following error codes:
  > 
  > - `network_error` - Lost connectivity
  > - `credentials_required` - Login required
  > - `verify_email` - Verify email step for template links
  > - `not_found` - Resource not found
  > - `signer_choice` - Must specify which signer they are
  > - `no_valid_signature_types` - No signature type allowed due to settings
  > - `server_error` - Generic server error
  > - `access_code_required` - Must enter access code
  > - `access_code_invalid` - Access code entered is invalid
  > - `access_code_blocked` - Invalid access code entered too many times
  > - `nothing_to_sign` - Nothing to signer or already signer
  > - `bad_request` - Invalid request parameter(s)
  > - `bad_method` - Unexpected HTTP method
  > - `unknown` - Unknown exception


###### Example

```js
client.on('error', (data) => {
  console.log(`Something went wrong! Please try again. Error code: ${data.code}`);

  client.close();
});
```

[Back to top]

<br/>

### Event: 'finish'

Emitted when the user has finished the embedded template or signature request flow without cancelling. However, the user may have declined or reassigned the signature request.

###### Example

```js
client.on('finish', () => {
  console.log('The signature request was finished');
});
```

[Back to top]

<br/>


### Event: 'message'

Emitted when HelloSign Embedded has received a [cross-origin window message](https://developer.mozilla.org/en-US/docs/Web/API/MessageEvent) from the HelloSign app.

###### Data

* `type` *string*

  > The window event message type. See [`HelloSign.messages`](#static-properties).

* `payload` *?Object*

  > Data relevant to the window message event, if applicable. Not all window message events will contain a payload.


###### Example

```js
client.on('message', (data) => {
  if (data.type === HelloSign.messages.USER_SIGN_REQUEST) {
    console.log('The signature request was signed');
  }
});
```

[Back to top]

<br/>

### Event: 'open'

Emitted when the HelloSign Embedded window has opened.

###### Data

* `url` *string*

  > The original URL.

* `iFrameUrl` *string*

  > The final URL that will be embedded into the iFrame.


###### Example

```js
client.on('open', (data) => {
  console.log(`The signature request was opened with ${data.iFrameUrl}`);
});
```

[Back to top]

<br/>

### Event: 'ready'

Emitted when the HelloSign app embedded in the iFrame has initialized and the signature request is ready.

**Note:** Embedded signing only.

###### Data

* `signatureId` *string*

  > The signature ID.


###### Example

```js
client.on('ready', (data) => {
  console.log(`The app has initialized the signature request (id: ${data.signatureId})');
});
```

[Back to top]

<br/>

### Event: 'reassign'

Emitted when the user reassigns the signature request by selecting "reassign" from the "⋮" dropdown list (if `allow_reassign=1`).

###### Data

* `signatureId` *string*

  > The signature ID.

* `name` *string*

  > The name of the reassignee.

* `email` *string*

  > The email of the reassignee.

* `reason` *string*

  > The reason given by the user why the signature request was reassigned.


###### Example

```js
client.on('reassign', (data) => {
  console.log(`The signature request was reassigned to ${data.email} because "${data.reason}"`);
});
```

[Back to top]

<br/>

### Event: 'send'

Emitted when the user sends the signature request.

###### Data

* `signatureRequestId` *string*

  > The signature request ID.

* `signatureRequestInfo` *Object*
  * `title` *string*

    > The signature request title.

  * `message` *string*

    > The signature request message.

  * `signatures` *Signature[]*

    > The signature request signatures. See [Type: Signature](#type-signature).

  * `ccEmailAddresses` *string[]*

    > The signature request CC emails.


###### Example

```js
client.on('send', (data) => {
  console.log(`The signature request was sent! (request id: ${data.signatureRequestId}`);
});
```

[Back to top]

<br/>

### Event: 'sign'

Emitted when the user signs the signature request.

###### Data

* `signatureId` *string*

  > The signature ID.


###### Example

```js
client.on('sign', (data) => {
  console.log(`The signature request was signed! (id: ${data.signatureId})`);
});
```

[Back to top]

<br/>


# Type: Signature

###### Properties

* `signer_name` *string*

  > The signer's name.
  
* `signer_email_address` *string*

  > The signer's email address. This is the email where the signature request will be sent to.

* `order` *?number*

  > The signer's position within a signature request. If there are multiple signers assigned to a signature request and order is enforced, all signers will be given a place in line. May be `null`.

[Back to top]

<br/>


# Type: SignerRole

###### Properties

* `name` *string*

  > The role name.
  
* `order` *number*

  > The role order.

[Back to top]

<br/>


# Type: Options

###### Properties

* `allowCancel` *boolean*

  <details>
    <summary>History</summary>
    <table>
      <tr>
        <th>Version</th>
        <th>Changes</th>
      </tr>
      <tr>
        <td>v2.0.1</td>
        <td>Honored in embedded signing.</td>
      </tr>
    </table>
  </details>

  > Whether or not to allow the user to cancel the signature request by showing a close button.
  >
  > Default: `true`

* `clientId` *string*

  > The client ID for your API app.
  >
  > **Note:** This must be specified in at least one place: either when instantiating a new [HelloSign Embedded](#class-hellosign) client, or in the `options` of [`client.open()`](#open).

* `container` *HTMLElement*

  > An HTML element in the DOM which the embedded signature request iFrame will be appended to. By default, HelloSign Embedded will open in a modal.

* `debug` *boolean*

  > Whether or not to display debug information in the console from the HelloSign app.
  >
  > Default: `false`

* `hideHeader` *boolean*

  > Whether or not to hide the signature request header. Only honored for customers with embedded branding.
  >
  > Default: `false`

* `locale` *string*

  <details>
    <summary>History</summary>
    <table>
      <tr>
        <th>Version</th>
        <th>Changes</th>
      </tr>
      <tr>
        <td>v2.9.0</td>
        <td>The default value was removed. In older versions of HelloSign Embedded, if no <code>locale</code> was specified, then HelloSign Embedded would default to <code>en-US</code>. This was removed so that that web app can be used to determine an appropriate locale based on the user's default browser settings.</td>
      </tr>
    </table>
  </details>

  > The code for the language to use in the embedded request. Use `HelloSign.locales` to view an enumerable of supported locale codes. If this option is omitted, then the HelloSign web app will attempt to use the language defined by the user's default browser settings. If the language is not supported, then the web app will fall back to English.
  >
  > **Note:** Czech (`cs-CZ`) is only supported in Embedded Signing.

* `redirectTo` *string*

  > A URL pointing to where to redirect to after the embedded signature request has been completed by the user.

* `requestingEmail` *string*

  > The email of the account issuing the signature request.
  >
  > **Note:** This option is only necessary for *Me and Others* type signature requests. If it is required, either specify when instantiating a new [HelloSign Embedded](#class-hellosign) client, or in the `options` of [`client.open()`](#open).

* `skipDomainVerification` *boolean*

  > Whether or not to skip domain verification. Useful for testing signature requests on developer domains that don't match the API app's domain (like `localhost`).
  >
  > **Note:** Only honored if the signature request was created via the API with `test_mode=1`.
  >
  > Default: `false`

* `testMode` *boolean*

  <details>
    <summary>History</summary>
    <table>
      <tr>
        <th>Version</th>
        <th>Changes</th>
      </tr>
      <tr>
        <td>v2.2.0</td>
        <td>Added.</td>
      </tr>
    </table>
  </details>

  > Alias of `skipDomainVerification`.

* `timeout` *number*

  > How long (in milliseconds) to wait for the HelloSign app to initialize before aborting.
  >
  > Default: `30000` (30 seconds)

* `whiteLabeling` *Object*

  > An object used to customize the signer experience for premium users with white-labeling capabilities. White labeling options can be found [here](https://app.hellosign.com/api/reference#WhiteLabeling).

* `allowViewportOverride` *boolean*

  <details>
    <summary>History</summary>
    <table>
      <tr>
        <th>Version</th>
        <th>Changes</th>
      </tr>
      <tr>
        <td>v2.11.0</td>
        <td>Added.</td>
      </tr>
    </table>
  </details>

  > Allows HelloSign Embedded to override the viewport meta tag, if there is one, to improve behavior on small screens.
  >
  > Default: `false`

[Back to top]



[Back to top]: #table-of-contents