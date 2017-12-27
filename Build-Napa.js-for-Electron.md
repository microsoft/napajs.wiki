In order to use Napa.js under [Electron](https://github.com/electron/electron), we need to follow some extra steps to build Napa.js from source. This is because Electron is using its own Node.js runtime, which is not compatible with Napa.js pre-built binaries.

1. Prepare [Build prerequisites](https://github.com/Microsoft/napajs/wiki/build-napa.js#1-install-prerequisites)
2. In `<your-electron-module-folder>` use `npm install napajs --save` to install Napa.js
3. Open `<your-electron-module-folder>\node_modules\napajs\package.json` and add the following lines:
    ```js
    "cmake-js": {
      "runtime": "electron",
      "runtimeVersion": "<your-electron-runtime-version>",
      "arch": "x64"
    },
    ```
    See https://github.com/cmake-js/cmake-js#electron for more information.
4. In `<your-electron-module-folder>\node_modules\napajs` run `cmake-js rebuild`
5. Now you are ready to use Napa.js in your Electron module.