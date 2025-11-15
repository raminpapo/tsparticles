# shapePath.ts

**Path**: `utils/configs/src/s/shapePath.ts`
**Size**: 5.7 KB
**Lines**: 171
**Words**: 266
**Characters**: 5,817

## Overview

This is a TypeScript file.



## Source Code

```typescript
import type { ISourceOptions } from "@tsparticles/engine";

const options: ISourceOptions = {
    key: "shapePath",
    name: "Shape Path",
    particles: {
        number: {
            value: 80,
            density: {
                enable: true,
            },
        },
        color: {
            value: "#ff0000",
            animation: {
                enable: true,
                speed: 20,
                sync: true,
            },
        },
        shape: {
            type: "path",
            options: {
                path: [
                    {
                        segments: [
                            {
                                type: "line",
                                values: [
                                    {
                                        x: -0.5,
                                        y: -0.5,
                                    },
                                ],
                            },
                            {
                                type: "bezier",
                                values: [
                                    {
                                        x: -0.5,
                                        y: 0.5,
                                    },
                                    {
                                        x: 1,
                                        y: 1,
                                    },
                                    {
                                        x: 1,
                                        y: 0.5,
                                    },
                                    {
                                        x: 1,
                                        y: -0.5,
                                    },
                                ],
                            },
                            {
                                type: "quadratic",
                                values: [
                                    {
                                        x: 0.5,
                                        y: 0.5,
                                    },
                                    {
                                        x: 0.5,
                                        y: -0.5,
                                    },
                                    {
                                        x: -0.5,
                                        y: 0.5,
                                    },
                                ],
                            },
                            {
                                type: "line",
                                values: [
                                    {
                                        x: 0.5,
                                        y: -0.5,
                                    },
                                ],
                            },
                        ],
                        half: false,
                    },
                    {
                        segments: [
                            {
                                type: "line",
                                values: [
                                    {
                                        x: -1,
                                        y: -1,
                                    },
                                ],
                            },
                            {
                                type: "bezier",
                                values: [
                                    {
                                        x: -1,
                                        y: 1,
                                    },
                                    {
                                        x: 1,
                                        y: 1,
                                    },
                                    {
                                        x: 0.5,
                                        y: 1,
                                    },
                                    {
                                        x: -0.5,
                                        y: 1,
                                    },
                                ],
                            },
                            {
                                type: "quadratic",
                                values: [
                                    {
                                        x: 1,
                                        y: 1,
                                    },
                                    {
                                        x: 1,
                                        y: -1,
                                    },
                                    {
                                        x: -1,
                                        y: 1,
                                    },
                                ],
                            },
                            {
                                type: "line",
                                values: [
                                    {
                                        x: 1,
                                        y: -1,
                                    },
                                ],
                            },
                        ],
                        half: false,
                    },
                ],
            },
        },
        opacity: {
            value: 0.5,
        },
        size: {
            value: {
                min: 5,
                max: 50,
            },
        },
        move: {
            enable: true,
            speed: 6,
            direction: "none",
        },
    },
    background: {
        color: "#000000",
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

- [soundsNotes.ts](./soundsNotes.ts_docs.md)
- [snow.ts](./snow.ts_docs.md)
- [style.ts](./style.ts_docs.md)
- [strokeAnimation.ts](./strokeAnimation.ts_docs.md)
- [soundsMelodies.ts](./soundsMelodies.ts_docs.md)
- [shapeHeart.ts](./shapeHeart.ts_docs.md)
- [shapeEmojiPadding.ts](./shapeEmojiPadding.ts_docs.md)
- [shapeArrow.ts](./shapeArrow.ts_docs.md)
- [index.ts](./index.ts_docs.md)
- [shapeInfinity.ts](./shapeInfinity.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.531227
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
