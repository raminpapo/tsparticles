# index.ts

**Path**: `bundles/full/src/index.ts`
**Size**: 2.0 KB
**Lines**: 47
**Words**: 214
**Characters**: 2,066

## Overview

This is a TypeScript file.

**File Header**:
```
/**
 * Loads the full bundle with all plugins needed for running the tsParticles package.
 * This function must be called to make tsParticles work.
 * This function is not mandatory, the plugins can be loaded manually, or using other plugin bundles.
 * If this function is not called, the tsparticles package/dependency can be safely removed.
 * This function is called automatically using CDN bundle files.
 * @param engine - the engine to use for loading all plugins
 * @param refresh -
 */
```

Contains 1 function(s). 

## Source Code

```typescript
import { type Engine } from "@tsparticles/engine";
import { loadAbsorbersPlugin } from "@tsparticles/plugin-absorbers";
import { loadDestroyUpdater } from "@tsparticles/updater-destroy";
import { loadEmittersPlugin } from "@tsparticles/plugin-emitters";
import { loadEmittersShapeCircle } from "@tsparticles/plugin-emitters-shape-circle";
import { loadEmittersShapeSquare } from "@tsparticles/plugin-emitters-shape-square";
import { loadExternalTrailInteraction } from "@tsparticles/interaction-external-trail";
import { loadRollUpdater } from "@tsparticles/updater-roll";
import { loadSlim } from "@tsparticles/slim";
import { loadTextShape } from "@tsparticles/shape-text";
import { loadTiltUpdater } from "@tsparticles/updater-tilt";
import { loadTwinkleUpdater } from "@tsparticles/updater-twinkle";
import { loadWobbleUpdater } from "@tsparticles/updater-wobble";

declare const __VERSION__: string;

/**
 * Loads the full bundle with all plugins needed for running the tsParticles package.
 * This function must be called to make tsParticles work.
 * This function is not mandatory, the plugins can be loaded manually, or using other plugin bundles.
 * If this function is not called, the tsparticles package/dependency can be safely removed.
 * This function is called automatically using CDN bundle files.
 * @param engine - the engine to use for loading all plugins
 * @param refresh -
 */
export async function loadFull(engine: Engine, refresh = true): Promise<void> {
    engine.checkVersion(__VERSION__);

    await loadDestroyUpdater(engine, false);
    await loadRollUpdater(engine, false);
    await loadTiltUpdater(engine, false);
    await loadTwinkleUpdater(engine, false);
    await loadWobbleUpdater(engine, false);

    await loadTextShape(engine, false);

    await loadExternalTrailInteraction(engine, false);

    await loadAbsorbersPlugin(engine, false);
    await loadEmittersPlugin(engine, false);

    await loadEmittersShapeCircle(engine, false);
    await loadEmittersShapeSquare(engine, false);

    await loadSlim(engine, refresh);
}

```



## Detailed Analysis

**Imports** (13):
- `import { type Engine } from "@tsparticles/engine";`
- `import { loadAbsorbersPlugin } from "@tsparticles/plugin-absorbers";`
- `import { loadDestroyUpdater } from "@tsparticles/updater-destroy";`
- `import { loadEmittersPlugin } from "@tsparticles/plugin-emitters";`
- `import { loadEmittersShapeCircle } from "@tsparticles/plugin-emitters-shape-circle";`
- `import { loadEmittersShapeSquare } from "@tsparticles/plugin-emitters-shape-square";`
- `import { loadExternalTrailInteraction } from "@tsparticles/interaction-external-trail";`
- `import { loadRollUpdater } from "@tsparticles/updater-roll";`
- `import { loadSlim } from "@tsparticles/slim";`
- `import { loadTextShape } from "@tsparticles/shape-text";`
- `import { loadTiltUpdater } from "@tsparticles/updater-tilt";`
- `import { loadTwinkleUpdater } from "@tsparticles/updater-twinkle";`
- `import { loadWobbleUpdater } from "@tsparticles/updater-wobble";`



## Code Structure


### Functions (1)

- **loadFull** (line 26)
  ```
  export async function loadFull(engine: Engine, refresh = true): Promise<void> {
  ```


## Dependencies

Found 13 import statement(s):

- `import { type Engine } from "@tsparticles/engine";`
- `import { loadAbsorbersPlugin } from "@tsparticles/plugin-absorbers";`
- `import { loadDestroyUpdater } from "@tsparticles/updater-destroy";`
- `import { loadEmittersPlugin } from "@tsparticles/plugin-emitters";`
- `import { loadEmittersShapeCircle } from "@tsparticles/plugin-emitters-shape-circle";`
- `import { loadEmittersShapeSquare } from "@tsparticles/plugin-emitters-shape-square";`
- `import { loadExternalTrailInteraction } from "@tsparticles/interaction-external-trail";`
- `import { loadRollUpdater } from "@tsparticles/updater-roll";`
- `import { loadSlim } from "@tsparticles/slim";`
- `import { loadTextShape } from "@tsparticles/shape-text";`
- `import { loadTiltUpdater } from "@tsparticles/updater-tilt";`
- `import { loadTwinkleUpdater } from "@tsparticles/updater-twinkle";`
- `import { loadWobbleUpdater } from "@tsparticles/updater-wobble";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.

Example function usage:
```typescript
// Using loadFull
import { loadFull } from './index';
// Call loadFull(...)
```


## Related Files

- [bundle.ts](./bundle.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:40.223221
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
