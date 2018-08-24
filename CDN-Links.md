<br/>
<br/>

⚠️ **NOTE: This article is for an unreleased version of HelloSign Embedded. Please do not use it for reference** ⚠️ 

<br/>
<br/>

HelloSign Embedded is also available over a CDN.

```html
<script crossorigin src="https://unpkg.com/hellosign-embedded@2/umd/embedded.development.js"></script>
```

The version above is only meant for development, and is not suitable for production. A minified and optimized production version of HelloSign Embedded is available at:

```html
<script crossorigin src="https://unpkg.com/hellosign-embedded@2/umd/embedded.production.min.js"></script>
```

To load a specific version of `hellosign-embedded`, replace `2` with the version number, tag, or semver range. Please be aware that older versions may not be supported by unpkg or may have a file structure different than described above. More information about how to use unpkg can be found [here](https://unpkg.com/).

The CDN version of HelloSign Embedded is wrapped in a [UMD (Universal Module Definition)](https://github.com/umdjs/umd). It is compatible with all major module loaders, and as a fallback attaches itself to the Window:

```js
const client = new window.HelloSign({
  clientId: 'Your client ID'
});

client.open(signUrl);
```

**Note:** By using a 3rd-party CDN, there is no guarantee of uptime, support, or that the HelloSign Embedded library will be available at all times. Instead, we suggest you install our [npm package](https://npmjs.com/package/hellosign-embedded) or download and compile HelloSign Embedded from source on your own.