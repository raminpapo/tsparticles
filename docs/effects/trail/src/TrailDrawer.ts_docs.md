# TrailDrawer.ts

**Path**: `effects/trail/src/TrailDrawer.ts`
**Size**: 5.0 KB
**Lines**: 174
**Words**: 423
**Characters**: 5,116

## Overview

This is a TypeScript file.

Contains 1 class(es). Defines 2 interface(s). 

## Source Code

```typescript
import {
    type Container,
    type ICoordinates,
    type IEffectDrawer,
    type IShapeDrawData,
    type IShapeValues,
    type Particle,
    type RangeValue,
    defaultAlpha,
    double,
    getRangeValue,
    half,
    none,
    originPoint,
} from "@tsparticles/engine";

const minTrailLength = 2,
    trailLengthOffset = 1,
    minWidth = -1,
    defaultLength = 10;

interface TrailStep {
    color: string | CanvasGradient | CanvasPattern;
    position: ICoordinates;
    transformData?: {
        a: number;
        b: number;
        c: number;
        d: number;
    };
}

type TrailParticle = Particle & {
    trail?: TrailStep[];
    trailFade?: boolean;
    trailLength?: number;
    trailMaxWidth?: number;
    trailMinWidth?: number;
    trailTransform?: boolean;
};

interface ITrailData extends IShapeValues {
    fade: boolean;
    length: RangeValue;
    maxWidth: RangeValue;
    minWidth: RangeValue;
    transform: boolean;
}

const defaultTransform = {
    a: 1,
    b: 0,
    c: 0,
    d: 1,
};

export class TrailDrawer implements IEffectDrawer<TrailParticle> {
    draw(data: IShapeDrawData<TrailParticle>): void {
        const { context, radius, particle, transformData } = data,
            diameter = radius * double,
            pxRatio = particle.container.retina.pixelRatio,
            currentPos = particle.getPosition(),
            trail = particle.trail;

        if (!trail || !particle.trailLength) {
            return;
        }

        const pathLength = particle.trailLength + radius;

        trail.push({
            color: context.fillStyle ?? context.strokeStyle,
            position: {
                x: currentPos.x,
                y: currentPos.y,
            },
            transformData: { ...data.transformData },
        });

        if (trail.length < minTrailLength) {
            return;
        }

        while (trail.length > pathLength) {
            trail.shift();
        }

        const trailLength = Math.min(trail.length, pathLength),
            canvasSize = {
                width: particle.container.canvas.size.width + diameter,
                height: particle.container.canvas.size.height + diameter,
            };

        let lastPos = trail[trailLength - trailLengthOffset].position;

        for (let i = trailLength; i > none; i--) {
            const step = trail[i - trailLengthOffset],
                position = step.position,
                stepTransformData = particle.trailTransform
                    ? (step.transformData ?? defaultTransform)
                    : defaultTransform;

            context.setTransform(
                stepTransformData.a,
                stepTransformData.b,
                stepTransformData.c,
                stepTransformData.d,
                position.x,
                position.y,
            );

            context.beginPath();
            context.moveTo(lastPos.x - position.x, lastPos.y - position.y);

            const warp = {
                x: (lastPos.x + canvasSize.width) % canvasSize.width,
                y: (lastPos.y + canvasSize.height) % canvasSize.height,
            };

            if (
                Math.abs(lastPos.x - position.x) > canvasSize.width * half ||
                Math.abs(lastPos.y - position.y) > canvasSize.height * half
            ) {
                lastPos = position;

                continue;
            }

            context.lineTo(
                Math.abs(lastPos.x - position.x) > canvasSize.width * half ? warp.x : originPoint.x,
                Math.abs(lastPos.y - position.y) > canvasSize.height * half ? warp.y : originPoint.y,
            );

            const width = Math.max((i / trailLength) * diameter, pxRatio, particle.trailMinWidth ?? minWidth),
                oldAlpha = context.globalAlpha;

            context.globalAlpha = particle.trailFade ? i / trailLength : defaultAlpha;

            context.lineWidth = particle.trailMaxWidth ? Math.min(width, particle.trailMaxWidth) : width;
            context.strokeStyle = step.color;
            context.stroke();

            context.globalAlpha = oldAlpha;

            lastPos = position;
        }

        context.setTransform(
            transformData.a,
            transformData.b,
            transformData.c,
            transformData.d,
            currentPos.x,
            currentPos.y,
        );
    }

    particleInit(container: Container, particle: TrailParticle): void {
        particle.trail = [];

        const effectData = particle.effectData as ITrailData | undefined;

        particle.trailFade = effectData?.fade ?? true;
        particle.trailLength = getRangeValue(effectData?.length ?? defaultLength) * container.retina.pixelRatio;
        particle.trailMaxWidth = effectData?.maxWidth
            ? getRangeValue(effectData.maxWidth) * container.retina.pixelRatio
            : undefined;
        particle.trailMinWidth = effectData?.minWidth
            ? getRangeValue(effectData.minWidth) * container.retina.pixelRatio
            : undefined;
        particle.trailTransform = effectData?.transform ?? false;
    }
}

```



## Detailed Analysis

**Imports** (1):
- `import {`



## Code Structure

### Classes (1)

- **TrailDrawer** (line 57)
  ```
  export class TrailDrawer implements IEffectDrawer<TrailParticle> {
  ```

### Interfaces (2)

- **TrailStep** (line 22)
  ```
  interface TrailStep {
  ```
- **ITrailData** (line 42)
  ```
  interface ITrailData extends IShapeValues {
  ```


## Dependencies

Found 1 import statement(s):

- `import {`


## Usage Examples

Usage examples depend on the specific exports and API of this file.



## Related Files

- [index.ts](./index.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:40.766224
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
