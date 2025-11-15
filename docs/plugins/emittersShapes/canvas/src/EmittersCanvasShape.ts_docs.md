# EmittersCanvasShape.ts

**Path**: `plugins/emittersShapes/canvas/src/EmittersCanvasShape.ts`
**Size**: 4.0 KB
**Lines**: 146
**Words**: 388
**Characters**: 4,139

## Overview

This is a TypeScript file.

Contains 1 class(es). Contains 1 function(s). 

## Source Code

```typescript
import { EmitterShapeBase, type IRandomPositionData } from "@tsparticles/plugin-emitters";
import {
    type ICoordinates,
    type IDimension,
    type IRgba,
    getRandom,
    isFunction,
    isNull,
    isString,
} from "@tsparticles/engine";
import { getCanvasImageData, getImageData, getTextData } from "./utils.js";
import type { CanvasPixelData } from "./types.js";
import type { EmittersCanvasShapeOptions } from "./Options/Classes/EmittersCanvasShapeOptions.js";

const maxRetries = 100,
    half = 0.5;

export class EmittersCanvasShape extends EmitterShapeBase<EmittersCanvasShapeOptions> {
    filter: (pixel: IRgba) => boolean;
    pixelData: CanvasPixelData;
    scale: number;

    constructor(position: ICoordinates, size: IDimension, fill: boolean, options: EmittersCanvasShapeOptions) {
        super(position, size, fill, options);

        const filter = options.filter,
            minAlpha = 0;

        let filterFunc: (pixel: IRgba) => boolean = (pixel): boolean => pixel.a > minAlpha;

        if (filter !== undefined) {
            if (isString(filter)) {
                if (Object.hasOwn(window, filter)) {
                    const wndFilter = (window as unknown as Record<string, (pixel: IRgba) => boolean>)[filter];

                    if (isFunction(wndFilter)) {
                        filterFunc = wndFilter;
                    }
                }
            } else {
                filterFunc = filter;
            }
        }

        this.filter = filterFunc;

        this.scale = options.scale;

        this.pixelData = {
            pixels: [],
            height: 0,
            width: 0,
        };
    }

    async init(): Promise<void> {
        let pixelData: CanvasPixelData | undefined;

        const options = this.options,
            selector = options.selector,
            pixels = options.pixels,
            image = options.image,
            element = options.element,
            text = options.text,
            offset = pixels.offset;

        if (image) {
            const url = image.src;

            if (!url) {
                return;
            }

            pixelData = await getImageData(url, offset);
        } else if (text) {
            const data = getTextData(text, offset, this.fill);

            if (isNull(data)) {
                return;
            }

            pixelData = data;
        } else if (element ?? selector) {
            const canvas = element ?? (selector && document.querySelector<HTMLCanvasElement>(selector));

            if (!canvas) {
                return;
            }

            const context = canvas.getContext("2d");

            if (!context) {
                return;
            }

            pixelData = getCanvasImageData(context, canvas, offset);
        }

        if (!pixelData) {
            return;
        }

        this.pixelData = pixelData;
    }

    randomPosition(): IRandomPositionData | null {
        const { height, width } = this.pixelData,
            data = this.pixelData,
            position = this.position,
            scale = this.scale,
            positionOffset = {
                x: position.x - width * scale * half,
                y: position.y - height * scale * half,
            };

        for (let i = 0; i < maxRetries; i++) {
            const nextIndex = Math.floor(getRandom() * width * height),
                pixelPos = {
                    x: nextIndex % width,
                    y: Math.floor(nextIndex / width),
                },
                pixel = data.pixels[pixelPos.y][pixelPos.x],
                shouldCreateParticle = this.filter(pixel);

            if (!shouldCreateParticle) {
                continue;
            }

            return {
                position: {
                    x: pixelPos.x * scale + positionOffset.x,
                    y: pixelPos.y * scale + positionOffset.y,
                },
                color: { ...pixel },
                opacity: pixel.a,
            };
        }

        return null;
    }

    resize(position: ICoordinates, size: IDimension): void {
        super.resize(position, size);
    }
}

```



## Detailed Analysis

**Imports** (5):
- `import { EmitterShapeBase, type IRandomPositionData } from "@tsparticles/plugin-emitters";`
- `import {`
- `import { getCanvasImageData, getImageData, getTextData } from "./utils.js";`
- `import type { CanvasPixelData } from "./types.js";`
- `import type { EmittersCanvasShapeOptions } from "./Options/Classes/EmittersCanvasShapeOptions.js";`



## Code Structure

### Classes (1)

- **EmittersCanvasShape** (line 18)
  ```
  export class EmittersCanvasShape extends EmitterShapeBase<EmittersCanvasShapeOptions> {
  ```

### Functions (1)

- **wndFilter** (line 34)
  ```
  const wndFilter = (window as unknown as Record<string, (pixel: IRgba) => boolean>)[filter];
  ```


## Dependencies

Found 5 import statement(s):

- `import { EmitterShapeBase, type IRandomPositionData } from "@tsparticles/plugin-emitters";`
- `import {`
- `import { getCanvasImageData, getImageData, getTextData } from "./utils.js";`
- `import type { CanvasPixelData } from "./types.js";`
- `import type { EmittersCanvasShapeOptions } from "./Options/Classes/EmittersCanvasShapeOptions.js";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.

Example function usage:
```typescript
// Using wndFilter
import { wndFilter } from './EmittersCanvasShape';
// Call wndFilter(...)
```


## Related Files

- [utils.ts](./utils.ts_docs.md)
- [types.ts](./types.ts_docs.md)
- [EmittersCanvasShapeGenerator.ts](./EmittersCanvasShapeGenerator.ts_docs.md)
- [index.ts](./index.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.187226
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
