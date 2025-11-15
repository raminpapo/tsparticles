# clickConfetti.ts

**Path**: `utils/configs/src/c/clickConfetti.ts`
**Size**: 3.9 KB
**Lines**: 166
**Words**: 296
**Characters**: 3,958

## Overview

This is a TypeScript file.



## Source Code

```typescript
import type { ISourceOptions } from "@tsparticles/engine";

const options: ISourceOptions = {
    key: "clickConfetti",
    name: "Click Confetti",
    fpsLimit: 60,
    interactivity: {
        events: {
            onClick: {
                enable: true,
                mode: "emitter",
            },
        },
        modes: {
            emitters: {
                direction: "none",
                spawnColor: {
                    value: "#ff0000",
                    animation: {
                        h: {
                            enable: true,
                            offset: {
                                min: -1.4,
                                max: 1.4,
                            },
                            speed: 0.1,
                            sync: false,
                        },
                        l: {
                            enable: true,
                            offset: {
                                min: 20,
                                max: 80,
                            },
                            speed: 0,
                            sync: false,
                        },
                    },
                },
                life: {
                    count: 1,
                    duration: 0.1,
                    delay: 0.6,
                },
                rate: {
                    delay: 0.1,
                    quantity: 100,
                },
                size: {
                    width: 0,
                    height: 0,
                },
            },
        },
    },
    particles: {
        number: {
            value: 0,
        },
        color: {
            value: "#f00",
        },
        shape: {
            type: ["circle", "square", "polygon"],
            options: {
                polygon: {
                    sides: 6,
                },
            },
        },
        opacity: {
            value: {
                min: 0,
                max: 1,
            },
            animation: {
                enable: true,
                speed: 1,
                startValue: "max",
                destroy: "min",
            },
        },
        size: {
            value: {
                min: 3,
                max: 7,
            },
        },
        life: {
            duration: {
                sync: true,
                value: 7,
            },
            count: 1,
        },
        move: {
            enable: true,
            gravity: {
                enable: true,
            },
            drift: {
                min: -2,
                max: 2,
            },
            speed: {
                min: 10,
                max: 30,
            },
            decay: 0.1,
            direction: "none",
            random: false,
            straight: false,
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
                value: 25,
            },
            enable: true,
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
    detectRetina: true,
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

- [chars.ts](./chars.ts_docs.md)
- [index.ts](./index.ts_docs.md)
- [clickPause.ts](./clickPause.ts_docs.md)
- [colorAnimation.ts](./colorAnimation.ts_docs.md)
- [collisionsAbsorb.ts](./collisionsAbsorb.ts_docs.md)
- [connect.ts](./connect.ts_docs.md)
- [curlNoise.ts](./curlNoise.ts_docs.md)
- [collisionsDestroy.ts](./collisionsDestroy.ts_docs.md)
- [cards.ts](./cards.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.490227
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
