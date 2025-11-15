# EmittersPlugin.ts

**Path**: `plugins/emitters/src/EmittersPlugin.ts`
**Size**: 4.2 KB
**Lines**: 128
**Words**: 296
**Characters**: 4,253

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
import type { EmitterOptions, IEmitterModeOptions, IEmitterOptions } from "./types.js";
import {
    type IOptions,
    type IPlugin,
    type RecursivePartial,
    executeOnSingleOrMultiple,
    isArray,
    isInArray,
} from "@tsparticles/engine";
import { Emitter } from "./Options/Classes/Emitter.js";
import { EmitterClickMode } from "./Enums/EmitterClickMode.js";
import type { EmitterContainer } from "./EmitterContainer.js";
import { Emitters } from "./Emitters.js";
import type { EmittersEngine } from "./EmittersEngine.js";
import type { IEmitter } from "./Options/Interfaces/IEmitter.js";

/**
 */
export class EmittersPlugin implements IPlugin {
    readonly id;

    private readonly _engine;

    constructor(engine: EmittersEngine) {
        this._engine = engine;
        this.id = "emitters";
    }

    getPlugin(container: EmitterContainer): Promise<Emitters> {
        return Promise.resolve(new Emitters(this._engine, container));
    }

    loadOptions(options: EmitterOptions, source?: RecursivePartial<IEmitterOptions>): void {
        if (!this.needsPlugin(options) && !this.needsPlugin(source)) {
            return;
        }

        if (source?.emitters) {
            options.emitters = executeOnSingleOrMultiple(source.emitters, emitter => {
                const tmp = new Emitter();

                tmp.load(emitter);

                return tmp;
            });
        }

        const interactivityEmitters = source?.interactivity?.modes?.emitters;

        if (interactivityEmitters) {
            if (isArray(interactivityEmitters)) {
                options.interactivity.modes.emitters = {
                    random: {
                        count: 1,
                        enable: true,
                    },
                    value: interactivityEmitters.map(s => {
                        const tmp = new Emitter();

                        tmp.load(s);

                        return tmp;
                    }),
                };
            } else {
                const emitterMode = interactivityEmitters as IEmitterModeOptions;

                if (emitterMode.value !== undefined) {
                    const defaultCount = 1;

                    if (isArray(emitterMode.value)) {
                        options.interactivity.modes.emitters = {
                            random: {
                                count: emitterMode.random.count ?? defaultCount,
                                enable: emitterMode.random.enable ?? false,
                            },
                            value: emitterMode.value.map(s => {
                                const tmp = new Emitter();

                                tmp.load(s);

                                return tmp;
                            }),
                        };
                    } else {
                        const tmp = new Emitter();

                        tmp.load(emitterMode.value);

                        options.interactivity.modes.emitters = {
                            random: {
                                count: emitterMode.random.count ?? defaultCount,
                                enable: emitterMode.random.enable ?? false,
                            },
                            value: tmp,
                        };
                    }
                } else {
                    const emitterOptions = (options.interactivity.modes.emitters = {
                        random: {
                            count: 1,
                            enable: false,
                        },
                        value: new Emitter(),
                    });

                    emitterOptions.value.load(interactivityEmitters as IEmitter);
                }
            }
        }
    }

    needsPlugin(options?: RecursivePartial<IOptions & IEmitterOptions>): boolean {
        if (!options) {
            return false;
        }

        const emitters = options.emitters;

        return (
            (isArray(emitters) && !!emitters.length) ||
            emitters !== undefined ||
            (!!options.interactivity?.events?.onClick?.mode &&
                isInArray(EmitterClickMode.emitter, options.interactivity.events.onClick.mode))
        );
    }
}

```



## Detailed Analysis

**Imports** (8):
- `import type { EmitterOptions, IEmitterModeOptions, IEmitterOptions } from "./types.js";`
- `import {`
- `import { Emitter } from "./Options/Classes/Emitter.js";`
- `import { EmitterClickMode } from "./Enums/EmitterClickMode.js";`
- `import type { EmitterContainer } from "./EmitterContainer.js";`
- `import { Emitters } from "./Emitters.js";`
- `import type { EmittersEngine } from "./EmittersEngine.js";`
- `import type { IEmitter } from "./Options/Interfaces/IEmitter.js";`



## Code Structure

### Classes (1)

- **EmittersPlugin** (line 19)
  ```
  export class EmittersPlugin implements IPlugin {
  ```


## Dependencies

Found 8 import statement(s):

- `import type { EmitterOptions, IEmitterModeOptions, IEmitterOptions } from "./types.js";`
- `import {`
- `import { Emitter } from "./Options/Classes/Emitter.js";`
- `import { EmitterClickMode } from "./Enums/EmitterClickMode.js";`
- `import type { EmitterContainer } from "./EmitterContainer.js";`
- `import { Emitters } from "./Emitters.js";`
- `import type { EmittersEngine } from "./EmittersEngine.js";`
- `import type { IEmitter } from "./Options/Interfaces/IEmitter.js";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.



## Related Files

- [EmittersEngine.ts](./EmittersEngine.ts_docs.md)
- [types.ts](./types.ts_docs.md)
- [index.ts](./index.ts_docs.md)
- [IEmitterShape.ts](./IEmitterShape.ts_docs.md)
- [EmitterShapeBase.ts](./EmitterShapeBase.ts_docs.md)
- [IEmitterShapeGenerator.ts](./IEmitterShapeGenerator.ts_docs.md)
- [IRandomPositionData.ts](./IRandomPositionData.ts_docs.md)
- [ShapeManager.ts](./ShapeManager.ts_docs.md)
- [EmitterInstance.ts](./EmitterInstance.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.174226
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
