# Colors.ts

**Path**: `engine/src/Core/Interfaces/Colors.ts`
**Size**: 4.2 KB
**Lines**: 338
**Words**: 591
**Characters**: 4,302

## Overview

This is a TypeScript file.

**File Header**:
```
/**
 * Alpha Color
 * [[include:Color.md]]
 */
```

Defines 20 interface(s). 

## Source Code

```typescript
import type { RangeValue } from "../../Types/RangeValue.js";
import type { SingleOrMultiple } from "../../Types/SingleOrMultiple.js";

/**
 * Alpha Color
 * [[include:Color.md]]
 */
export interface IAlphaColor {
    /**
     * Color Alpha value
     */
    a: number;
}

/**
 * Color
 * [[include:Color.md]]
 */
export interface IColor {
    /**
     * Color value, can be a single or an array of {@link IValueColor}, {@link IRgb}, {@link IHsl} or string
     */
    value: SingleOrMultiple<IValueColor | IRgb | IHsl | IHsv | SingleOrMultiple<string>>;
}

/**
 * Range Color
 * [[include:Color.md]]
 */
export interface IRangeColor {
    /**
     * Color value, can be a single or an array of {@link IValueColor}, {@link IRgb}, {@link IHsl} or string
     */
    value: SingleOrMultiple<IRangeValueColor | IRangeRgb | IRangeHsl | IRangeHsv | SingleOrMultiple<string>>;
}

/**
 * HSL Color
 * [[include:Color.md]]
 */
export interface IHsl {
    /**
     * Hue
     */
    h: number;

    /**
     * Luminance
     */
    l: number;

    /**
     * Saturation
     */
    s: number;
}

/**
 * Range HSL Color
 * [[include:Color.md]]
 */
export interface IRangeHsl {
    /**
     * Hue
     */
    h: RangeValue;

    /**
     * Luminance
     */
    l: RangeValue;

    /**
     * Saturation
     */
    s: RangeValue;
}

/**
 * HSLA Color
 * [[include:Color.md]]
 */
export interface IHsla extends IHsl, IAlphaColor {}

/**
 * HSV Color
 * [[include:Color.md]]
 */
export interface IHsv {
    /**
     * Hue
     */
    h: number;

    /**
     * Saturation
     */
    s: number;

    /**
     * Value
     */
    v: number;
}

/**
 * Range HSV Color
 * [[include:Color.md]]
 */
export interface IRangeHsv {
    /**
     * Hue
     */
    h: RangeValue;

    /**
     * Saturation
     */
    s: RangeValue;

    /**
     * Value
     */
    v: RangeValue;
}

/**
 * HSVA Color
 * [[include:Color.md]]
 */
export interface IHsva extends IHsv, IAlphaColor {}

/**
 * RGB Color
 * [[include:Color.md]]
 */
export interface IRgb {
    /**
     * Blue
     */
    b: number;

    /**
     * Green
     */
    g: number;

    /**
     * Red
     */
    r: number;
}

/**
 * Range RGB Color
 * [[include:Color.md]]
 */
export interface IRangeRgb {
    /**
     * Blue
     */
    b: RangeValue;

    /**
     * Green
     */
    g: RangeValue;

    /**
     * Red
     */
    r: RangeValue;
}

/**
 * RGBA Color
 * [[include:Color.md]]
 */
export interface IRgba extends IRgb, IAlphaColor {}

/**
 * OKLCH Color
 * [[include:Color.md]]
 */
export interface IOklch {
    /**
     * Chroma
     */
    c: number;

    /**
     * Hue
     */
    h: number;

    /**
     * Lightness
     */
    l: number;
}

/**
 * LCH Color
 * [[include:Color.md]]
 */
export interface ILch {
    /**
     * Chroma
     */
    c: number;

    /**
     * Hue
     */
    h: number;

    /**
     * Lightness
     */
    l: number;
}

/**
 * Range OKLCH Color
 * [[include:Color.md]]
 */
export interface IRangeOklch {
    /**
     * Chroma
     */
    c: RangeValue;

    /**
     * Hue
     */
    h: RangeValue;

    /**
     * Lightness
     */
    l: RangeValue;
}

/**
 * Range LCH Color
 * [[include:Color.md]]
 */
export interface IRangeLch {
    /**
     * Chroma
     */
    c: RangeValue;

    /**
     * Hue
     */
    h: RangeValue;

    /**
     * Lightness
     */
    l: RangeValue;
}

/**
 * OKLCHA Color
 * [[include:Color.md]]
 */
export interface IOklcha extends IOklch, IAlphaColor {}

/**
 * LCHA Color
 * [[include:Color.md]]
 */
export interface ILcha extends ILch, IAlphaColor {}

/**
 * Mixed Value Color
 * [[include:Color.md]]
 */
export interface IValueColor {
    /**
     * Hsl value
     */
    hsl?: IHsl;

    /**
     * Hsv value
     */
    hsv?: IHsv;

    /**
     * Lch Value
     */
    lch?: ILch;

    /**
     * Oklch Value
     */
    oklch?: IOklch;

    /**
     * Rgb Value
     */
    rgb?: IRgb;
}

/**
 * Range Mixed Value Color
 * [[include:Color.md]]
 */
export interface IRangeValueColor {
    /**
     * Hsl value
     */
    hsl?: IRangeHsl;

    /**
     * Hsv value
     */
    hsv?: IRangeHsv;

    /**
     * Lch Value
     */
    lch?: IRangeLch;

    /**
     * Oklch Value
     */
    oklch?: IRangeOklch;

    /**
     * Rgb Value
     */
    rgb?: IRangeRgb;
}

```



