# utils.ts

**Path**: `plugins/emittersShapes/canvas/src/utils.ts`
**Size**: 4.6 KB
**Lines**: 171
**Words**: 473
**Characters**: 4,715

## Overview

This is a TypeScript file.

**File Header**:
```
/**
 * @param ctx -
 * @param size -
 * @param offset -
 * @param clear -
 * @returns the canvas pixel data
 */
```

Contains 3 function(s). 

## Source Code

```typescript
import type { CanvasPixelData, TextLineData } from "./types.js";
import { type ICoordinates, type IDimension, type IRgba, errorPrefix, isNumber } from "@tsparticles/engine";
import type { TextOptions } from "./Options/Classes/TextOptions.js";

const origin: ICoordinates = {
        x: 0,
        y: 0,
    },
    minWidth = 0;

/**
 * @param ctx -
 * @param size -
 * @param offset -
 * @param clear -
 * @returns the canvas pixel data
 */
export function getCanvasImageData(
    ctx: CanvasRenderingContext2D,
    size: IDimension,
    offset: number,
    clear = true,
): CanvasPixelData {
    const imageData = ctx.getImageData(origin.x, origin.y, size.width, size.height).data;

    if (clear) {
        ctx.clearRect(origin.x, origin.y, size.width, size.height);
    }

    const pixels: IRgba[][] = [];

    for (let i = 0; i < imageData.length; i += offset) {
        const idx = i / offset,
            pos = {
                x: idx % size.width,
                y: Math.floor(idx / size.width),
            };

        if (!pixels[pos.y]) {
            pixels[pos.y] = [];
        }

        const indexesOffset = {
                r: 0,
                g: 1,
                b: 2,
                a: 3,
            },
            alphaFactor = 255;

        pixels[pos.y][pos.x] = {
            r: imageData[i + indexesOffset.r],
            g: imageData[i + indexesOffset.g],
            b: imageData[i + indexesOffset.b],
            a: imageData[i + indexesOffset.a] / alphaFactor,
        };
    }

    return {
        pixels,
        width: Math.min(...pixels.map(row => row.length)),
        height: pixels.length,
    };
}

/**
 * @param src -
 * @param offset -
 * @returns the canvas pixel data
 */
export function getImageData(src: string, offset: number): Promise<CanvasPixelData> {
    const image = new Image();

    image.crossOrigin = "Anonymous";

    const p = new Promise<CanvasPixelData>((resolve, reject) => {
        image.onerror = reject;
        image.onload = (): void => {
            const canvas = document.createElement("canvas");

            canvas.width = image.width;
            canvas.height = image.height;

            const context = canvas.getContext("2d");

            if (!context) {
                return reject(new Error(`${errorPrefix} Could not get canvas context`));
            }

            context.drawImage(
                image,
                origin.x,
                origin.y,
                image.width,
                image.height,
                origin.x,
                origin.y,
                canvas.width,
                canvas.height,
            );

            resolve(getCanvasImageData(context, canvas, offset));
        };
    });

    image.src = src;

    return p;
}

/**
 * @param textOptions -
 * @param offset -
 * @param fill -
 * @returns the canvas pixel data
 */
export function getTextData(textOptions: TextOptions, offset: number, fill: boolean): CanvasPixelData | undefined {
    const canvas = document.createElement("canvas"),
        context = canvas.getContext("2d"),
        { font, text, lines: linesOptions, color } = textOptions;

    if (!text || !context) {
        return;
    }

    const lines = text.split(linesOptions.separator),
        fontSize = isNumber(font.size) ? `${font.size}px` : font.size,
        linesData: TextLineData[] = [];

    let maxWidth = 0,
        totalHeight = 0;

    for (const line of lines) {
        context.font = `${font.style || ""} ${font.variant || ""} ${font.weight || ""} ${fontSize} ${font.family}`;

        const measure = context.measureText(line),
            lineData = {
                measure,
                text: line,
                height: measure.actualBoundingBoxAscent + measure.actualBoundingBoxDescent,
                width: measure.width,
            };

        maxWidth = Math.max(maxWidth || minWidth, lineData.width);
        totalHeight += lineData.height + linesOptions.spacing;

        linesData.push(lineData);
    }

    canvas.width = maxWidth;
    canvas.height = totalHeight;

    let currentHeight = 0;

    for (const line of linesData) {
        context.font = `${font.style || ""} ${font.variant || ""} ${font.weight || ""} ${fontSize} ${font.family}`;

        if (fill) {
            context.fillStyle = color;
            context.fillText(line.text, origin.x, currentHeight + line.measure.actualBoundingBoxAscent);
        } else {
            context.strokeStyle = color;
            context.strokeText(line.text, origin.x, currentHeight + line.measure.actualBoundingBoxAscent);
        }

        currentHeight += line.height + linesOptions.spacing;
    }

    return getCanvasImageData(context, canvas, offset);
}

```



## Detailed Analysis

**Imports** (3):
- `import type { CanvasPixelData, TextLineData } from "./types.js";`
- `import { type ICoordinates, type IDimension, type IRgba, errorPrefix, isNumber } from "@tsparticles/engine";`
- `import type { TextOptions } from "./Options/Classes/TextOptions.js";`



## Code Structure


### Functions (3)

- **getCanvasImageData** (line 18)
  ```
  export function getCanvasImageData(
  ```
- **getImageData** (line 71)
  ```
  export function getImageData(src: string, offset: number): Promise<CanvasPixelData> {
  ```
- **getTextData** (line 117)
  ```
  export function getTextData(textOptions: TextOptions, offset: number, fill: boolean): CanvasPixelData | undefined {
  ```


## Dependencies

Found 3 import statement(s):

- `import type { CanvasPixelData, TextLineData } from "./types.js";`
- `import { type ICoordinates, type IDimension, type IRgba, errorPrefix, isNumber } from "@tsparticles/engine";`
- `import type { TextOptions } from "./Options/Classes/TextOptions.js";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.

Example function usage:
```typescript
// Using getCanvasImageData
import { getCanvasImageData } from './utils';
// Call getCanvasImageData(...)
```


## Related Files

- [EmittersCanvasShape.ts](./EmittersCanvasShape.ts_docs.md)
- [types.ts](./types.ts_docs.md)
- [EmittersCanvasShapeGenerator.ts](./EmittersCanvasShapeGenerator.ts_docs.md)
- [index.ts](./index.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.193226
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
