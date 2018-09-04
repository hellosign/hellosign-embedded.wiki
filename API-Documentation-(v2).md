<br/>
<br/>

⚠️ **NOTE: This article is for an unreleased version of HelloSign Embedded. Please do not use it for reference** ⚠️ 

<br/>
<br/>

# HelloSign Embedded v2 API Documentation

###### Table of Contents
* [Class: HelloSign](#class-hellosign)
  * [Methods](#methods)
    * [`open()`](#open)
    * [`close()`](#close)
    * [`on()`](#on)
    * [`once()`](#once)
    * [`off()`](#off)
  * [Events](#events)
  
***

# Class: HelloSign

**`new HelloSign([options])`**

Create a new HelloSign Embedded client instance in order to embed a signature request into your webapp. In most cases, only one instance of HelloSign should exist per application. Any options specified when instantiating a new HelloSign Embedded client instance will be used as the config base when calling [`client.open()`](#open).

**Note:** It should not be necessary to create a new client instance every time you want to call `client.open()`. 

###### Static Properties

* `HelloSign.classNames` *Object* - An enum of class names used by HelloSign Embedded. 
* `HelloSign.events` *Object* - An enum of events emitted by a HelloSign Embedded client instance.
* `HelloSign.locales` *Object* - An enum of locale codes supported by HelloSign.

###### Instance Properties

* `element` *HTMLElement* - The base element for HelloSign Embedded (if it is in the DOM).
* `isOpen` *boolean* - Whether or not HelloSign Embedded is open.

###### Parameters

* `options` *Object* (optional)

  * `allowCancel` *boolean*

    Whether or not to allow the user to cancel the signature request by showing a close button.

    Default: `true`
 
  * `clientId` *string*

    The client ID for your API app.

    **Note:** This must be specified in at least one place: either here or in the `options` of [`client.open()`](#open).

  * `container` *HTMLElement*

    An HTML element in the DOM which the embedded signature request iFrame will be appended to. By default, HelloSign Embedded will open in a modal.

  * `debug` *boolean*

    Whether or not to display debug information in the console from the HelloSign app.

    Default: `false`

  * `hideHeader` *boolean*

    Whether or not to hide the signature request header. Only honored for customers with embedded branding.

    Default: `false`

  * `locale` *string*

    The code for the language to use in the embedded request. Use `HelloSign.locales` to view an enumerable of supported locale codes.

    Default: `"en_US"`

  * `redirectTo` *string*
 
    A URL pointing to where to redirect to after the embedded signature request has been completed by the user.

  * `requestingEmail` *string*
 
    The email of the account issuing the signature request.

    **Note:** This option is only necessary for *Me and Others* type signature requests. If it is required, either specify it here or in the `options` of [`client.open()`](#open).

  * `skipDomainVerification` *boolean*

    Whether or not to skip domain verification. Useful for testing signature requests on developer domains that don't match the API app's domain (like `localhost`).

    **Note:** Only honored if the signature request was created with `test_mode=1`.

    Default: `false`

  * `timeout` *number*

    How long (in milliseconds) to wait for the HelloSign app to initialize before aborting.

    Default: `30000` (30 seconds)

  * `whiteLabeling` *Object*

    An object used to customize the signer experience for premium users with white-labeling capabilities.

###### Example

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

* `url` *string* - The url to open with HelloSign Embedded.
* `options` *Object* (optional)

  * `clientId` *string*

    The client ID for your API app.

    **Note:** If `clientId` was not specified when the HelloSign Embedded client was instantiated, it **must** be defined here.

  * `requestingEmail` *string*
 
    The email of the account issuing the signature request.

    **Note:** This option is only necessary for *Me and Others* type signature requests. If `requestingEmail` is required and was not specified when the HelloSign Embedded client was instantiated, it **must** be defined here.

  For additional options, see [Class: HelloSign options](#parameters).

###### Example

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

**`client.on(event, callback[, context])`**

Subscribes to an event. A list of events can be found [here](#events). Inherited from [`tiny-emitter`](https://www.npmjs.com/package/tiny-emitter).

###### Parameters

* `event` *string* - The name of the event to subscribe to.
* `callback` *Function* - The function to call when event is emitted.
* `context` *Object* (optional) - The context to bind the event callback to.

###### Example

```js
client.on('sign', (data) => {
  console.log('The signature request was signed!');
});
```

[Back to top]

<br/>

### once()

**`client.once(event, callback[, context])`**

Subscribes to an event only once. A list of events can be found [here](#events). Inherited from [`tiny-emitter`](https://www.npmjs.com/package/tiny-emitter).

###### Parameters

* `event` *string* - The name of the event to subscribe to.
* `callback` *Function* - The function to call when event is emitted.
* `context` *Object* (optional) - The context to bind the event callback to.

###### Example

```js
client.once('sign', (data) => {
  console.log('The signature request was signed!');
});
```

[Back to top]

<br/>

### off()

**`client.off(event[, callback])`**

Unsubscribes from an event. If `callback` is not provided, it unsubscribes you from all events. A list of events can be found [here](#events). Inherited from [`tiny-emitter`](https://www.npmjs.com/package/tiny-emitter).

###### Parameters

* `event` *string* - The name of the event to unsubscribe from.
* `callback` *Function* - The function used when binding to the event.

###### Example

```js
const handleSign = (data) => {
  console.log('The signature request was signed!');
};

client.off('sign', handleSign);
```

[Back to top]

<br/>
<br/>

## Events

A HelloSign Embedded `client` instance emits the following events:

<br/>

### Event: 'close'

Emitted when the HelloSign Embedded window has closed. Usually this happens when the user presses the close button in the top right (if `allowCancel: true`), or if they press the **Close Window** button after sending, signing, declining, or reassigning the signature request. May also occur if the app fails to initialize within the given timeout (`timeout`) and is aborted. If the `close` event fires before `sign` (or `reassign` if applicable), then it can be gathered that the user canceled the signature request.

###### Example

```js
client.on('close', (evt) => {
  console.log('The signature request was closed');
});
```

[Back to top]

<br/>

### Event: 'createTemplate'

Emitted when the user creates the signature request template.

**Note:** Embedded templating only.

###### Data

* `title` *string* - The signature request template title.
* `message` *string* - The signature request template message.
* `signerRoles` *Array<string>* - The signature request template signer roles.
* `signatureRequestInfo` *Object* - The signature request template info.

###### Example

```js
client.on('createTemplate', (data) => {
  console.log(`The signature request template "${data.title}" was created!`);
});
```

[Back to top]

<br/>

### Event: 'decline'

Emitted when the user declines the signature request (if `allow_decline=1`).

**Note:** Embedded signing only.

###### Data

* `signatureId` *string* - The signature ID.
* `reason` *string* - The reason given by the user why the signature request was declined.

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

* `signatureId` *string* - The signature ID.
* `code` *number* - The error code.

###### Example

```js
client.on('error', (data) => {
  console.log('Something went wrong! Please try again.');

  client.close();
});
```

[Back to top]

<br/>

### Event: 'initialize'

Emitted when the HelloSign app embedded in the iFrame has initialized.

**Note:** Embedded signing only.

###### Data

* `signatureId` *string* - The signature ID.

###### Example

```js
client.on('initialize', (data) => {
  console.log('The app has initialized');
});
```

[Back to top]

<br/>

### Event: 'open'

Emitted when the HelloSign Embedded window has opened.

###### Data

* `url` *string* - The original URL.
* `iFrameUrl` *string* - The final URL that will be embedded into the iFrame.

###### Example

```js
client.on('open', (data) => {
  console.log('The signature request was opened');
});
```

[Back to top]

<br/>

### Event: 'reassign'

Emitted when the user reassigns the signature request (if `allow_reassign=1`).

**Note:** Embedded signing only.

###### Data

* `signatureId` *string* - The signature ID.
* `name` *string* - The name of the reasignee.
* `email` *string* - The email of the reasignee.
* `reason` *string* - The reason given by the user why the signature request was reassigned.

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

**Note:** Embedded requesting only.

###### Data

* `signatureId` *string* - The signature ID.
* `signatureRequestId` *string* - The signature request ID.

###### Example

```js
client.on('send', (data) => {
  console.log('The signature request was sent!');
});
```

[Back to top]

<br/>

### Event: 'sign'

Emitted when the user signs the signature request.

**Note:** Embedded signing only.

###### Data

* `signatureId` *string* - The signature ID.

###### Example

```js
client.on('sign', (data) => {
  console.log('The signature request was signed!');
});
```

[Back to top]




[Back to top]: #table-of-contents