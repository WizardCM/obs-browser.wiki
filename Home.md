This contains documentation of all functions and events provided to webpages via OBS Browser.

## Events

```js
// Setting up an event listener
window.addEventListener('obsEventName', (event) => {
    console.log(event.detail);
});

// Removing a listener
window.removeEventListener('obsEventName');
```

| Event Name | Notes |
| ------------- | ------------- |
| `obsStreamingStarting` | Immediately after 'start' has been triggered, but before an encoder is launched  |
| `obsStreamingStarted` | Immediately after an encoder is launched |
| `obsRecordingStarting` | Immediately after 'start' has been triggered, but before an encoder is launched  |
| `obsRecordingStarted` | Immediately after an encoder is launched |
| `obsReplaybufferStarting` | Immediately after 'start' has been triggered, but before an encoder is launched  |
| `obsReplaybufferStarted` | Immediately after an encoder is launched |

## Functions

Functions can be called via the global `obsstudio` object or (if needed) via `window.obsstudio`. Most getters require a callback function, and most setters will not return anything (neither will starting/stopping outputs).

```js
// Callbacks
obsstudio.getStatus((data) => {
    console.log(data.status);
});

// Performing actions
obsstudio.setCurrentScene('SceneName');
```

| Function Name | Parameters | Response format | Example |
| ------------- | ------------- | ------------- | ------------- |
| `getOBSVersion(f)` | (callback) | Object | Major, minor, patch and string |
| `getStatus(f)` | (callback) | Object | Streaming, Recording, Replaybuffer |