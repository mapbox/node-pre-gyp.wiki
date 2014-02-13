The versioning template accepts these variables, which will get evaluated by `node-pre-gyp` depending on your system and any custom build flags you passed.

 - configuration folder - 'Release' or 'Debug'
 - `module_name` - the `name` attribute from `package.json`
 - `version` - the semver `version` value for your module
 - `major`, `minor`, `patch`, and `prelease` match the semver values for these properties
 - `node_abi`: The node versioning uses the C++ `ABI` number rather node's semver string. This value is available in javascript `process.versions.modules` as of [`>= v0.10.4 >= v0.11.7`](https://github.com/joyent/node/commit/ccabd4a6fa8a6eb79d29bc3bbe9fe2b6531c2d8e) and in C++ as the `NODE_MODULE_VERSION` define much earlier. Currently the `node-sqlite3` build scripts access this value only via `process.versions.modules` so for versions before `v0.10.4` the `v8` `MAJOR.MINOR` is used as a proxy.
 - `platform` matches node's `process.platform` like `linux`, `darwin`, and `win32`
 - `arch` matches node's `process.arch` like `x64` or `ia32` unless the user passes the `--target_arch` option to override.

Here is an example of usage (this goes in package.json):

```js
"template": "{configuration}/{module_name}-v{version}-{node_abi}-{platform}-{arch}.tar.gz"
```

The options are visible in the code here: https://github.com/springmeyer/node-pre-gyp/blob/master/lib/util/versioning.js#L62-L73