# themes.ts

**Path**: `utils/configs/src/t/themes.ts`
**Size**: 4.0 KB
**Lines**: 174
**Words**: 294
**Characters**: 4,071

## Overview

This is a TypeScript file.



## Source Code

```typescript
import type { ISourceOptions } from "@tsparticles/engine";

const options: ISourceOptions = {
    key: "themes",
    name: "Themes",
    themes: [
        {
            name: "light",
            default: {
                value: true,
                auto: true,
                mode: "light",
            },
            options: {
                background: {
                    color: "#ffffff",
                },
                particles: {
                    color: {
                        value: ["#000000", "#0000ff"],
                    },
                },
            },
        },
        {
            name: "dark",
            default: {
                value: true,
                auto: true,
                mode: "dark",
            },
            options: {
                background: {
                    color: "#000000",
                },
                particles: {
                    color: {
                        value: ["#ffffff", "#ff0000"],
                    },
                },
            },
        },
        {
            name: "red",
            options: {
                background: {
                    color: "#ff0000",
                },
                particles: {
                    color: {
                        value: ["#ffffff", "#000000"],
                    },
                },
            },
        },
        {
            name: "green",
            options: {
                background: {
                    color: "#00ff00",
                },
                particles: {
                    color: {
                        value: ["#000000", "#0000ff"],
                    },
                },
            },
        },
        {
            name: "blue",
            options: {
                background: {
                    color: "#0000ff",
                },
                particles: {
                    color: {
                        value: ["#ffffff", "#00ff00"],
                    },
                },
            },
        },
        {
            name: "yellow",
            options: {
                background: {
                    color: "#ffff00",
                },
                particles: {
                    color: {
                        value: ["#000000", "#ff0000"],
                    },
                },
            },
        },
        {
            name: "cyan",
            options: {
                background: {
                    color: "#00ffff",
                },
                particles: {
                    color: {
                        value: ["#000000", "#ff00ff"],
                    },
                },
            },
        },
        {
            name: "grey",
            options: {
                background: {
                    color: "#777777",
                },
                particles: {
                    color: {
                        value: ["#ffffff", "#000000"],
                    },
                },
            },
        },
    ],
    fpsLimit: 60,
    particles: {
        number: {
            value: 30,
            density: {
                enable: true,
            },
        },
        shape: {
            type: ["circle", "square"],
        },
        opacity: {
            value: 1,
        },
        size: {
            value: {
                min: 15,
                max: 30,
            },
        },
        rotate: {
            value: 0,
            direction: "random",
            animation: {
                speed: 5,
                enable: true,
            },
        },
        move: {
            enable: true,
            speed: 6,
            direction: "none",
            outModes: "out",
        },
    },
    interactivity: {
        detectsOn: "canvas",
        events: {
            onHover: {
                enable: true,
                mode: "repulse",
            },
            onClick: {
                enable: true,
                mode: "push",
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

- [triangles.ts](./triangles.ts_docs.md)
- [index.ts](./index.ts_docs.md)
- [twinkle.ts](./twinkle.ts_docs.md)
- [textMaskMultiline.ts](./textMaskMultiline.ts_docs.md)
- [trailImage.ts](./trailImage.ts_docs.md)
- [trail.ts](./trail.ts_docs.md)
- [test.ts](./test.ts_docs.md)
- [tilt.ts](./tilt.ts_docs.md)
- [textMask.ts](./textMask.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.537227
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
