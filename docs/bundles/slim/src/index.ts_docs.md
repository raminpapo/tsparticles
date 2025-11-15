# index.ts

**Path**: `bundles/slim/src/index.ts`
**Size**: 3.8 KB
**Lines**: 74
**Words**: 333
**Characters**: 3,886

## Overview

This is a TypeScript file.

**File Header**:
```
/**
 * Loads the slime bundle with all plugins needed for running the tsParticles Slim package.
 * This function must be called to make tsParticles Slim work.
 * This function is not mandatory, the plugins can be loaded manually, or using other plugin bundles.
 * If this function is not called, the \@tsparticles/slim package/dependency can be safely removed.
 * This function is called automatically using CDN bundle files.
 * @param engine - the engine to use for loading all plugins
 * @param refresh -
 */
```

Contains 1 function(s). 

## Source Code

```typescript
import { type Engine } from "@tsparticles/engine";
import { loadBasic } from "@tsparticles/basic";
import { loadEasingQuadPlugin } from "@tsparticles/plugin-easing-quad";
import { loadEmojiShape } from "@tsparticles/shape-emoji";
import { loadExternalAttractInteraction } from "@tsparticles/interaction-external-attract";
import { loadExternalBounceInteraction } from "@tsparticles/interaction-external-bounce";
import { loadExternalBubbleInteraction } from "@tsparticles/interaction-external-bubble";
import { loadExternalConnectInteraction } from "@tsparticles/interaction-external-connect";
import { loadExternalGrabInteraction } from "@tsparticles/interaction-external-grab";
import { loadExternalPauseInteraction } from "@tsparticles/interaction-external-pause";
import { loadExternalPushInteraction } from "@tsparticles/interaction-external-push";
import { loadExternalRemoveInteraction } from "@tsparticles/interaction-external-remove";
import { loadExternalRepulseInteraction } from "@tsparticles/interaction-external-repulse";
import { loadExternalSlowInteraction } from "@tsparticles/interaction-external-slow";
import { loadImageShape } from "@tsparticles/shape-image";
import { loadLifeUpdater } from "@tsparticles/updater-life";
import { loadLineShape } from "@tsparticles/shape-line";
import { loadParallaxMover } from "@tsparticles/move-parallax";
import { loadParticlesAttractInteraction } from "@tsparticles/interaction-particles-attract";
import { loadParticlesCollisionsInteraction } from "@tsparticles/interaction-particles-collisions";
import { loadParticlesLinksInteraction } from "@tsparticles/interaction-particles-links";
import { loadPolygonShape } from "@tsparticles/shape-polygon";
import { loadRotateUpdater } from "@tsparticles/updater-rotate";
import { loadSquareShape } from "@tsparticles/shape-square";
import { loadStarShape } from "@tsparticles/shape-star";
import { loadStrokeColorUpdater } from "@tsparticles/updater-stroke-color";

declare const __VERSION__: string;

/**
 * Loads the slime bundle with all plugins needed for running the tsParticles Slim package.
 * This function must be called to make tsParticles Slim work.
 * This function is not mandatory, the plugins can be loaded manually, or using other plugin bundles.
 * If this function is not called, the \@tsparticles/slim package/dependency can be safely removed.
 * This function is called automatically using CDN bundle files.
 * @param engine - the engine to use for loading all plugins
 * @param refresh -
 */
export async function loadSlim(engine: Engine, refresh = true): Promise<void> {
    engine.checkVersion(__VERSION__);

    await loadParallaxMover(engine, false);

    await loadExternalAttractInteraction(engine, false);
    await loadExternalBounceInteraction(engine, false);
    await loadExternalBubbleInteraction(engine, false);
    await loadExternalConnectInteraction(engine, false);
    await loadExternalGrabInteraction(engine, false);
    await loadExternalPauseInteraction(engine, false);
    await loadExternalPushInteraction(engine, false);
    await loadExternalRemoveInteraction(engine, false);
    await loadExternalRepulseInteraction(engine, false);
    await loadExternalSlowInteraction(engine, false);

    await loadParticlesAttractInteraction(engine, false);
    await loadParticlesCollisionsInteraction(engine, false);
    await loadParticlesLinksInteraction(engine, false);

    await loadEasingQuadPlugin(engine, false);

    await loadEmojiShape(engine, false);
    await loadImageShape(engine, false);
    await loadLineShape(engine, false);
    await loadPolygonShape(engine, false);
    await loadSquareShape(engine, false);
    await loadStarShape(engine, false);

    await loadLifeUpdater(engine, false);
    await loadRotateUpdater(engine, false);
    await loadStrokeColorUpdater(engine, false);

    await loadBasic(engine, refresh);
}

```



