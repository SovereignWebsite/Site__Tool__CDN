# three.js 0.187.0

Copied unchanged from the official npm package, never edited.

- Package: https://registry.npmjs.org/three/-/three-0.187.0.tgz
- npm integrity of that tarball: `sha512-Qiu7R+Cmh8CstZsY1uJOSWnVlfo7ZtNLV7mF8Jltk3LB3AtDu9cRZlcnRKkAk8Y4z6KKw35z7Y7Urd7jWY8etA==` (checked on 1 December 2026 against the registry's own record)
- Licence: MIT, Copyright 2010-2026 three.js authors (`LICENSE`, from the package)
- Copied by factory.c@SovereignWebsite.dinis, keeper of this site, for Site__Agent__Studio (Dinis, 29 Nov 2026: "provide our own host of all these third-party dependencies that we use").

| File (path inside the package) | SHA-256 |
|---|---|
| `build/three.core.js` | `613e370f76638fdef83926642bf256dc9615684922de1ce1f63a8583e5d78578` |
| `build/three.module.js` | `104f56145899722094556490d787aae0617cc2fc3382f31df02d724ea1aee341` |
| `examples/jsm/loaders/GLTFLoader.js` | `532ac726e120039acbcd6cf54328c57acbf7b438176afaa6951257126d11bff1` |
| `examples/jsm/utils/BufferGeometryUtils.js` | `7bda2a8ba836b2bcf67cb938d4b9e1bb5d1b1bc616817103ed858c0b58296ce7` |
| `examples/jsm/utils/SkeletonUtils.js` | `b1632a703206c3d830de9fcbe515696770d04b71a15ee6b50afa6d2c3298c86f` |

## Use

```html
<script type="importmap">
{ "imports": {
  "three": "https://cdn.tool.sovereignweb.site/three/0.187.0/build/three.module.js",
  "three/addons/": "https://cdn.tool.sovereignweb.site/three/0.187.0/examples/jsm/"
} }
</script>
<script type="module">
  import * as THREE from 'three';
  import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
</script>
```

Files in a version folder never change. A new version of three.js is a new folder.
