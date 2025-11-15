# pathseg.d.ts

**Path**: `plugins/polygonMask/src/pathseg.d.ts`
**Size**: 8.0 KB
**Lines**: 332
**Words**: 702
**Characters**: 8,192

## Overview

This is a TypeScript file.

Defines 26 interface(s). 

## Source Code

```typescript
export interface SVGElementInstance extends EventTarget {
    readonly correspondingElement: SVGElement;
    readonly correspondingUseElement: SVGUseElement;
}

interface SVGElementInstanceList {
    readonly length: number;

    item(index: number): SVGElementInstance;
}

interface SVGPathSeg {
    readonly pathSegType: number;
    readonly pathSegTypeAsLetter: string;
    readonly PATHSEG_ARC_ABS: number;
    readonly PATHSEG_ARC_REL: number;
    readonly PATHSEG_CLOSEPATH: number;
    readonly PATHSEG_CURVETO_CUBIC_ABS: number;
    readonly PATHSEG_CURVETO_CUBIC_REL: number;
    readonly PATHSEG_CURVETO_CUBIC_SMOOTH_ABS: number;
    readonly PATHSEG_CURVETO_CUBIC_SMOOTH_REL: number;
    readonly PATHSEG_CURVETO_QUADRATIC_ABS: number;
    readonly PATHSEG_CURVETO_QUADRATIC_REL: number;
    readonly PATHSEG_CURVETO_QUADRATIC_SMOOTH_ABS: number;
    readonly PATHSEG_CURVETO_QUADRATIC_SMOOTH_REL: number;
    readonly PATHSEG_LINETO_ABS: number;
    readonly PATHSEG_LINETO_HORIZONTAL_ABS: number;
    readonly PATHSEG_LINETO_HORIZONTAL_REL: number;
    readonly PATHSEG_LINETO_REL: number;
    readonly PATHSEG_LINETO_VERTICAL_ABS: number;
    readonly PATHSEG_LINETO_VERTICAL_REL: number;
    readonly PATHSEG_MOVETO_ABS: number;
    readonly PATHSEG_MOVETO_REL: number;
    readonly PATHSEG_UNKNOWN: number;
}

declare var SVGPathSeg: {
    prototype: SVGPathSeg;
    new (): SVGPathSeg;
    readonly PATHSEG_ARC_ABS: number;
    readonly PATHSEG_ARC_REL: number;
    readonly PATHSEG_CLOSEPATH: number;
    readonly PATHSEG_CURVETO_CUBIC_ABS: number;
    readonly PATHSEG_CURVETO_CUBIC_REL: number;
    readonly PATHSEG_CURVETO_CUBIC_SMOOTH_ABS: number;
    readonly PATHSEG_CURVETO_CUBIC_SMOOTH_REL: number;
    readonly PATHSEG_CURVETO_QUADRATIC_ABS: number;
    readonly PATHSEG_CURVETO_QUADRATIC_REL: number;
    readonly PATHSEG_CURVETO_QUADRATIC_SMOOTH_ABS: number;
    readonly PATHSEG_CURVETO_QUADRATIC_SMOOTH_REL: number;
    readonly PATHSEG_LINETO_ABS: number;
    readonly PATHSEG_LINETO_HORIZONTAL_ABS: number;
    readonly PATHSEG_LINETO_HORIZONTAL_REL: number;
    readonly PATHSEG_LINETO_REL: number;
    readonly PATHSEG_LINETO_VERTICAL_ABS: number;
    readonly PATHSEG_LINETO_VERTICAL_REL: number;
    readonly PATHSEG_MOVETO_ABS: number;
    readonly PATHSEG_MOVETO_REL: number;
    readonly PATHSEG_UNKNOWN: number;
};

interface SVGPathSegArcAbs extends SVGPathSeg {
    angle: number;
    largeArcFlag: boolean;
    r1: number;
    r2: number;
    sweepFlag: boolean;
    x: number;
    y: number;
}

declare var SVGPathSegArcAbs: {
    prototype: SVGPathSegArcAbs;
    new (): SVGPathSegArcAbs;
};

interface SVGPathSegArcRel extends SVGPathSeg {
    angle: number;
    largeArcFlag: boolean;
    r1: number;
    r2: number;
    sweepFlag: boolean;
    x: number;
    y: number;
}

declare var SVGPathSegArcRel: {
    prototype: SVGPathSegArcRel;
    new (): SVGPathSegArcRel;
};

type SVGPathSegClosePath = SVGPathSeg;

declare var SVGPathSegClosePath: {
    prototype: SVGPathSegClosePath;
    new (): SVGPathSegClosePath;
};

interface SVGPathSegCurvetoCubicAbs extends SVGPathSeg {
    x: number;
    x1: number;
    x2: number;
    y: number;
    y1: number;
    y2: number;
}

declare var SVGPathSegCurvetoCubicAbs: {
    prototype: SVGPathSegCurvetoCubicAbs;
    new (): SVGPathSegCurvetoCubicAbs;
};

interface SVGPathSegCurvetoCubicRel extends SVGPathSeg {
    x: number;
    x1: number;
    x2: number;
    y: number;
    y1: number;
    y2: number;
}

declare var SVGPathSegCurvetoCubicRel: {
    prototype: SVGPathSegCurvetoCubicRel;
    new (): SVGPathSegCurvetoCubicRel;
};

interface SVGPathSegCurvetoCubicSmoothAbs extends SVGPathSeg {
    x: number;
    x2: number;
    y: number;
    y2: number;
}

declare var SVGPathSegCurvetoCubicSmoothAbs: {
    prototype: SVGPathSegCurvetoCubicSmoothAbs;
    new (): SVGPathSegCurvetoCubicSmoothAbs;
};

interface SVGPathSegCurvetoCubicSmoothRel extends SVGPathSeg {
    x: number;
    x2: number;
    y: number;
    y2: number;
}

declare var SVGPathSegCurvetoCubicSmoothRel: {
    prototype: SVGPathSegCurvetoCubicSmoothRel;
    new (): SVGPathSegCurvetoCubicSmoothRel;
};

interface SVGPathSegCurvetoQuadraticAbs extends SVGPathSeg {
    x: number;
    x1: number;
    y: number;
    y1: number;
}

declare var SVGPathSegCurvetoQuadraticAbs: {
    prototype: SVGPathSegCurvetoQuadraticAbs;
    new (): SVGPathSegCurvetoQuadraticAbs;
};

interface SVGPathSegCurvetoQuadraticRel extends SVGPathSeg {
    x: number;
    x1: number;
    y: number;
    y1: number;
}

declare var SVGPathSegCurvetoQuadraticRel: {
    prototype: SVGPathSegCurvetoQuadraticRel;
    new (): SVGPathSegCurvetoQuadraticRel;
};

interface SVGPathSegCurvetoQuadraticSmoothAbs extends SVGPathSeg {
    x: number;
    y: number;
}

declare var SVGPathSegCurvetoQuadraticSmoothAbs: {
    prototype: SVGPathSegCurvetoQuadraticSmoothAbs;
    new (): SVGPathSegCurvetoQuadraticSmoothAbs;
};

interface SVGPathSegCurvetoQuadraticSmoothRel extends SVGPathSeg {
    x: number;
    y: number;
}

declare var SVGPathSegCurvetoQuadraticSmoothRel: {
    prototype: SVGPathSegCurvetoQuadraticSmoothRel;
    new (): SVGPathSegCurvetoQuadraticSmoothRel;
};

interface SVGPathSegLinetoAbs extends SVGPathSeg {
    x: number;
    y: number;
}

declare var SVGPathSegLinetoAbs: {
    prototype: SVGPathSegLinetoAbs;
    new (): SVGPathSegLinetoAbs;
};

interface SVGPathSegLinetoHorizontalAbs extends SVGPathSeg {
    x: number;
}

declare var SVGPathSegLinetoHorizontalAbs: {
    prototype: SVGPathSegLinetoHorizontalAbs;
    new (): SVGPathSegLinetoHorizontalAbs;
};

interface SVGPathSegLinetoHorizontalRel extends SVGPathSeg {
    x: number;
}

declare var SVGPathSegLinetoHorizontalRel: {
    prototype: SVGPathSegLinetoHorizontalRel;
    new (): SVGPathSegLinetoHorizontalRel;
};

interface SVGPathSegLinetoRel extends SVGPathSeg {
    x: number;
    y: number;
}

declare var SVGPathSegLinetoRel: {
    prototype: SVGPathSegLinetoRel;
    new (): SVGPathSegLinetoRel;
};

interface SVGPathSegLinetoVerticalAbs extends SVGPathSeg {
    y: number;
}

declare var SVGPathSegLinetoVerticalAbs: {
    prototype: SVGPathSegLinetoVerticalAbs;
    new (): SVGPathSegLinetoVerticalAbs;
};

interface SVGPathSegLinetoVerticalRel extends SVGPathSeg {
    y: number;
}

declare var SVGPathSegLinetoVerticalRel: {
    prototype: SVGPathSegLinetoVerticalRel;
    new (): SVGPathSegLinetoVerticalRel;
};

interface SVGPathSegList {
    readonly numberOfItems: number;

    appendItem(newItem: SVGPathSeg): SVGPathSeg;

    clear(): void;

    getItem(index: number): SVGPathSeg;

    initialize(newItem: SVGPathSeg): SVGPathSeg;

    insertItemBefore(newItem: SVGPathSeg, index: number): SVGPathSeg;

    removeItem(index: number): SVGPathSeg;

    replaceItem(newItem: SVGPathSeg, index: number): SVGPathSeg;
}

declare var SVGPathSegList: {
    prototype: SVGPathSegList;
    new (): SVGPathSegList;
};

interface SVGPathSegMovetoAbs extends SVGPathSeg {
    x: number;
    y: number;
}

declare var SVGPathSegMovetoAbs: {
    prototype: SVGPathSegMovetoAbs;
    new (): SVGPathSegMovetoAbs;
};

interface SVGPathSegMovetoRel extends SVGPathSeg {
    x: number;
    y: number;
}

declare var SVGPathSegMovetoRel: {
    prototype: SVGPathSegMovetoRel;
    new (): SVGPathSegMovetoRel;
};

interface SVGZoomAndPan {
    zoomAndPan: number;
    readonly SVG_ZOOMANDPAN_DISABLE: number;
    readonly SVG_ZOOMANDPAN_MAGNIFY: number;
    readonly SVG_ZOOMANDPAN_UNKNOWN: number;
}

interface SVGZoomEvent extends UIEvent {
    readonly newScale: number;
    readonly newTranslate: SVGPoint;
    readonly previousScale: number;
    readonly previousTranslate: SVGPoint;
    readonly zoomRectScreen: SVGRect;
}

declare var SVGZoomEvent: {
    prototype: SVGZoomEvent;
    new (): SVGZoomEvent;
};

interface SVGPathElement extends SVGGraphicsElement {
    readonly pathSegList?: SVGPathSegList;

    getPointAtLength(distance: number): SVGPoint;

    getTotalLength(): number;
}

declare var SVGPathElement: {
    prototype: SVGPathElement;
    new (): SVGPathElement;
};

declare global {
    interface Window {
        SVGPathSeg: SVGPathSeg;
    }
}

```



