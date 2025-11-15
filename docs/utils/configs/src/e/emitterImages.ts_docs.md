# emitterImages.ts

**Path**: `utils/configs/src/e/emitterImages.ts`
**Size**: 4.5 KB
**Lines**: 137
**Words**: 229
**Characters**: 4,626

## Overview

This is a TypeScript file.



## Source Code

```typescript
import type { ISourceOptions } from "@tsparticles/engine";

const options: ISourceOptions = {
    key: "emitterImages",
    name: "Emitter Images",
    particles: {
        move: {
            enable: true,
            outModes: "destroy",
            speed: 2,
        },
        number: {
            density: {
                enable: true,
            },
            value: 80,
        },
        opacity: {
            value: 1,
        },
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
            type: "circle",
        },
        size: {
            value: 16,
        },
    },
    background: {
        color: "#fff",
    },
    emitters: {
        particles: {
            shape: {
                type: "image",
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
            },
        },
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

- [emitterTextStrokeShape.ts](./emitterTextStrokeShape.ts_docs.md)
- [emitterShapes.ts](./emitterShapes.ts_docs.md)
- [emitterPaths.ts](./emitterPaths.ts_docs.md)
- [effectBubble.ts](./effectBubble.ts_docs.md)
- [index.ts](./index.ts_docs.md)
- [effectTrailTransform.ts](./effectTrailTransform.ts_docs.md)
- [emitterAngled.ts](./emitterAngled.ts_docs.md)
- [emitter.ts](./emitter.ts_docs.md)
- [emitterSpawnColor.ts](./emitterSpawnColor.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.497227
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
