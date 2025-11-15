# emitterSpawnColor.ts

**Path**: `utils/configs/src/e/emitterSpawnColor.ts`
**Size**: 4.6 KB
**Lines**: 168
**Words**: 286
**Characters**: 4,746

## Overview

This is a TypeScript file.



## Source Code

```typescript
import { type ISourceOptions, MoveDirection } from "@tsparticles/engine";

const emitterRate = {
        delay: 0.1,
        quantity: 2,
    },
    options: ISourceOptions = {
        key: "emitterSpawnColor",
        name: "Emitter Spawn Color",
        particles: {
            opacity: {
                value: 1,
            },
            size: {
                value: 3,
            },
            life: {
                count: 1,
                duration: {
                    value: 5,
                },
            },
            move: {
                enable: true,
                speed: 3,
                outModes: {
                    default: "destroy",
                },
            },
        },
        background: {
            color: "#000000",
        },
        emitters: [
            {
                position: {
                    x: 33,
                    y: 0,
                },
                rate: emitterRate,
                particles: {
                    move: {
                        direction: MoveDirection.bottomRight,
                    },
                },
                spawnColor: {
                    value: "#ff0000",
                    animation: {
                        h: {
                            enable: true,
                            speed: 10,
                        },
                    },
                },
            },
            {
                position: {
                    x: 33,
                    y: 100,
                },
                rate: emitterRate,
                particles: {
                    move: {
                        direction: MoveDirection.topRight,
                    },
                },
                spawnColor: {
                    value: "#ff0000",
                    animation: {
                        s: {
                            enable: true,
                            speed: 10,
                            offset: {
                                min: -10,
                                max: 10,
                            },
                        },
                    },
                },
            },
            {
                position: {
                    x: 100,
                    y: 0,
                },
                rate: emitterRate,
                particles: {
                    move: {
                        direction: MoveDirection.bottomLeft,
                    },
                },
                spawnColor: {
                    value: "#ff0000",
                    animation: {
                        l: {
                            enable: true,
                            speed: 10,
                            offset: {
                                min: -10,
                                max: 10,
                            },
                        },
                    },
                },
            },
            {
                position: {
                    x: 100,
                    y: 100,
                },
                rate: emitterRate,
                particles: {
                    move: {
                        direction: MoveDirection.topLeft,
                    },
                },
                spawnColor: {
                    value: "#ff0000",
                    animation: {
                        h: {
                            enable: true,
                            speed: 10,
                        },
                        s: {
                            enable: true,
                            speed: 10,
                            offset: {
                                min: -10,
                                max: 10,
                            },
                        },
                    },
                },
            },
            {
                position: {
                    x: 66,
                    y: 50,
                },
                rate: emitterRate,
                particles: {
                    move: {
                        direction: MoveDirection.none,
                    },
                },
                spawnColor: {
                    value: "#ff0000",
                    animation: {
                        h: {
                            enable: true,
                            speed: 10,
                        },
                        l: {
                            enable: true,
                            speed: 10,
                            offset: {
                                min: -10,
                                max: 10,
                            },
                        },
                    },
                },
            },
        ],
    };

export default options;

```



## Detailed Analysis

**Imports** (1):
- `import { type ISourceOptions, MoveDirection } from "@tsparticles/engine";`

**Exports** (1):
- `export default options;`



## Code Structure

No structured elements detected.

## Dependencies

Found 1 import statement(s):

- `import { type ISourceOptions, MoveDirection } from "@tsparticles/engine";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.



## Related Files

- [emitterTextStrokeShape.ts](./emitterTextStrokeShape.ts_docs.md)
- [emitterShapes.ts](./emitterShapes.ts_docs.md)
- [emitterImages.ts](./emitterImages.ts_docs.md)
- [emitterPaths.ts](./emitterPaths.ts_docs.md)
- [effectBubble.ts](./effectBubble.ts_docs.md)
- [index.ts](./index.ts_docs.md)
- [effectTrailTransform.ts](./effectTrailTransform.ts_docs.md)
- [emitterAngled.ts](./emitterAngled.ts_docs.md)
- [emitter.ts](./emitter.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.498227
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