## Detailed Analysis

No specific analysis patterns detected.

## Code Structure


### Interfaces (26)

- **SVGElementInstance** (line 1)
  ```
  export interface SVGElementInstance extends EventTarget {
  ```
- **SVGElementInstanceList** (line 6)
  ```
  interface SVGElementInstanceList {
  ```
- **SVGPathSeg** (line 12)
  ```
  interface SVGPathSeg {
  ```
- **SVGPathSegArcAbs** (line 62)
  ```
  interface SVGPathSegArcAbs extends SVGPathSeg {
  ```
- **SVGPathSegArcRel** (line 77)
  ```
  interface SVGPathSegArcRel extends SVGPathSeg {
  ```
- **SVGPathSegCurvetoCubicAbs** (line 99)
  ```
  interface SVGPathSegCurvetoCubicAbs extends SVGPathSeg {
  ```
- **SVGPathSegCurvetoCubicRel** (line 113)
  ```
  interface SVGPathSegCurvetoCubicRel extends SVGPathSeg {
  ```
- **SVGPathSegCurvetoCubicSmoothAbs** (line 127)
  ```
  interface SVGPathSegCurvetoCubicSmoothAbs extends SVGPathSeg {
  ```
- **SVGPathSegCurvetoCubicSmoothRel** (line 139)
  ```
  interface SVGPathSegCurvetoCubicSmoothRel extends SVGPathSeg {
  ```
