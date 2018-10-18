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

  <!--
  ```html
  <script
    src="https://cdn.hellosign.com/public/js/embedded/v2.0.0/embedded.development.js" 
    integrity="sha384-dJdZFy3i2/RDtBS/Iz0BP5nPfelK3AabRkjHVYrznDo82KOjYjHWmFEaGY/CSuBxvt3t3g=="
    crossorigin="anonymous">
  </script>
  ```
  -->

  The version above is only meant for development, and is not suitable for production. A minified and optimized production version of HelloSign Embedded is available at:

* ###### Production (Minified)

  ```html
  <script src="https://cdn.hellosign.com/public/js/embedded/v2.0.1/embedded.production.min.js"></script>
  ```

  <!--
  ```html
  <script
    src="https://cdn.hellosign.com/public/js/embedded/v2.0.0/embedded.production.min.js"
    integrity="sha384-BDcBi2YGUPvyji0/8MtabAqE6g9acHoz8xrojfGM1dJI3UWZN2LNwXIuoveo5Ocfvt3t"
    crossorigin="anonymous">
  </script>
  ```
  -->

<!--
The `integrity` and `crossorigin` attributes are used for [Subresource Integrity (SRI) checking](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity). This allows browsers to ensure that resources hosted on third-party servers have not been tampered with. Use of SRI is recommended as a best-practice, whenever libraries are loaded from a third-party source. Read more at [srihash.org](https://srihash.org).
-->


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