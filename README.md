# [Artificially Intelligent Design Systems](https://artificiallyintelligentdesignsystems.com/)

![Screenshot.](https://netplasticism.com/images/screenshot-1024x768-1.jpg)

## Implementation

The artwork is self-contained in `www/index.html`. The original fractal glyph definitions, recursive renderer, color phases, text, clock, random choices and cumulative canvas transformations are retained. The renderer schedules one frame after a delay of 1000/24 ms following each completed drawing, as before. Click/tap or use Enter/Space to pause or resume. Hidden documents suspend animation; reduced-motion users begin with a still frame. Resizing preserves the existing bitmap (at its original backing-pixel scale, clipped to the new viewport), color and transform rather than stretching or restarting the artwork. Older browsers without canvas transform inspection keep the existing bitmap on resize. Clock digit selection uses a shared lookup instead of repetitive switches. The artwork requires no external runtime dependencies or analytics.
