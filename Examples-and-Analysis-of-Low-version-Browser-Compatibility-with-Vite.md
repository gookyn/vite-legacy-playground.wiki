> Dependency versions:
>
> - vite: v2.9.4
> - @vitejs/plugin-legacy: v1.8.1

## Compatible with legacy browsers and modern browsers

### Target

#### Compatible browsers and versions

- IE11: legacy browser
- Chrome 64: The lowest version of the modern browser
- Chrome 106: The latest version of the modern browser

#### Test the JS API

[`globalThis`](https://caniuse.com/?search=globalThis)

![image](https://user-images.githubusercontent.com/22230850/199001481-cb8f02c1-8dc7-4e93-9853-c98e9a07d179.png)

[`Array.includes`](https://caniuse.com/?search=Array.includes)

![image](https://user-images.githubusercontent.com/22230850/199001524-6523a2f4-bc01-4aa6-ad0a-c4d8d1f2aac9.png)

### Test code example

```JavaScript
// main.ts
import './play-global-this';
import './play-array';
```

```JavaScript
// play-global-this.ts
export const playGlobalThis = () => {
  console.log('globalThis.Array ==> ', globalThis.Array === Array);
};

playGlobalThis();
```

```JavaScript
// play-array.ts
export function playArray() {
  console.log('array.includes ==> ', [1, 2, 3].includes(3));
}

playArray();
```

### Compatible with legacy browser configurations only

#### 1. Configuration options

```JavaScript
// vite.config.ts
import { defineConfig } from 'vite';
import legacy from '@vitejs/plugin-legacy';

export default defineConfig({
  base: './',
  build: {
    target: 'es2015',
  },
  plugins: [
    legacy({
      targets: ['ie >= 11'], // expected compatible browser target range
      renderLegacyChunks: true, // need to generate legacy browser compatible chunks (default true)
      modernPolyfills: false, // no need to generate polyfills block for modern browsers (default false)
    }),
  ],
});
```

#### 2. Build log

> Note: If you want to display the following results, you need to set the process.env.DEBUG environment variable.

![image](https://user-images.githubusercontent.com/22230850/199001744-0579f1f8-8f3d-42bf-ad2b-aa7599dafa40.png)

Due to the `renderLegacyChunks: true` and `modernPolyfills: false` settings, only the polyfills required by legacy browsers are loaded when building; and the polyfills that are actually used (global-this, array.includes) will be loaded.

> Note: Other polyfills, some are the default values set by @vitejs/plugin-legacy, such as the source code:
> ![image](https://user-images.githubusercontent.com/22230850/199001776-39bddf0f-a8c7-4423-8e8c-6279300833b9.png)

#### 3. Build output file

![image](https://user-images.githubusercontent.com/22230850/199001806-7dde74f6-b4a1-4215-90fd-de13fd440f31.png)

- The file with the name `-legacy` is the file that the legacy browser needs to load
- `polyfills-legacy` is the polyfills file that legacy browsers need to load

#### 4. index.html

![image](https://user-images.githubusercontent.com/22230850/199001849-0a5fed91-9c45-469c-af0a-2ee1af48e747.png)

In index.html, there will be two parts of logic for loading JS scripts, and different logics are executed according to whether the browser supports ESM:

- Browsers that support ESM `<script>`: load js files via `<script type="module">`

![image](https://user-images.githubusercontent.com/22230850/199001885-e8859c04-25e5-41a1-819c-6ab509fb038e.png)

- Browsers that do not support ESM `<script>`: additionally load the js file corresponding to `-legacy` through `<script nomodule>`

> Both types of files are loaded, but the -legacy file is actually executed

![image](https://user-images.githubusercontent.com/22230850/199001933-3208b569-e431-45a6-a0b3-984baf64926f.png)

In addition, you can note: Since ESM is not supported, in the `<script nomodule>` script, `System` is used to load the module.

![image](https://user-images.githubusercontent.com/22230850/199001963-84ceac4d-2025-4e4f-9b97-d9a614608f3d.png)

#### 5. Visit the page

##### Chrome 106

The output is correct:

![image](https://user-images.githubusercontent.com/22230850/199002003-39f6cb8b-c390-4f8b-9732-a4106b4b9a5f.png)

Load the file as high version js:

![image](https://user-images.githubusercontent.com/22230850/199002045-13d71195-b1f8-4a24-9e05-d3f5d9427d6f.png)

##### Chrome 64

Output error:

Reason: No polyfills block generated for low-version modern browsers!

![image](https://user-images.githubusercontent.com/22230850/199001353-91020004-0126-4e65-8fa1-79a16279997c.png)

Load the file as high version js:

![image](https://user-images.githubusercontent.com/22230850/199002093-f155d862-d164-4a85-9fa9-dba720f64a91.png)

##### IE11

The output is correct:

![image](https://user-images.githubusercontent.com/22230850/199002121-d77644ff-dc3d-4d69-991a-171b2fef469f.png)

Load file:

Additional loaded `-legacy` files, including polyfills.

![image](https://user-images.githubusercontent.com/22230850/199002143-9b65b76d-7730-486c-9219-a72f87fb5b68.png)

#### 6. Conclusion

With the default configuration, it is compatible with legacy browsers, but not modern browsers with lower versions.

### Increase compatibility with low-version modern browser configuration

#### 1. Configuration options

```JavaScript
// vite.config.ts
...
legacy({
  targets: ['ie >= 11'], // expected compatible browser target range
  renderLegacyChunks: true, // need to generate legacy browser compatible chunks (default true)
  // ******** change the following configuration based on the previous step ******** //
  modernPolyfills: true, // auto detect polyfills required by modern browsers in the current target range
}),
...
```

#### 2. Build log

![image](https://user-images.githubusercontent.com/22230850/199002178-82c08c2c-578d-472c-8b81-b4f4386ac444.png)

Set `modernPolyfills: true` to automatically detect polyfills required by modern browsers in the current target range

#### 3. Build output file

![image](https://user-images.githubusercontent.com/22230850/199002213-a6c7a2ed-b270-4e64-8ad3-6996a6f77189.png)

Generated one more polyfills file for modern browsers

#### 4. index.html

![image](https://user-images.githubusercontent.com/22230850/199002271-be8843e5-cd83-405d-8452-0544eea92e40.png)

Added load polyfills-modern script

#### 5. Visit the page

##### Chrome 106

The output is correct:

![image](https://user-images.githubusercontent.com/22230850/199002301-c8a80e9f-07c5-4b41-bdf4-9e19897cc59a.png)

Load file:

- High version js, with polyfills-modern loaded at the same time (in fact, this file is not needed):

![image](https://user-images.githubusercontent.com/22230850/199002328-f0e96868-284c-4365-8072-ce5271397197.png)

##### Chrome 64

The output is correct (goal achieved!):

![image](https://user-images.githubusercontent.com/22230850/199002706-033d706f-7527-4279-b380-e2bea6cafccb.png)

Load file:

- High version js + polyfills-modern (correct!)

![image](https://user-images.githubusercontent.com/22230850/199002785-cb9a2f56-bd8b-4ff4-a066-80279617aa47.png)

##### IE11

The output is correct:

![image](https://user-images.githubusercontent.com/22230850/199002835-f8b39353-73e5-4432-86eb-4e06eb74ea95.png)

Load file:

- Two polyfills loaded (actually execute polyfills-legacy)

![image](https://user-images.githubusercontent.com/22230850/199002864-cad7f00f-5b5a-448a-b3e5-7f3cbfbcae6e.png)

#### 6. Conclusion

Through `renderLegacyChunks: true` compatible with legacy browsers, `modernPolyfills: true` compatible with lower version modern browsers, and finally compatible with all versions of browsers, achieve the goal! <br />Insufficient: The introduction of unnecessary files in high-version modern browsers and legacy browsers will increase traffic consumption, but it has little effect.

### Other configuration way

In the previous configuration, the required polyfills are automatically detected, and it can also be achieved by manually adding explicit polyfills:

```JavaScript
// vite.config.ts
...
legacy({
  targets: ['ie >= 11'], // expected compatible browser target range
  renderLegacyChunks: true, // need to generate legacy browser compatible chunks
  polyfills: ['es/global-this', 'es/array/includes'], // manually add polyfills required by legacy browsers
  modernPolyfills: ['es/global-this'], // manually add polyfills required by modern browsers
}),
...
```

Benefit: Doesn't introduce unnecessary polyfills, as shown in the following figure

![image](https://user-images.githubusercontent.com/22230850/199002902-4fae135d-dcb8-42b9-b598-b6c322d2b263.png)

Disadvantages: Manual addition is troublesome, easy to miss, and the problem may be discovered after the deployment of production!

## Compatible with modern browsers only

> With the above foundation, the next implementation is relatively simple!

### Target

#### Compatible browsers and versions

- Chrome 64: The lowest version of the modern browser
- Chrome 106: The latest version of the modern browser

### Configure

```JavaScript
// vite.config.ts
...
legacy({
  targets: ['chrome >= 64'], // compatible with modern browsers only
  renderLegacyChunks: false, // no need to generate legacy browser compatibility chunks
	modernPolyfills: true, // auto detect polyfills required by modern browsers in the current target range
}),
...
```

Because we don't need to be compatible with legacy browsers, we can set `renderLegacyChunks: false`, and we only need to detect polyfills `modernPolyfills: true` required by modern browsers.

### Build result

#### 1. Log

![image](https://user-images.githubusercontent.com/22230850/199002943-b8c90106-88b0-4766-b7e6-224bc57196b2.png)

Only detect modern polyfills.

#### 2. Output file

![image](https://user-images.githubusercontent.com/22230850/199002988-b1974d74-22ca-4229-b59d-e9793b4c69f8.png)

Only extra polyfills-modern files will be output.

#### 3. index.html

![image](https://user-images.githubusercontent.com/22230850/199003015-3265b703-c325-4ee8-87f7-ae392d457e45.png)

### Visit the page

Chrome 64, Chrome 106 is correct, and the loading file is the same (correct!)

![image](https://user-images.githubusercontent.com/22230850/199003056-7861872b-bdc1-41ac-9097-5485d22cd65b.png)

### Conclusion

If legacy browsers are completely ignored, generation of legacy chunks can be disabled: `renderLegacyChunks: false`, in which case the `polyfills` option will also have no effect.

At the same time, if you want to be compatible with lower versions of modern browsers, you can set the compatible target range and automatically detect the polyfills needed in the target range through `modernPolyfills: true`, or you can manually add only the polyfills you need.
