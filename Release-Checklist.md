# Release Checklist

## Creating the Release

* Cut a release branch.

  * Branch off of `develop` (example: `release/1.2.3`).

    ```bash
    git checkout -b release/1.2.3 develop
    ```

  * Update the package version and tag it. `npm version` will do this for you

    ```bash
    npm version 1.2.3 -s
    ```

  * Push to origin

    ```bash
    git push origin release/1.2.3 --follow-tags
    ```

* Create a pull request from your release branch against `master`.

* Create a pull request from `master` against `develop`.

## Managing the Release

* Update the [[Changelog]].

* Verify the release was successful.

    * [Npm](https://npmjs.org/package/hellosign-embedded)
    * CDN
      * http://s3.amazonaws.com/cdn.hellosign.com/public/js/hellosign-embedded/1.2.3/embedded.development.js
      * http://s3.amazonaws.com/cdn.hellosign.com/public/js/hellosign-embedded/1.2.3/embedded.production.min.js

* Update the [[CDN Links]] Wiki page with the new their respective updated [Subresource integrity (SRI)](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) hashes.

  The code below will generate an SRI hash for both files.

  ```bash
  shasum -b -a 384 umd/embedded.development.js | xxd -r -p | base64
  shasum -b -a 384 umd/embedded.production.min.js | xxd -r -p | base64
  ```

  An SRI hash should look something like this:
  
  ```
  Q/ibbr95rt5D6uucyeZ6LDxS530o36rQvhLbfy3046PKgC3ynx1CIfZ/dV/XscCM
  ```