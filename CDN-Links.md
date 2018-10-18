> ⚠️ **Note:** This article is intended for HelloSign Embedded **v2**. If you are using HelloSign Embedded v1, please refer to [the documentation on our website](https://hellosign.com/api/documentation).

<br/>

###### Table of Contents

* [Disclaimer](#disclaimer)
* [CDN Links](#cdn-links)
* [Usage](#usage)

---

## Disclaimer

By using a remote CDN, it cannot always be guaranteed that the HelloSign Embedded library will be available. To mitigate risk, we strongly suggest you install our [npm package](https://npmjs.com/package/hellosign-embedded), [download HelloSign Embedded](../releases) manually, or [[compile from source]] on your own.


## CDN Links

HelloSign Embedded is also available over HelloSign's global CDN (powered by CloudFront).

* ###### Development (Unminified)

  ```html
  <script src="https://cdn.hellosign.com/public/js/embedded/v2.0.1/embedded.development.js"></script>
  ```

  The version above is only meant for development, and is not suitable for production. A minified and optimized production version of HelloSign Embedded is available at:

* ###### Production (Minified)

  ```html
  <script src="https://cdn.hellosign.com/public/js/embedded/v2.0.1/embedded.production.min.js"></script>
  ```


## Usage

The CDN version of HelloSign Embedded is wrapped in a [UMD (Universal Module Definition)](https://github.com/umdjs/umd). It is compatible with all major module loaders (e.g., [RequireJS](https://requirejs.org)), but as a fallback it will attach itself to the Window:

```js
const client = new window.HelloSign({
  clientId: 'Your client ID'
});

client.open(signUrl);
```

<br/>
<br/>
<hr/>

CDN links not up to date? Shoot, we dropped the ball. [Open an issue](https://github.com/hellofax/hellosign-embedded/issues/new?labels=wiki&title=CDN%20links%20out%20of%20date).