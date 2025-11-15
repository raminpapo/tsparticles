# shapeEmoji.ts

**Path**: `utils/configs/src/s/shapeEmoji.ts`
**Size**: 5.0 KB
**Lines**: 189
**Words**: 321
**Characters**: 5,099

## Overview

This is a TypeScript file.



## Source Code

```typescript
import { type ISourceOptions, MoveDirection } from "@tsparticles/engine";

const emitterRate = {
        delay: 0.2,
        quantity: 1,
    },
    options: ISourceOptions = {
        key: "shapeEmoji",
        name: "Shape Emoji",
        particles: {
            opacity: {
                value: 1,
            },
            size: {
                value: {
                    min: 16,
                    max: 32,
                },
            },
            move: {
                enable: true,
                gravity: {
                    enable: true,
                },
                speed: 15,
                outModes: {
                    default: "destroy",
                    top: "none",
                },
            },
            rotate: {
                value: {
                    min: 0,
                    max: 360,
                },
                direction: "random",
                move: true,
                animation: {
                    enable: true,
                    speed: 60,
                },
            },
            tilt: {
                direction: "random",
                enable: true,
                value: {
                    min: 0,
                    max: 360,
                },
                animation: {
                    enable: true,
                    speed: 60,
                },
            },
            roll: {
                darken: {
                    enable: true,
                    value: 30,
                },
                enlighten: {
                    enable: true,
                    value: 30,
                },
                enable: true,
                mode: "both",
                speed: {
                    min: 15,
                    max: 25,
                },
            },
            wobble: {
                distance: 30,
                enable: true,
                move: true,
                speed: {
                    min: -15,
                    max: 15,
                },
            },
        },
        background: {
            color: "#000000",
        },
        emitters: [
            {
                position: {
                    x: 0,
                    y: 33,
                },
                rate: emitterRate,
                particles: {
                    move: {
                        direction: MoveDirection.topRight,
                    },
                    shape: {
                        type: "emoji",
                        options: {
                            emoji: {
                                value: "🦄",
                            },
                        },
                    },
                },
            },
            {
                position: {
                    x: 0,
                    y: 66,
                },
                rate: emitterRate,
                particles: {
                    move: {
                        direction: MoveDirection.topRight,
                    },
                    shape: {
                        type: "emoji",
                        options: {
                            emoji: {
                                value: "🌈",
                            },
                        },
                    },
                },
            },
            {
                position: {
                    x: 100,
                    y: 33,
                },
                rate: emitterRate,
                particles: {
                    move: {
                        direction: MoveDirection.topLeft,
                    },
                    shape: {
                        type: "emoji",
                        options: {
                            emoji: {
                                value: "🎉",
                            },
                        },
                    },
                },
            },
            {
                position: {
                    x: 100,
                    y: 66,
                },
                rate: emitterRate,
                particles: {
                    move: {
                        direction: MoveDirection.topLeft,
                    },
                    shape: {
                        type: "emoji",
                        options: {
                            emoji: {
                                value: "🤡",
                            },
                        },
                    },
                },
            },
            {
                position: {
                    x: 50,
                    y: 50,
                },
                rate: emitterRate,
                particles: {
                    move: {
                        direction: MoveDirection.top,
                    },
                    shape: {
                        type: "emoji",
                        options: {
                            emoji: {
                                value: "🍑",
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

- **Last Modified**: 2025-11-15T20:35:41.529227
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
