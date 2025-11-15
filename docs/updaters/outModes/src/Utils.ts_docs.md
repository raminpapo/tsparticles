# Utils.ts

**Path**: `updaters/outModes/src/Utils.ts`
**Size**: 3.4 KB
**Lines**: 106
**Words**: 342
**Characters**: 3,477

## Overview

This is a TypeScript file.

**File Header**:
```
/**
 * @param data -
 */
```

Contains 2 function(s). 

## Source Code

```typescript
import { OutMode, OutModeDirection, getRangeValue } from "@tsparticles/engine";
import type { IBounceData } from "./IBounceData.js";

const minVelocity = 0,
    boundsMin = 0;

/**
 * @param data -
 */
export function bounceHorizontal(data: IBounceData): void {
    if (
        (data.outMode !== OutMode.bounce && data.outMode !== OutMode.split) ||
        (data.direction !== OutModeDirection.left && data.direction !== OutModeDirection.right)
    ) {
        return;
    }

    if (data.bounds.right < boundsMin && data.direction === OutModeDirection.left) {
        data.particle.position.x = data.size + data.offset.x;
    } else if (data.bounds.left > data.canvasSize.width && data.direction === OutModeDirection.right) {
        data.particle.position.x = data.canvasSize.width - data.size - data.offset.x;
    }

    const velocity = data.particle.velocity.x;
    let bounced = false;

    if (
        (data.direction === OutModeDirection.right &&
            data.bounds.right >= data.canvasSize.width &&
            velocity > minVelocity) ||
        (data.direction === OutModeDirection.left && data.bounds.left <= boundsMin && velocity < minVelocity)
    ) {
        const newVelocity = getRangeValue(data.particle.options.bounce.horizontal.value);

        data.particle.velocity.x *= -newVelocity;

        bounced = true;
    }

    if (!bounced) {
        return;
    }

    const minPos = data.offset.x + data.size;

    if (data.bounds.right >= data.canvasSize.width && data.direction === OutModeDirection.right) {
        data.particle.position.x = data.canvasSize.width - minPos;
    } else if (data.bounds.left <= boundsMin && data.direction === OutModeDirection.left) {
        data.particle.position.x = minPos;
    }

    if (data.outMode === OutMode.split) {
        data.particle.destroy();
    }
}

/**
 * @param data -
 */
export function bounceVertical(data: IBounceData): void {
    if (
        (data.outMode !== OutMode.bounce && data.outMode !== OutMode.split) ||
        (data.direction !== OutModeDirection.bottom && data.direction !== OutModeDirection.top)
    ) {
        return;
    }

    if (data.bounds.bottom < boundsMin && data.direction === OutModeDirection.top) {
        data.particle.position.y = data.size + data.offset.y;
    } else if (data.bounds.top > data.canvasSize.height && data.direction === OutModeDirection.bottom) {
        data.particle.position.y = data.canvasSize.height - data.size - data.offset.y;
    }

    const velocity = data.particle.velocity.y;
    let bounced = false;

    if (
        (data.direction === OutModeDirection.bottom &&
            data.bounds.bottom >= data.canvasSize.height &&
            velocity > minVelocity) ||
        (data.direction === OutModeDirection.top && data.bounds.top <= boundsMin && velocity < minVelocity)
    ) {
        const newVelocity = getRangeValue(data.particle.options.bounce.vertical.value);

        data.particle.velocity.y *= -newVelocity;

        bounced = true;
    }

    if (!bounced) {
        return;
    }

    const minPos = data.offset.y + data.size;

    if (data.bounds.bottom >= data.canvasSize.height && data.direction === OutModeDirection.bottom) {
        data.particle.position.y = data.canvasSize.height - minPos;
    } else if (data.bounds.top <= boundsMin && data.direction === OutModeDirection.top) {
        data.particle.position.y = minPos;
    }

    if (data.outMode === OutMode.split) {
        data.particle.destroy();
    }
}

```



## Detailed Analysis

**Imports** (2):
- `import { OutMode, OutModeDirection, getRangeValue } from "@tsparticles/engine";`
- `import type { IBounceData } from "./IBounceData.js";`



## Code Structure


### Functions (2)

- **bounceHorizontal** (line 10)
  ```
  export function bounceHorizontal(data: IBounceData): void {
  ```
- **bounceVertical** (line 60)
  ```
  export function bounceVertical(data: IBounceData): void {
  ```


## Dependencies

Found 2 import statement(s):

- `import { OutMode, OutModeDirection, getRangeValue } from "@tsparticles/engine";`
- `import type { IBounceData } from "./IBounceData.js";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.

Example function usage:
```typescript
// Using bounceHorizontal
import { bounceHorizontal } from './Utils';
// Call bounceHorizontal(...)
```


## Related Files

- [OutOfCanvasUpdater.ts](./OutOfCanvasUpdater.ts_docs.md)
- [BounceOutMode.ts](./BounceOutMode.ts_docs.md)
- [OutOutMode.ts](./OutOutMode.ts_docs.md)
- [index.ts](./index.ts_docs.md)
- [DestroyOutMode.ts](./DestroyOutMode.ts_docs.md)
- [IBounceData.ts](./IBounceData.ts_docs.md)
- [IOutModeManager.ts](./IOutModeManager.ts_docs.md)
- [NoneOutMode.ts](./NoneOutMode.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.431227
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
