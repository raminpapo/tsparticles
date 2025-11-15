# Absorbers.ts

**Path**: `plugins/absorbers/src/Absorbers.ts`
**Size**: 3.6 KB
**Lines**: 119
**Words**: 298
**Characters**: 3,718

## Overview

This is a TypeScript file.

**File Header**:
```
/**
 */
```

Contains 1 class(es). 

## Source Code

```typescript
import {
    type Engine,
    type IContainerPlugin,
    type ICoordinates,
    type Particle,
    type RecursivePartial,
    type SingleOrMultiple,
    executeOnSingleOrMultiple,
    isNumber,
    itemFromSingleOrMultiple,
} from "@tsparticles/engine";
import type { Absorber } from "./Options/Classes/Absorber.js";
import { AbsorberClickMode } from "./Enums/AbsorberClickMode.js";
import type { AbsorberContainer } from "./AbsorberContainer.js";
import { AbsorberInstance } from "./AbsorberInstance.js";
import type { IAbsorber } from "./Options/Interfaces/IAbsorber.js";

const defaultIndex = 0;

/**
 */
export class Absorbers implements IContainerPlugin {
    absorbers: SingleOrMultiple<Absorber>;
    array: AbsorberInstance[];
    interactivityAbsorbers: SingleOrMultiple<Absorber>;

    private readonly _container;
    private readonly _engine;

    constructor(container: AbsorberContainer, engine: Engine) {
        this._container = container;
        this._engine = engine;
        this.array = [];
        this.absorbers = [];
        this.interactivityAbsorbers = [];

        container.getAbsorber = (idxOrName?: number | string): AbsorberInstance | undefined =>
            idxOrName === undefined || isNumber(idxOrName)
                ? this.array[idxOrName ?? defaultIndex]
                : this.array.find(t => t.name === idxOrName);

        container.addAbsorber = async (
            options: RecursivePartial<IAbsorber>,
            position?: ICoordinates,
        ): Promise<AbsorberInstance> => this.addAbsorber(options, position);
    }

    async addAbsorber(options: RecursivePartial<IAbsorber>, position?: ICoordinates): Promise<AbsorberInstance> {
        const absorber = new AbsorberInstance(this, this._container, this._engine, options, position);

        this.array.push(absorber);

        return Promise.resolve(absorber);
    }

    draw(context: CanvasRenderingContext2D): void {
        for (const absorber of this.array) {
            absorber.draw(context);
        }
    }

    handleClickMode(mode: string): void {
        const absorberOptions = this.absorbers,
            modeAbsorbers = this.interactivityAbsorbers;

        if (mode === (AbsorberClickMode.absorber as string)) {
            const absorbersModeOptions = itemFromSingleOrMultiple(modeAbsorbers),
                absorbersOptions = absorbersModeOptions ?? itemFromSingleOrMultiple(absorberOptions),
                aPosition = this._container.interactivity.mouse.clickPosition;

            void this.addAbsorber(absorbersOptions, aPosition);
        }
    }

    async init(): Promise<void> {
        this.absorbers = this._container.actualOptions.absorbers;
        this.interactivityAbsorbers = this._container.actualOptions.interactivity.modes.absorbers;

        const promises = executeOnSingleOrMultiple(this.absorbers, async (absorber): Promise<void> => {
            await this.addAbsorber(absorber);
        });

        if (promises instanceof Array) {
            await Promise.all(promises);
        } else {
            await promises;
        }
    }

    particleUpdate(particle: Particle): void {
        for (const absorber of this.array) {
            absorber.attract(particle);

            if (particle.destroyed) {
                break;
            }
        }
    }

    removeAbsorber(absorber: AbsorberInstance): void {
        const index = this.array.indexOf(absorber),
            deleteCount = 1;

        if (index >= defaultIndex) {
            this.array.splice(index, deleteCount);
        }
    }

    resize(): void {
        for (const absorber of this.array) {
            absorber.resize();
        }
    }

    stop(): void {
        this.array = [];
    }
}

```



## Detailed Analysis

**Imports** (6):
- `import {`
- `import type { Absorber } from "./Options/Classes/Absorber.js";`
- `import { AbsorberClickMode } from "./Enums/AbsorberClickMode.js";`
- `import type { AbsorberContainer } from "./AbsorberContainer.js";`
- `import { AbsorberInstance } from "./AbsorberInstance.js";`
- `import type { IAbsorber } from "./Options/Interfaces/IAbsorber.js";`



## Code Structure

### Classes (1)

- **Absorbers** (line 22)
  ```
  export class Absorbers implements IContainerPlugin {
  ```


## Dependencies

Found 6 import statement(s):

- `import {`
- `import type { Absorber } from "./Options/Classes/Absorber.js";`
- `import { AbsorberClickMode } from "./Enums/AbsorberClickMode.js";`
- `import type { AbsorberContainer } from "./AbsorberContainer.js";`
- `import { AbsorberInstance } from "./AbsorberInstance.js";`
- `import type { IAbsorber } from "./Options/Interfaces/IAbsorber.js";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.



## Related Files

- [types.ts](./types.ts_docs.md)
- [AbsorbersPlugin.ts](./AbsorbersPlugin.ts_docs.md)
- [index.ts](./index.ts_docs.md)
- [AbsorberInstance.ts](./AbsorberInstance.ts_docs.md)
- [AbsorberContainer.ts](./AbsorberContainer.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.070225
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