## Detailed Analysis

**Imports** (2):
- `import type { RangeValue } from "../../Types/RangeValue.js";`
- `import type { SingleOrMultiple } from "../../Types/SingleOrMultiple.js";`



## Code Structure


### Interfaces (20)

- **IAlphaColor** (line 8)
  ```
  export interface IAlphaColor {
  ```
- **IColor** (line 19)
  ```
  export interface IColor {
  ```
- **IRangeColor** (line 30)
  ```
  export interface IRangeColor {
  ```
- **IHsl** (line 41)
  ```
  export interface IHsl {
  ```
- **IRangeHsl** (line 62)
  ```
  export interface IRangeHsl {
  ```
- **IHsla** (line 83)
  ```
  export interface IHsla extends IHsl, IAlphaColor {}
  ```
- **IHsv** (line 89)
  ```
  export interface IHsv {
  ```
- **IRangeHsv** (line 110)
  ```
  export interface IRangeHsv {
  ```
- **IHsva** (line 131)
  ```
  export interface IHsva extends IHsv, IAlphaColor {}
  ```
- **IRgb** (line 137)
  ```
  export interface IRgb {
  ```
- **IRangeRgb** (line 158)
  ```
  export interface IRangeRgb {
  ```
- **IRgba** (line 179)
  ```
  export interface IRgba extends IRgb, IAlphaColor {}
  ```
- **IOklch** (line 185)
  ```
  export interface IOklch {
  ```
- **ILch** (line 206)
  ```
  export interface ILch {
  ```
- **IRangeOklch** (line 227)
  ```
  export interface IRangeOklch {
  ```
- **IRangeLch** (line 248)
  ```
  export interface IRangeLch {
  ```
- **IOklcha** (line 269)
  ```
  export interface IOklcha extends IOklch, IAlphaColor {}
  ```
- **ILcha** (line 275)
  ```
  export interface ILcha extends ILch, IAlphaColor {}
  ```
- **IValueColor** (line 281)
  ```
  export interface IValueColor {
  ```
- **IRangeValueColor** (line 312)
  ```
  export interface IRangeValueColor {
  ```


## Dependencies

Found 2 import statement(s):

- `import type { RangeValue } from "../../Types/RangeValue.js";`
- `import type { SingleOrMultiple } from "../../Types/SingleOrMultiple.js";`


## Usage Examples

Usage examples depend on the specific exports and API of this file.



## Related Files

- [IMouseData.ts](./IMouseData.ts_docs.md)
- [ITrailFillData.ts](./ITrailFillData.ts_docs.md)
- [IEffectDrawer.ts](./IEffectDrawer.ts_docs.md)
- [IParticleMover.ts](./IParticleMover.ts_docs.md)
- [IParticleRetinaProps.ts](./IParticleRetinaProps.ts_docs.md)
- [IParticleHslAnimation.ts](./IParticleHslAnimation.ts_docs.md)
- [IDimension.ts](./IDimension.ts_docs.md)
- [IParticlesInteractor.ts](./IParticlesInteractor.ts_docs.md)
- [IPositionFromSizeParams.ts](./IPositionFromSizeParams.ts_docs.md)
- [IRectSideResult.ts](./IRectSideResult.ts_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:40.773224
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
