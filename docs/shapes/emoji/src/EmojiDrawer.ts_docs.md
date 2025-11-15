# EmojiDrawer.ts

**Path**: `shapes/emoji/src/EmojiDrawer.ts`
**Size**: 4.5 KB
**Lines**: 164
**Words**: 379
**Characters**: 4,655

## Overview

This is a TypeScript file.

Contains 1 class(es). 

## Source Code

```typescript
import {
    type Container,
    type IShapeDrawData,
    type IShapeDrawer,
    type SingleOrMultiple,
    executeOnSingleOrMultiple,
    getRangeMax,
    isInArray,
    itemFromSingleOrMultiple,
    loadFont,
} from "@tsparticles/engine";
import type { EmojiParticle } from "./EmojiParticle.js";
import type { IEmojiShape } from "./IEmojiShape.js";
import { drawEmoji } from "./Utils.js";

const defaultFont = '"Twemoji Mozilla", Apple Color Emoji, "Segoe UI Emoji", "Noto Color Emoji", "EmojiOne Color"',
    noPadding = 0;

export class EmojiDrawer implements IShapeDrawer<EmojiParticle> {
    readonly validTypes = ["emoji"] as const;

    private readonly _emojiShapeDict: Map<string, ImageBitmap | HTMLCanvasElement> = new Map<string, ImageBitmap>();

    destroy(): void {
        for (const [key, data] of this._emojiShapeDict) {
            if (data instanceof ImageBitmap) {
                data?.close();
            }

            this._emojiShapeDict.delete(key);
        }
    }

    draw(data: IShapeDrawData<EmojiParticle>): void {
        const key = data.particle.emojiDataKey;

        if (!key) {
            return;
        }

        const image = this._emojiShapeDict.get(key);

        if (!image) {
            return;
        }

        drawEmoji(data, image);
    }

    async init(container: Container): Promise<void> {
        const options = container.actualOptions,
            { validTypes } = this;

        if (!validTypes.find(t => isInArray(t, options.particles.shape.type))) {
            return;
        }

        const promises: Promise<void>[] = [loadFont(defaultFont)],
            shapeOptions = validTypes
                .map(t => options.particles.shape.options[t])
                .find(t => !!t) as SingleOrMultiple<IEmojiShape>;

        if (shapeOptions) {
            executeOnSingleOrMultiple(shapeOptions, shape => {
                if (shape.font) {
                    promises.push(loadFont(shape.font));
                }
            });
        }

        await Promise.all(promises);
    }

    particleDestroy(particle: EmojiParticle): void {
        particle.emojiDataKey = undefined;
    }

    particleInit(_container: Container, particle: EmojiParticle): void {
        const double = 2,
            shapeData = particle.shapeData as unknown as IEmojiShape;

        if (!shapeData?.value) {
            return;
        }

        const emoji = itemFromSingleOrMultiple(shapeData.value, particle.randomIndexData);

        if (!emoji) {
            return;
        }

        const emojiOptions =
                typeof emoji === "string"
                    ? {
                          font: shapeData.font ?? defaultFont,
                          padding: shapeData.padding ?? noPadding,
                          value: emoji,
                      }
                    : {
                          font: defaultFont,
                          padding: noPadding,
                          ...shapeData,
                          ...emoji,
                      },
            font = emojiOptions.font,
            value = emojiOptions.value;

        const key = `${value}_${font}`;

        if (this._emojiShapeDict.has(key)) {
            particle.emojiDataKey = key;

            return;
        }

        const padding = emojiOptions.padding * double,
            maxSize = getRangeMax(particle.size.value),
            fullSize = maxSize + padding,
            canvasSize = fullSize * double;

        let image: ImageBitmap | HTMLCanvasElement;

        if (typeof OffscreenCanvas !== "undefined") {
            const canvas = new OffscreenCanvas(canvasSize, canvasSize),
                context = canvas.getContext("2d");

            if (!context) {
                return;
            }

            context.font = `400 ${maxSize * double}px ${font}`;
            context.textBaseline = "middle";
            context.textAlign = "center";

            context.fillText(value, fullSize, fullSize);

            image = canvas.transferToImageBitmap();
        } else {
            const canvas = document.createElement("canvas");

            canvas.width = canvasSize;
            canvas.height = canvasSize;

            const context = canvas.getContext("2d");

            if (!context) {
                return;
            }

            context.font = `400 ${maxSize * double}px ${font}`;
            context.textBaseline = "middle";
            context.textAlign = "center";

            context.fillText(value, fullSize, fullSize);

            image = canvas;
        }

        this._emojiShapeDict.set(key, image);

        particle.emojiDataKey = key;
    }
}

```



## Detailed Analysis

**Imports** (4):
- `import {`
- `import type { EmojiParticle } from "./EmojiParticle.js";`
- `import type { IEmojiShape } from "./IEmojiShape.js";`
- `import { drawEmoji } from "./Utils.js";`



## Code Structure

### Classes (1)

- **EmojiDrawer** (line 19)
  ```
  export class EmojiDrawer implements IShapeDrawer<EmojiParticle> {
  ```


## Dependencies

Found 4 import statement(s):

- `import {`
- `import type { EmojiParticle } from "./EmojiParticle.js";`
- `import type { IEmojiShape } from "./IEmojiShape.js";`
- `import { drawEmoji } from "./Utils.js";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.



## Related Files

- [index.ts](./index.ts_docs.md)
- [IEmojiShape.ts](./IEmojiShape.ts_docs.md)
- [EmojiParticle.ts](./EmojiParticle.ts_docs.md)
- [Utils.ts](./Utils.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.315226
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
