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
    git push --follow-tags origin
    ```


### Stable Releases

When your changes are thoroughly code reviewed and tested, it's time to create a new stable release of HelloSign Embedded. For more information on cutting releases using Standard Version, click [here](https://github.com/conventional-changelog/standard-version#cut-a-release).

1. Update master.

    * [Create a pull request against master from develop](https://github.com/hellosign/hellosign-embedded/compare/master...develop?expand=1&title=Develop%20-%3E%20Master).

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

      This script generates the release by aliasing [Standard Version](https://github.com/conventional-changelog/standard-version) which utilizes [Conventional Changelog](https://github.com/conventional-changelog/conventional-changelog) to automatically update the Changelog by compiling [properly-formatted](https://conventionalcommits.org/) git metadata.

      To release with a specific version, use the `--release-as` flag.

      ```bash
      npm run release -- --release-as 2.3.4
      ```

    * Push the release and tag to origin.

      ```bash
      git push --follow-tags origin master
      ```

3. Your release should now automatically deploy.

    When a new tag is pushed, Travis will automatically build, test, and then deploy the release to npm and S3. After deployment, Travis will then automatically upload the dist files to a new [HelloSign Embedded Release](../releases) on GitHub.

4. Update the `develop` branch in one of two ways:

    1. Via git:
      
        ```bash
        git checkout develop
        git merge master
        git push origin develop
        ```

    2. Or, [create a pull request from `master` against `develop` called "Update develop"](https://github.com/hellosign/hellosign-embedded/compare/develop...master?expand=1&title=Update%20develop).

## Managing Releases

After releasing a new stable version of HelloSign Embedded, it is necessary to verify that the release was successful by checking the various release channels, then update the CDN links and other release-dependent documentation.

1. Verify the release was successful.

    * [Npm](https://npmjs.org/package/hellosign-embedded)
    * [GitHub Releases](../releases)
    * CDN
      * https://cdn.hellosign.com/public/js/embedded/v?.?.?/embedded.development.js
      * https://cdn.hellosign.com/public/js/embedded/v?.?.?/embedded.production.min.js

2. Update the [CDN Links](https://github.com/hellosign/hellosign-embedded/wiki/CDN-Links/_edit).

3. Update the [API Documentation](https://github.com/hellosign/hellosign-embedded/wiki/API-Documentation-%28v2%29/_edit), if applicable.

4. Update the [Release Schedule](https://github.com/hellosign/hellosign-embedded/wiki/Release-Schedule/_edit), if applicable.