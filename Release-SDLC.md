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

1. Create a new beta release.

    ```bash
    npm run release:beta
    ```

    This will create a new release tagged as `v2.0.0-beta.0`.

2. Push to GitHub.

    ```bash
    git push origin --follow-tags
    ```


### Stable Releases

When your changes are thoroughly code reviewed and tested, it's time to create a new stable release of HelloSign Embedded. For more information on cutting releases using Standard Version, click [here](https://github.com/conventional-changelog/standard-version#cut-a-release).

1. Update master.

    * Create a pull request against master from develop.

2. Create the release.

    * When the pull request has been merged, pull the latest changes.

      ```bash
      git checkout master
      git pull origin master
      ```

    * Create the new release.

      ```bash
      npm run release
      ```

      This script uses [Conventional Changelog](https://github.com/conventional-changelog/conventional-changelog) to automatically compiles [properly-formatted](https://conventionalcommits.org/) git metadata and update the Changelog.

    * Push the release and tag to origin.

      ```bash
      git push origin master --follow-tags
      ```

3. Your release should now automatically deploy.

    When a new tag is pushed, Travis will automatically build, test, and then deploy the release to npm and S3. After deployment, Travis will then automatically upload the dist files to new [HelloSign Embedded Release](../releases) on GitHub.

4. Update the `develop` branch.

    ```bash
    git checkout develop
    git merge master
    ```


## Managing Releases

After releasing a new stable version of HelloSign Embedded, it is necessary to update the CDN links and other documentation as well as verify the release was successful by checking the release channels.

1. Verify the release was successful.

    * [Npm](https://npmjs.org/package/hellosign-embedded)
    * [GitHub Releases](../releases)
    * CDN
      * https://cdn.hellosign.com/public/js/embedded/v1.2.3/embedded.development.js
      * https://cdn.hellosign.com/public/js/embedded/v1.2.3/embedded.production.min.js

2. Update the [[CDN Links]] Wiki page with updated [Subresource integrity (SRI)](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) hashes.

    * [Download the latest release files](../releases).

    * Generate the SRI hashes.

      The code below will generate an SRI hash for both files. They will be different.
  
      ```bash
      shasum -b -a 384 umd/embedded.development.js | xxd -r -p | base64
      shasum -b -a 384 umd/embedded.production.min.js | xxd -r -p | base64
      ```

      An SRI hash should look something like this:
  
      ```
      YMPRmjhRAF00agb2rA/V8Rz3uZCWJGXtZgf8t/EiEfi63bQItWVmZvHvBdDRCXDZ
      ```

      These hashes alone aren't enough, it is necessary to prefix the hashes with the function we used to derive them (`SHA-384`) so that they can be interpreted by the browser. Example:

      ```
      sha384-YMPRmjhRAF00agb2rA/V8Rz3uZCWJGXtZgf8t/EiEfi63bQItWVmZvHvBdDRCXDZ
      ```

3. Add the SHA-384 hashes to the release.

    ```
    ## SHA-384 Hashes

    - **embedded.development.js**

      `YMPRmjhRAF00agb2rA/V8Rz3uZCWJGXtZgf8t/EiEfi63bQItWVmZvHvBdDRCXDZ`

    - **embedded.production.min.js**

      `bC+leJo2K/GdEpwDixHO0XW/zLvlFhj//k7158IwbO59uZtmJRXZ5IpxlADC+cHh`
    ```

4. Update the [[API Documentation|API Documentation (v2)]], if applicable.

5. Update the [[Release Schedule]], if applicable.