- **SVGPathSegCurvetoQuadraticAbs** (line 151)
  ```
  interface SVGPathSegCurvetoQuadraticAbs extends SVGPathSeg {
  ```
- **SVGPathSegCurvetoQuadraticRel** (line 163)
  ```
  interface SVGPathSegCurvetoQuadraticRel extends SVGPathSeg {
  ```
- **SVGPathSegCurvetoQuadraticSmoothAbs** (line 175)
  ```
  interface SVGPathSegCurvetoQuadraticSmoothAbs extends SVGPathSeg {
  ```
- **SVGPathSegCurvetoQuadraticSmoothRel** (line 185)
  ```
  interface SVGPathSegCurvetoQuadraticSmoothRel extends SVGPathSeg {
  ```
- **SVGPathSegLinetoAbs** (line 195)
  ```
  interface SVGPathSegLinetoAbs extends SVGPathSeg {
  ```
- **SVGPathSegLinetoHorizontalAbs** (line 205)
  ```
  interface SVGPathSegLinetoHorizontalAbs extends SVGPathSeg {
  ```
- **SVGPathSegLinetoHorizontalRel** (line 214)
  ```
  interface SVGPathSegLinetoHorizontalRel extends SVGPathSeg {
  ```
- **SVGPathSegLinetoRel** (line 223)
  ```
  interface SVGPathSegLinetoRel extends SVGPathSeg {
  ```
