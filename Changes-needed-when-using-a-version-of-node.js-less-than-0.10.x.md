If you are running this on a system that uses a version of node that is less than 0.10.x (so basically 0.8.x and down) you will need to make a small change because a feature used isn't available in earlier versions.

**Changes (line 192)**
```js
// BEFORE
setTimeout(function () {
    delete memo[key];
}, timeout).unref();

// AFTER
setTimeout(function () {
    delete memo[key];
}, timeout);
```