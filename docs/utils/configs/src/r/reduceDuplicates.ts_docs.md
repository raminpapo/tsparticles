# reduceDuplicates.ts

**Path**: `utils/configs/src/r/reduceDuplicates.ts`
**Size**: 4.1 KB
**Lines**: 131
**Words**: 222
**Characters**: 4,224

## Overview

This is a TypeScript file.



## Source Code

```typescript
import type { ISourceOptions } from "@tsparticles/engine";

const options: ISourceOptions = {
    key: "reduceDuplicates",
    name: "Reduce Duplicates",
    particles: {
        color: {
            value: "#ffffff",
        },
        move: {
            direction: "none",
            enable: true,
            outModes: "bounce",
            speed: 2,
        },
        number: {
            value: 16,
        },
        opacity: {
            value: 1,
        },
        reduceDuplicates: true,
        rotate: {
            animation: {
                enable: true,
                speed: 5,
                sync: false,
            },
            direction: "random",
            value: {
                min: 0,
                max: 360,
            },
        },
        shape: {
            options: {
                image: [
                    {
                        src: "https://particles.js.org/images/fruits/apple.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/avocado.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/banana.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/berries.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/cherry.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/grapes.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/lemon.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/orange.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/peach.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/pear.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/pepper.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/plum.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/star.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/strawberry.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/watermelon.png",
                        width: 32,
                        height: 32,
                    },
                    {
                        src: "https://particles.js.org/images/fruits/watermelon_slice.png",
                        width: 32,
                        height: 32,
                    },
                ],
            },
            type: "image",
        },
        size: {
            value: 16,
        },
    },
    background: {
        color: "#fff",
    },
};
export default options;

```



## Detailed Analysis

**Imports** (1):
- `import type { ISourceOptions } from "@tsparticles/engine";`

**Exports** (1):
- `export default options;`



## Code Structure

No structured elements detected.

## Dependencies

Found 1 import statement(s):

- `import type { ISourceOptions } from "@tsparticles/engine";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.



## Related Files

- [responsive.ts](./responsive.ts_docs.md)
- [reactSimple.ts](./reactSimple.ts_docs.md)
- [repulseQuart.ts](./repulseQuart.ts_docs.md)
- [reactDefaults.ts](./reactDefaults.ts_docs.md)
- [random.ts](./random.ts_docs.md)
- [ring.ts](./ring.ts_docs.md)
- [index.ts](./index.ts_docs.md)
- [reactNightSky.ts](./reactNightSky.ts_docs.md)
- [reactPolygonMask.ts](./reactPolygonMask.ts_docs.md)
- [repulseExpo.ts](./repulseExpo.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.525227
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