- **SVGPathSegLinetoVerticalAbs** (line 233)
  ```
  interface SVGPathSegLinetoVerticalAbs extends SVGPathSeg {
  ```
- **SVGPathSegLinetoVerticalRel** (line 242)
  ```
  interface SVGPathSegLinetoVerticalRel extends SVGPathSeg {
  ```
- **SVGPathSegList** (line 251)
  ```
  interface SVGPathSegList {
  ```
- **SVGPathSegMovetoAbs** (line 274)
  ```
  interface SVGPathSegMovetoAbs extends SVGPathSeg {
  ```
- **SVGPathSegMovetoRel** (line 284)
  ```
  interface SVGPathSegMovetoRel extends SVGPathSeg {
  ```
- **SVGZoomAndPan** (line 294)
  ```
  interface SVGZoomAndPan {
  ```
- **SVGZoomEvent** (line 301)
  ```
  interface SVGZoomEvent extends UIEvent {
  ```
- **SVGPathElement** (line 314)
  ```
  interface SVGPathElement extends SVGGraphicsElement {
  ```
- **Window** (line 328)
  ```
  interface Window {
  ```


## Dependencies

No explicit dependencies detected.

## Usage Examples

Usage examples depend on the specific exports and API of this file.



## Related Files

- [utils.ts](./utils.ts_docs.md)
- [types.ts](./types.ts_docs.md)
- [PolygonMaskPlugin.ts](./PolygonMaskPlugin.ts_docs.md)
- [index.ts](./index.ts_docs.md)
- [PolygonMaskInstance.ts](./PolygonMaskInstance.ts_docs.md)
- [pathseg.js](./pathseg.js_docs.md)

## Notes

- **Last Modified**: 2025-11-15T20:35:41.273226
- **Encoding**: UTF-8
- **Line Endings**: LF (Unix)

---
*Generated by Repo Book Generator*
