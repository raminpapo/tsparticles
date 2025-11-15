# Utils.ts

**Path**: `interactions/external/bounce/src/Utils.ts`
**Size**: 3.6 KB
**Lines**: 137
**Words**: 391
**Characters**: 3,708

## Overview

This is a TypeScript file.

**File Header**:
```
/**
 *
 * @param container -
 * @param position -
 * @param radius -
 * @param area -
 * @param enabledCb -
 */
```

Contains 4 function(s). 

## Source Code

```typescript
import {
    type BaseRange,
    Circle,
    type DivEvent,
    DivType,
    type ICoordinates,
    type Particle,
    Rectangle,
    type SingleOrMultiple,
    Vector,
    calculateBounds,
    circleBounce,
    circleBounceDataFromParticle,
    divModeExecute,
    rectBounce,
} from "@tsparticles/engine";
import type { BounceContainer } from "./Types.js";

const squareExp = 2,
    half = 0.5,
    halfPI = Math.PI * half,
    double = 2,
    toleranceFactor = 10,
    minRadius = 0;

/**
 *
 * @param container -
 * @param position -
 * @param radius -
 * @param area -
 * @param enabledCb -
 */
function processBounce(
    container: BounceContainer,
    position: ICoordinates,
    radius: number,
    area: BaseRange,
    enabledCb: (p: Particle) => boolean,
): void {
    const query = container.particles.quadTree.query(area, enabledCb);

    for (const particle of query) {
        if (area instanceof Circle) {
            circleBounce(circleBounceDataFromParticle(particle), {
                position,
                radius,
                mass: radius ** squareExp * halfPI,
                velocity: Vector.origin,
                factor: Vector.origin,
            });
        } else if (area instanceof Rectangle) {
            rectBounce(particle, calculateBounds(position, radius));
        }
    }
}

/**
 *
 * @param container -
 * @param selector -
 * @param div -
 * @param bounceCb -
 */
function singleSelectorBounce(
    container: BounceContainer,
    selector: string,
    div: DivEvent,
    bounceCb: (position: ICoordinates, radius: number, range: BaseRange) => void,
): void {
    const query = document.querySelectorAll(selector);

    if (!query.length) {
        return;
    }

    query.forEach(item => {
        const elem = item as HTMLElement,
            pxRatio = container.retina.pixelRatio,
            pos = {
                x: (elem.offsetLeft + elem.offsetWidth * half) * pxRatio,
                y: (elem.offsetTop + elem.offsetHeight * half) * pxRatio,
            },
            radius = elem.offsetWidth * half * pxRatio,
            tolerance = toleranceFactor * pxRatio,
            area =
                div.type === DivType.circle
                    ? new Circle(pos.x, pos.y, radius + tolerance)
                    : new Rectangle(
                          elem.offsetLeft * pxRatio - tolerance,
                          elem.offsetTop * pxRatio - tolerance,
                          elem.offsetWidth * pxRatio + tolerance * double,
                          elem.offsetHeight * pxRatio + tolerance * double,
                      );

        bounceCb(pos, radius, area);
    });
}

/**
 *
 * @param container -
 * @param divs -
 * @param bounceMode -
 * @param enabledCb -
 */
export function divBounce(
    container: BounceContainer,
    divs: SingleOrMultiple<DivEvent>,
    bounceMode: string,
    enabledCb: (p: Particle) => boolean,
): void {
    divModeExecute(bounceMode, divs, (selector, div): void =>
        singleSelectorBounce(container, selector, div, (pos, radius, area): void =>
            processBounce(container, pos, radius, area, enabledCb),
        ),
    );
}

/**
 *
 * @param container -
 * @param enabledCb -
 */
export function mouseBounce(container: BounceContainer, enabledCb: (p: Particle) => boolean): void {
    const pxRatio = container.retina.pixelRatio,
        tolerance = toleranceFactor * pxRatio,
        mousePos = container.interactivity.mouse.position,
        radius = container.retina.bounceModeDistance;

    if (!radius || radius < minRadius || !mousePos) {
        return;
    }

    processBounce(container, mousePos, radius, new Circle(mousePos.x, mousePos.y, radius + tolerance), enabledCb);
}

```



## Detailed Analysis

**Imports** (2):
- `import {`
- `import type { BounceContainer } from "./Types.js";`



## Code Structure


### Functions (4)

- **processBounce** (line 34)
  ```
  function processBounce(
  ```
- **singleSelectorBounce** (line 65)
  ```
  function singleSelectorBounce(
  ```
- **divBounce** (line 107)
  ```
  export function divBounce(
  ```
- **mouseBounce** (line 125)
  ```
  export function mouseBounce(container: BounceContainer, enabledCb: (p: Particle) => boolean): void {
  ```


## Dependencies

Found 2 import statement(s):

- `import {`
- `import type { BounceContainer } from "./Types.js";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.

Example function usage:
```typescript
// Using processBounce
import { processBounce } from './Utils';
// Call processBounce(...)
```


## Related Files

- [index.ts](./index.ts_docs.md)
- [Bouncer.ts](./Bouncer.ts_docs.md)
- [Types.ts](./Types.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:40.866224
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
