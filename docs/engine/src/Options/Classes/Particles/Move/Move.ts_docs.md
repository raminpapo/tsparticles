# Move.ts

**Path**: `engine/src/Options/Classes/Particles/Move/Move.ts`
**Size**: 4.1 KB
**Lines**: 144
**Words**: 383
**Characters**: 4,152

## Overview

This is a TypeScript file.

**File Header**:
```
/**
 * [[include:Options/Particles/Move.md]]
 */
```

Contains 1 class(es). 

## Source Code

```typescript
import { MoveDirection, type MoveDirectionAlt } from "../../../../Enums/Directions/MoveDirection.js";
import { isNull, isNumber, isObject } from "../../../../Utils/TypeUtils.js";
import type { IDistance } from "../../../../Core/Interfaces/IDistance.js";
import type { IMove } from "../../../Interfaces/Particles/Move/IMove.js";
import type { IOptionLoader } from "../../../Interfaces/IOptionLoader.js";
import { MoveAngle } from "./MoveAngle.js";
import { MoveAttract } from "./MoveAttract.js";
import { MoveCenter } from "./MoveCenter.js";
import { MoveGravity } from "./MoveGravity.js";
import { MovePath } from "./Path/MovePath.js";
import { MoveTrail } from "./MoveTrail.js";
import { OutModes } from "./OutModes.js";
import type { RangeValue } from "../../../../Types/RangeValue.js";
import type { RecursivePartial } from "../../../../Types/RecursivePartial.js";
import { Spin } from "./Spin.js";
import { setRangeValue } from "../../../../Utils/NumberUtils.js";

/**
 * [[include:Options/Particles/Move.md]]
 */
export class Move implements IMove, IOptionLoader<IMove> {
    readonly angle;
    readonly attract;
    readonly center: MoveCenter;
    decay: RangeValue;
    direction: MoveDirection | keyof typeof MoveDirection | MoveDirectionAlt | number;
    distance: Partial<IDistance>;
    drift: RangeValue;
    enable;
    readonly gravity;
    readonly outModes: OutModes;
    readonly path;
    random;
    size;
    speed: RangeValue;
    readonly spin;
    straight;
    readonly trail;
    vibrate;
    warp;

    constructor() {
        this.angle = new MoveAngle();
        this.attract = new MoveAttract();
        this.center = new MoveCenter();
        this.decay = 0;
        this.distance = {};
        this.direction = MoveDirection.none;
        this.drift = 0;
        this.enable = false;
        this.gravity = new MoveGravity();
        this.path = new MovePath();
        this.outModes = new OutModes();
        this.random = false;
        this.size = false;
        this.speed = 2;
        this.spin = new Spin();
        this.straight = false;
        this.trail = new MoveTrail();
        this.vibrate = false;
        this.warp = false;
    }

    load(data?: RecursivePartial<IMove>): void {
        if (isNull(data)) {
            return;
        }

        this.angle.load(isNumber(data.angle) ? { value: data.angle } : data.angle);
        this.attract.load(data.attract);

        this.center.load(data.center);

        if (data.decay !== undefined) {
            this.decay = setRangeValue(data.decay);
        }

        if (data.direction !== undefined) {
            this.direction = data.direction;
        }

        if (data.distance !== undefined) {
            this.distance = isNumber(data.distance)
                ? {
                      horizontal: data.distance,
                      vertical: data.distance,
                  }
                : { ...data.distance };
        }

        if (data.drift !== undefined) {
            this.drift = setRangeValue(data.drift);
        }

        if (data.enable !== undefined) {
            this.enable = data.enable;
        }

        this.gravity.load(data.gravity);

        const outModes = data.outModes;

        if (outModes !== undefined) {
            if (isObject(outModes)) {
                this.outModes.load(outModes);
            } else {
                this.outModes.load({
                    default: outModes,
                });
            }
        }

        this.path.load(data.path);

        if (data.random !== undefined) {
            this.random = data.random;
        }

        if (data.size !== undefined) {
            this.size = data.size;
        }

        if (data.speed !== undefined) {
            this.speed = setRangeValue(data.speed);
        }

        this.spin.load(data.spin);

        if (data.straight !== undefined) {
            this.straight = data.straight;
        }

        this.trail.load(data.trail);

        if (data.vibrate !== undefined) {
            this.vibrate = data.vibrate;
        }

        if (data.warp !== undefined) {
            this.warp = data.warp;
        }
    }
}

```



## Detailed Analysis

**Imports** (16):
- `import { MoveDirection, type MoveDirectionAlt } from "../../../../Enums/Directions/MoveDirection.js";`
- `import { isNull, isNumber, isObject } from "../../../../Utils/TypeUtils.js";`
- `import type { IDistance } from "../../../../Core/Interfaces/IDistance.js";`
- `import type { IMove } from "../../../Interfaces/Particles/Move/IMove.js";`
- `import type { IOptionLoader } from "../../../Interfaces/IOptionLoader.js";`
- `import { MoveAngle } from "./MoveAngle.js";`
- `import { MoveAttract } from "./MoveAttract.js";`
- `import { MoveCenter } from "./MoveCenter.js";`
- `import { MoveGravity } from "./MoveGravity.js";`
- `import { MovePath } from "./Path/MovePath.js";`
- `import { MoveTrail } from "./MoveTrail.js";`
- `import { OutModes } from "./OutModes.js";`
- `import type { RangeValue } from "../../../../Types/RangeValue.js";`
- `import type { RecursivePartial } from "../../../../Types/RecursivePartial.js";`
- `import { Spin } from "./Spin.js";`
- `import { setRangeValue } from "../../../../Utils/NumberUtils.js";`



## Code Structure

### Classes (1)

- **Move** (line 21)
  ```
  export class Move implements IMove, IOptionLoader<IMove> {
  ```


## Dependencies

Found 16 import statement(s):

- `import { MoveDirection, type MoveDirectionAlt } from "../../../../Enums/Directions/MoveDirection.js";`
- `import { isNull, isNumber, isObject } from "../../../../Utils/TypeUtils.js";`
- `import type { IDistance } from "../../../../Core/Interfaces/IDistance.js";`
- `import type { IMove } from "../../../Interfaces/Particles/Move/IMove.js";`
- `import type { IOptionLoader } from "../../../Interfaces/IOptionLoader.js";`
- `import { MoveAngle } from "./MoveAngle.js";`
- `import { MoveAttract } from "./MoveAttract.js";`
- `import { MoveCenter } from "./MoveCenter.js";`
- `import { MoveGravity } from "./MoveGravity.js";`
- `import { MovePath } from "./Path/MovePath.js";`
- `import { MoveTrail } from "./MoveTrail.js";`
- `import { OutModes } from "./OutModes.js";`
- `import type { RangeValue } from "../../../../Types/RangeValue.js";`
- `import type { RecursivePartial } from "../../../../Types/RecursivePartial.js";`
- `import { Spin } from "./Spin.js";`
- `import { setRangeValue } from "../../../../Utils/NumberUtils.js";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.



## Related Files

- [OutModes.ts](./OutModes.ts_docs.md)
- [MoveGravity.ts](./MoveGravity.ts_docs.md)
- [Spin.ts](./Spin.ts_docs.md)
- [MoveCenter.ts](./MoveCenter.ts_docs.md)
- [MoveAngle.ts](./MoveAngle.ts_docs.md)
- [MoveTrailFill.ts](./MoveTrailFill.ts_docs.md)
- [MoveTrail.ts](./MoveTrail.ts_docs.md)
- [MoveAttract.ts](./MoveAttract.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:40.807224
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
