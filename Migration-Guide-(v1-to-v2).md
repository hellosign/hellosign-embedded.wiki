# Migrating from v1 to v2

Initially released in early 2016, HelloSign Embedded is a major part of HelloSign's offering, with thousands of HelloSign customers relying on it every day. However, over the years, the code had become difficult to maintain, and adding new features often resulted in regression or new bugs. It was then decided that we would rebuild HelloSign Embedded from the ground up using modern web standards and syntax, improved testing, improved documentation, and improved capability.

From a high level, there are a few notable differences between v1 and v2:

* `HelloSign` is now a class, not a singleton.

    In v2, you must instantiate a new HelloSign Embedded client in order to call `open()`.

    ```diff
    - HelloSign.init('Your client id');

    + const client = new HelloSign({
    +   clientId: 'Your client id'
    + });
    ```

* The `messageListener` option has been removed, and instead the `client` instance emits a number of events. See [[API Documentation|API Documentation (v2)]] for more information.

    ```diff
    - HelloSign.open({
    -   // ...
    -   messageListener(evt) {
    -     if (evt.data === 'signed') {
    -       console.log('The signature request was signed!');
    -     }
    -   }
    - });

    + client.open(url);
    +
    + client.on('sign', (evt, data) => {
    +   console.log('The signature request was signed!');
    + });
    ```



Here is what you need to know when migrating from HelloSign Embedded v1 to v2:

1. Initialization

    **v1**
    ```js
    HelloSign.init('Your client id');
    ```

    **v2**
    ```js
    const client = new HelloSign({
      clientId: 'Your client id'
    });
    ```