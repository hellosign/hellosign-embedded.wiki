> ⚠️ **Note:** This article is intended for HelloSign Embedded **v2**. If you are using an older version of HelloSign Embedded, please refer to [the documentation on our website](https://hellosign.com/api/documentation).

<br/>

---

## How to Compile From Source

There are a number of ways to install HelloSign Embedded: [via npm](//npmjs.org/package/hellosign-embedded), [downloading manually](../releases), or importing from the [[CDN|CDN Links]]. However, if you'd prefer to compile HelloSign Embedded from source instead, simply follow the instructions below.

1. Clone the GitHub repository.

    ```bash
    git clone git@github.com:hellosign/hellosign-embedded.git
    ```

2. `cd` into the project directory.

    ```bash
    cd hellosign
    ```

3. Install dependencies via npm.

    ```bash
    npm install
    ```

4. Build HelloSign Embedded.

    ```bash
    npm run build
    ```

5. Congratulations!

    Both the development and minified build files can now be found in the `umd` directory.