## Detailed Analysis

**Imports** (26):
- `import { type Engine } from "@tsparticles/engine";`
- `import { loadBasic } from "@tsparticles/basic";`
- `import { loadEasingQuadPlugin } from "@tsparticles/plugin-easing-quad";`
- `import { loadEmojiShape } from "@tsparticles/shape-emoji";`
- `import { loadExternalAttractInteraction } from "@tsparticles/interaction-external-attract";`
- `import { loadExternalBounceInteraction } from "@tsparticles/interaction-external-bounce";`
- `import { loadExternalBubbleInteraction } from "@tsparticles/interaction-external-bubble";`
- `import { loadExternalConnectInteraction } from "@tsparticles/interaction-external-connect";`
- `import { loadExternalGrabInteraction } from "@tsparticles/interaction-external-grab";`
- `import { loadExternalPauseInteraction } from "@tsparticles/interaction-external-pause";`
- `import { loadExternalPushInteraction } from "@tsparticles/interaction-external-push";`
- `import { loadExternalRemoveInteraction } from "@tsparticles/interaction-external-remove";`
- `import { loadExternalRepulseInteraction } from "@tsparticles/interaction-external-repulse";`
- `import { loadExternalSlowInteraction } from "@tsparticles/interaction-external-slow";`
- `import { loadImageShape } from "@tsparticles/shape-image";`
- `import { loadLifeUpdater } from "@tsparticles/updater-life";`
- `import { loadLineShape } from "@tsparticles/shape-line";`
- `import { loadParallaxMover } from "@tsparticles/move-parallax";`
- `import { loadParticlesAttractInteraction } from "@tsparticles/interaction-particles-attract";`
- `import { loadParticlesCollisionsInteraction } from "@tsparticles/interaction-particles-collisions";`
- ... and 6 more



## Code Structure


### Functions (1)

- **loadSlim** (line 39)
  ```
  export async function loadSlim(engine: Engine, refresh = true): Promise<void> {
  ```


## Dependencies

Found 26 import statement(s):

- `import { type Engine } from "@tsparticles/engine";`
- `import { loadBasic } from "@tsparticles/basic";`
- `import { loadEasingQuadPlugin } from "@tsparticles/plugin-easing-quad";`
- `import { loadEmojiShape } from "@tsparticles/shape-emoji";`
- `import { loadExternalAttractInteraction } from "@tsparticles/interaction-external-attract";`
- `import { loadExternalBounceInteraction } from "@tsparticles/interaction-external-bounce";`
- `import { loadExternalBubbleInteraction } from "@tsparticles/interaction-external-bubble";`
- `import { loadExternalConnectInteraction } from "@tsparticles/interaction-external-connect";`
- `import { loadExternalGrabInteraction } from "@tsparticles/interaction-external-grab";`
- `import { loadExternalPauseInteraction } from "@tsparticles/interaction-external-pause";`
- `import { loadExternalPushInteraction } from "@tsparticles/interaction-external-push";`
- `import { loadExternalRemoveInteraction } from "@tsparticles/interaction-external-remove";`
- `import { loadExternalRepulseInteraction } from "@tsparticles/interaction-external-repulse";`
- `import { loadExternalSlowInteraction } from "@tsparticles/interaction-external-slow";`
- `import { loadImageShape } from "@tsparticles/shape-image";`
- `import { loadLifeUpdater } from "@tsparticles/updater-life";`
- `import { loadLineShape } from "@tsparticles/shape-line";`
- `import { loadParallaxMover } from "@tsparticles/move-parallax";`
- `import { loadParticlesAttractInteraction } from "@tsparticles/interaction-particles-attract";`
- `import { loadParticlesCollisionsInteraction } from "@tsparticles/interaction-particles-collisions";`
- `import { loadParticlesLinksInteraction } from "@tsparticles/interaction-particles-links";`
- `import { loadPolygonShape } from "@tsparticles/shape-polygon";`
- `import { loadRotateUpdater } from "@tsparticles/updater-rotate";`
- `import { loadSquareShape } from "@tsparticles/shape-square";`
- `import { loadStarShape } from "@tsparticles/shape-star";`
- `import { loadStrokeColorUpdater } from "@tsparticles/updater-stroke-color";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.

Example function usage:
```typescript
// Using loadSlim
import { loadSlim } from './index';
// Call loadSlim(...)
```


## Related Files

- [bundle.ts](./bundle.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:40.235221
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
