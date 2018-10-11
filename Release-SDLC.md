###### Table of Contents
* [Creating Releases](#creating-releases)
  * [Beta Releases](#beta-releases)
  * [Stable Releases](#stable-releases)
* [Managing Releases](#managing-releases)

---

## Creating Releases

Before learning how to create releases, it's important to understand that HelloSign Embedded uses [Standard Version](https://github.com/conventional-changelog/standard-version) to manage releases.

### Beta Releases

Before creating a new release, you may first want to publish a number of betas to help test new code.  For more information on creating pre-releases using Standard Version, click [here](https://github.com/conventional-changelog/standard-version#release-as-a-pre-release).

1. In your feature branch, create a new beta release.

    ```bash
    npm run release:beta
    ```

    This will create a new release tagged as `1.0.0-beta.0`.

2. (Optional) Publish to npm using [Dist Tags](https://docs.npmjs.com/getting-started/using-tags).

    * As version:

      ```bash
      npm publish --tag 1.0.0-beta.0
      ```

    * As ticket:

      ```bash
      npm publish --tag DEV-4321
      ```

    **Note:** You must specify a dist tag (`--tag`), otherwise by default the beta version will be published to `@latest`. This would be very bad.

3. Push to GitHub.

    ```bash
    git push origin --follow-tags
    ```


### Stable Releases

When your changes are thoroughly code reviewed and tested, it's time to create a new stable release of HelloSign Embedded. For more information on cutting releases using Standard Version, click [here](https://github.com/conventional-changelog/standard-version#cut-a-release).

1. Cut the release branch.

    * Branch off of `develop` (example: `release/v1.2.3`).

      ```bash
      git checkout -b release/v1.2.3 develop
      ```

    * Create the new release.

      ```bash
      npm run release -- --release-as 1.2.3
      ```

      This script uses [Conventional Changelog](https://github.com/conventional-changelog/conventional-changelog) to automatically compiles [properly-formatted](https://conventionalcommits.org/) git metadata and update the Changelog.

    * Push to origin

      ```bash
      git push origin release/v1.2.3 --follow-tags
      ```

2. Merge your release into `master`.

    * Create a pull request with the title **v1.2.3** from your release branch against `master`.

      When the pull request has been merged, Travis will automatically build, test, and then deploy the release to npm and S3. After deployment, Travis will then automatically upload the dist files to new [HelloSign Embedded Release](https://github.com/HelloFax/hellosign-embedded/releases) on GitHub.

3. Update the `develop` branch.

    * Create a pull request with the title **Update develop** from your updated `master` branch against `develop`.


## Managing Releases

After releasing a new stable version of HelloSign Embedded, it is necessary to update the CDN links and other documentation as well as verify the release was successful by checking the release channels.

1. Verify the release was successful.

    * [Npm](https://npmjs.org/package/hellosign-embedded)
    * [GitHub Releases](../releases)
    * CDN
      * https://cdn.hellosign.com/public/js/embedded/v1.2.3/embedded.development.js
      * https://cdn.hellosign.com/public/js/embedded/v1.2.3/embedded.production.min.js

2. Update the [[CDN Links]] Wiki page with updated [Subresource integrity (SRI)](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) hashes.

    * Checkout develop and pull the latest changes.

      ```bash
      git checkout master && git pull origin master
      ```

    * Make sure you have the latest files.

      ```bash
      npm run build
      ```

    * Generate the SRI hash for both files.

      The code below will generate an SRI hash for both files. They will be different.
  
      ```bash
      shasum -b -a 384 umd/embedded.development.js | xxd -r -p | base64
      shasum -b -a 384 umd/embedded.production.min.js | xxd -r -p | base64
      ```

      An SRI hash should look something like this:
  
      ```
      Q/ibbr95rt5D6uucyeZ6LDxS530o36rQvhLbfy3046PKgC3ynx1CIfZ/dV/XscCM
      ```

      These hashes alone aren't enough, it is necessary to prefix the hashes with the function we used to derive them (`SHA-384`) so that they can be interpreted by the browser. Example:

      ```
      sha384-Q/ibbr95rt5D6uucyeZ6LDxS530o36rQvhLbfy3046PKgC3ynx1CIfZ/dV/XscCM
      ```

3. Update the [[API Documentation|API Documentation (v2)]], if applicable.

4. Update the [[Release Schedule]], if applicable.