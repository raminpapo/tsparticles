# IMove.ts

**Path**: `engine/src/Options/Interfaces/Particles/Move/IMove.ts`
**Size**: 2.9 KB
**Lines**: 113
**Words**: 390
**Characters**: 2,975

## Overview

This is a TypeScript file.

**File Header**:
```
/**
 * [[include:Options/Particles/Move.md]]
 */
```

Defines 1 interface(s). 

## Source Code

```typescript
import type { MoveDirection, MoveDirectionAlt } from "../../../../Enums/Directions/MoveDirection.js";
import type { IDistance } from "../../../../Core/Interfaces/IDistance.js";
import type { IMoveAngle } from "./IMoveAngle.js";
import type { IMoveAttract } from "./IMoveAttract.js";
import type { IMoveCenter } from "./IMoveCenter.js";
import type { IMoveGravity } from "./IMoveGravity.js";
import type { IMovePath } from "./Path/IMovePath.js";
import type { IMoveTrail } from "./IMoveTrail.js";
import type { IOutModes } from "./IOutModes.js";
import type { ISpin } from "./ISpin.js";
import type { OutMode } from "../../../../Enums/Modes/OutMode.js";
import type { RangeValue } from "../../../../Types/RangeValue.js";

/**
 * [[include:Options/Particles/Move.md]]
 */
export interface IMove {
    /**
     * The angle value of the particles moving direction, in degrees.
     */
    angle: number | IMoveAngle;

    /**
     * The attract options for the particles.
     */
    attract: IMoveAttract;

    /**
     * The center of the particles moving direction. Used when the direction is {@link MoveDirection.inside} or {@link MoveDirection.outside}, or when {@link spin} is enabled.
     */
    center: IMoveCenter;

    /**
     * The particles movement decay speed.
     */
    decay: RangeValue;

    /**
     * The particles movement direction, if using a number, it refers to the angle, in degrees.
     */
    direction: MoveDirection | keyof typeof MoveDirection | MoveDirectionAlt | number;

    /**
     * The particles movement distance.
     */
    distance: number | Partial<IDistance>;

    /**
     * The particles movement drift value.
     */
    drift: RangeValue;

    /**
     * The particles movement enable status.
     */
    enable: boolean;

    /**
     * The particles movement gravity options.
     */
    gravity: IMoveGravity;

    /**
     * The particles out modes when leaving canvas bounds.
     */
    outModes: IOutModes | OutMode | keyof typeof OutMode;

    /**
     * The particles path options.
     */
    path: IMovePath;

    /**
     * Sets if the {@link speed} will be randomized or not, maximum value is {@link speed}.
     */
    random: boolean;

    /**
     * Sets if the particle speed will change based on the particle size, so bigger particles will move faster.
     */
    size: boolean;

    /**
     * The particles movement speed.
     */
    speed: RangeValue;

    /**
     * The particles movement spin options.
     */
    spin: ISpin;

    /**
     * Sets if the particles direction will be randomized or not, if `true` the value won't be randomized.
     */
    straight: boolean;

    /**
     * The particles trail options.
     */
    trail: IMoveTrail;

    /**
     * Sets if the particles will vibrate or not.
     */
    vibrate: boolean;

    /**
     * Sets if the particle will respawn in the same coordinates on the other side of the canvas, or it will be randomized.
     */
    warp: boolean;
}

```



## Detailed Analysis

**Imports** (12):
- `import type { MoveDirection, MoveDirectionAlt } from "../../../../Enums/Directions/MoveDirection.js";`
- `import type { IDistance } from "../../../../Core/Interfaces/IDistance.js";`
- `import type { IMoveAngle } from "./IMoveAngle.js";`
- `import type { IMoveAttract } from "./IMoveAttract.js";`
- `import type { IMoveCenter } from "./IMoveCenter.js";`
- `import type { IMoveGravity } from "./IMoveGravity.js";`
- `import type { IMovePath } from "./Path/IMovePath.js";`
- `import type { IMoveTrail } from "./IMoveTrail.js";`
- `import type { IOutModes } from "./IOutModes.js";`
- `import type { ISpin } from "./ISpin.js";`
- `import type { OutMode } from "../../../../Enums/Modes/OutMode.js";`
- `import type { RangeValue } from "../../../../Types/RangeValue.js";`



## Code Structure


### Interfaces (1)

- **IMove** (line 17)
  ```
  export interface IMove {
  ```


## Dependencies

Found 12 import statement(s):

- `import type { MoveDirection, MoveDirectionAlt } from "../../../../Enums/Directions/MoveDirection.js";`
- `import type { IDistance } from "../../../../Core/Interfaces/IDistance.js";`
- `import type { IMoveAngle } from "./IMoveAngle.js";`
- `import type { IMoveAttract } from "./IMoveAttract.js";`
- `import type { IMoveCenter } from "./IMoveCenter.js";`
- `import type { IMoveGravity } from "./IMoveGravity.js";`
- `import type { IMovePath } from "./Path/IMovePath.js";`
- `import type { IMoveTrail } from "./IMoveTrail.js";`
- `import type { IOutModes } from "./IOutModes.js";`
- `import type { ISpin } from "./ISpin.js";`
- `import type { OutMode } from "../../../../Enums/Modes/OutMode.js";`
- `import type { RangeValue } from "../../../../Types/RangeValue.js";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.



## Related Files

- [IMoveTrailFill.ts](./IMoveTrailFill.ts_docs.md)
- [IMoveCenter.ts](./IMoveCenter.ts_docs.md)
- [ISpin.ts](./ISpin.ts_docs.md)
- [IMoveGravity.ts](./IMoveGravity.ts_docs.md)
- [IOutModes.ts](./IOutModes.ts_docs.md)
- [IMoveAngle.ts](./IMoveAngle.ts_docs.md)
- [IMoveTrail.ts](./IMoveTrail.ts_docs.md)
- [IMoveAttract.ts](./IMoveAttract.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:40.833224
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
