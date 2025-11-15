# fireworks2.ts

**Path**: `utils/configs/src/f/fireworks2.ts`
**Size**: 5.3 KB
**Lines**: 198
**Words**: 357
**Characters**: 5,404

## Overview

This is a TypeScript file.



## Source Code

```typescript
import { EventType, type ISourceOptions, type Particle } from "@tsparticles/engine";

const options: ISourceOptions = {
    key: "fireworks2",
    name: "Fireworks 2",
    fullScreen: {
        enable: true,
    },
    background: {
        color: "#ffffff",
        image: "url('https://particles.js.org/images/background3.jpg')",
        position: "50% 50%",
        repeat: "no-repeat",
        size: "cover",
    },
    backgroundMask: {
        enable: true,
        cover: {
            color: "#000",
        },
    },
    emitters: {
        direction: "top",
        life: {
            count: 0,
            duration: 0.1,
            delay: 0.1,
        },
        rate: {
            delay: 0.15,
            quantity: 1,
        },
        size: {
            width: 100,
            height: 0,
        },
        position: {
            y: 100,
            x: 50,
        },
    },
    particles: {
        color: {
            value: "#fff",
        },
        number: {
            value: 0,
        },
        destroy: {
            bounds: {
                top: 30,
            },
            mode: "split",
            split: {
                count: 1,
                factor: {
                    value: 0.333333,
                },
                rate: {
                    value: 100,
                },
                particles: {
                    stroke: {
                        width: 0,
                    },
                    color: {
                        value: ["#ff595e", "#ffca3a", "#8ac926", "#1982c4", "#6a4c93"],
                    },
                    number: {
                        value: 0,
                    },
                    collisions: {
                        enable: false,
                    },
                    destroy: {
                        bounds: {
                            top: 0,
                        },
                    },
                    opacity: {
                        value: {
                            min: 0.1,
                            max: 1,
                        },
                        animation: {
                            enable: true,
                            speed: 0.7,
                            sync: false,
                            startValue: "max",
                            destroy: "min",
                        },
                    },
                    effect: {
                        type: "trail",
                        options: {
                            trail: {
                                length: {
                                    min: 5,
                                    max: 10,
                                },
                            },
                        },
                    },
                    shape: {
                        type: "circle",
                    },
                    size: {
                        value: 2,
                        animation: {
                            enable: false,
                        },
                    },
                    life: {
                        count: 1,
                        duration: {
                            value: {
                                min: 1,
                                max: 2,
                            },
                        },
                    },
                    move: {
                        enable: true,
                        gravity: {
                            enable: true,
                            acceleration: 9.81,
                            inverse: false,
                        },
                        decay: 0.1,
                        speed: {
                            min: 10,
                            max: 25,
                        },
                        direction: "outside",
                        outModes: "destroy",
                    },
                },
            },
        },
        life: {
            count: 1,
        },
        effect: {
            type: "trail",
            options: {
                trail: {
                    length: {
                        min: 10,
                        max: 30,
                    },
                    minWidth: 1,
                    maxWidth: 1,
                },
            },
        },
        shape: {
            type: "circle",
        },
        size: {
            value: 1,
        },
        move: {
            enable: true,
            gravity: {
                acceleration: 15,
                enable: true,
                inverse: true,
                maxSpeed: 100,
            },
            speed: {
                min: 10,
                max: 20,
            },
            outModes: {
                default: "destroy",
                top: "none",
            },
        },
    },
    sounds: {
        enable: true,
        events: [
            {
                event: EventType.particleRemoved,
                filter: (args: { data: { particle: Particle } }) => args.data.particle.options.move.gravity.inverse,
                audio: [
                    "https://particles.js.org/audio/explosion0.mp3",
                    "https://particles.js.org/audio/explosion1.mp3",
                    "https://particles.js.org/audio/explosion2.mp3",
                ],
            },
        ],
        volume: 50,
    },
};

export default options;

```



## Detailed Analysis

**Imports** (1):
- `import { EventType, type ISourceOptions, type Particle } from "@tsparticles/engine";`

**Exports** (1):
- `export default options;`



## Code Structure

No structured elements detected.

## Dependencies

Found 1 import statement(s):

- `import { EventType, type ISourceOptions, type Particle } from "@tsparticles/engine";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.



## Related Files

- [index.ts](./index.ts_docs.md)
- [forward.ts](./forward.ts_docs.md)
- [fireworks.ts](./fireworks.ts_docs.md)
- [fontawesome.ts](./fontawesome.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.500227
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
