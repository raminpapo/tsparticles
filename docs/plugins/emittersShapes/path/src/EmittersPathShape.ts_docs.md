# EmittersPathShape.ts

**Path**: `plugins/emittersShapes/path/src/EmittersPathShape.ts`
**Size**: 3.6 KB
**Lines**: 116
**Words**: 349
**Characters**: 3,705

## Overview

This is a TypeScript file.

Contains 1 class(es). 

## Source Code

```typescript
import { EmitterShapeBase, type IRandomPositionData } from "@tsparticles/plugin-emitters";
import { type ICoordinates, type IDimension, errorPrefix, percentDenominator } from "@tsparticles/engine";
import { generateRandomPointOnPathPerimeter, generateRandomPointWithinPath } from "./utils.js";
import type { EmittersPathShapeOptions } from "./Options/Classes/EmittersPathShapeOptions.js";

const half = 0.5;

export class EmittersPathShape extends EmitterShapeBase<EmittersPathShapeOptions> {
    checkContext: CanvasRenderingContext2D;
    path: Path2D;
    points: ICoordinates[];

    constructor(position: ICoordinates, size: IDimension, fill: boolean, options: EmittersPathShapeOptions) {
        super(position, size, fill, options);

        const ctx = document.createElement("canvas").getContext("2d");

        if (!ctx) {
            throw new Error(`${errorPrefix} No 2d context available`);
        }

        this.checkContext = ctx;

        this.points = options.points;

        const pathData = this.points,
            path = new Path2D(),
            offset = {
                x: position.x - size.width * half,
                y: position.y - size.height * half,
            };

        for (const [index, point] of pathData.entries()) {
            const coords = {
                x: offset.x + (point.x * size.width) / percentDenominator,
                y: offset.y + (point.y * size.height) / percentDenominator,
            };

            if (!index) {
                path.moveTo(coords.x, coords.y);
            } else {
                path.lineTo(coords.x, coords.y);
            }
        }

        const firstIndex = 0,
            firstPathData = pathData[firstIndex];

        if (firstPathData) {
            const coords = {
                x: offset.x + (firstPathData.x * size.width) / percentDenominator,
                y: offset.y + (firstPathData.y * size.height) / percentDenominator,
            };

            path.lineTo(coords.x, coords.y);
        }

        this.path = path;
    }

    async init(): Promise<void> {
        // nothing to do
    }

    randomPosition(): IRandomPositionData | null {
        const ctx = this.checkContext,
            position = this.position,
            size = this.size,
            fill = this.fill,
            path = this.path,
            res = fill
                ? generateRandomPointWithinPath(ctx, path, position, size)
                : generateRandomPointOnPathPerimeter(ctx, path, position, size);

        return res ? { position: res } : null;
    }

    resize(position: ICoordinates, size: IDimension): void {
        super.resize(position, size);

        const pathData = this.points,
            path = new Path2D(),
            offset = {
                x: position.x - size.width * half,
                y: position.y - size.height * half,
            };

        for (const [index, point] of pathData.entries()) {
            const coords = {
                x: offset.x + (point.x * size.width) / percentDenominator,
                y: offset.y + (point.y * size.height) / percentDenominator,
            };

            if (!index) {
                path.moveTo(coords.x, coords.y);
            } else {
                path.lineTo(coords.x, coords.y);
            }
        }

        const firstIndex = 0,
            firstPathData = pathData[firstIndex];

        if (firstPathData) {
            const coords = {
                x: offset.x + (firstPathData.x * size.width) / percentDenominator,
                y: offset.y + (firstPathData.y * size.height) / percentDenominator,
            };

            path.lineTo(coords.x, coords.y);
        }

        this.path = path;
    }
}

```



## Detailed Analysis

**Imports** (4):
- `import { EmitterShapeBase, type IRandomPositionData } from "@tsparticles/plugin-emitters";`
- `import { type ICoordinates, type IDimension, errorPrefix, percentDenominator } from "@tsparticles/engine";`
- `import { generateRandomPointOnPathPerimeter, generateRandomPointWithinPath } from "./utils.js";`
- `import type { EmittersPathShapeOptions } from "./Options/Classes/EmittersPathShapeOptions.js";`



## Code Structure

### Classes (1)

- **EmittersPathShape** (line 8)
  ```
  export class EmittersPathShape extends EmitterShapeBase<EmittersPathShapeOptions> {
  ```


## Dependencies

Found 4 import statement(s):

- `import { EmitterShapeBase, type IRandomPositionData } from "@tsparticles/plugin-emitters";`
- `import { type ICoordinates, type IDimension, errorPrefix, percentDenominator } from "@tsparticles/engine";`
- `import { generateRandomPointOnPathPerimeter, generateRandomPointWithinPath } from "./utils.js";`
- `import type { EmittersPathShapeOptions } from "./Options/Classes/EmittersPathShapeOptions.js";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.



## Related Files

- [utils.ts](./utils.ts_docs.md)
- [index.ts](./index.ts_docs.md)
- [EmittersPathShapeGenerator.ts](./EmittersPathShapeGenerator.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.204226
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
