- Download the SDK edition of the exact same NW.js version that OMORI is using (for OMORI v1.0.8, that's `nwjs-sdk-v0.29.0-win-x64.zip`).
- Replace all files in the OMORI folder (you should know where the files need to go, otherwise don't do this lmao)
- Add this code to `js/main.js` to disable SDK mode protection or whatever that is:
```js
window.navigator.plugins.namedItem = function() {
    return null;
}
```