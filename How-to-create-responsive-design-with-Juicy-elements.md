Brief note on features that we (have implemented and) will implement to achieve nice responsive design, with intuitive setup using Juicy custom elements.
(Separated components for individual parts are considered)

# Assumptions
1. [Polyjuice/Polyjuice#42](https://github.com/Polyjuice/Polyjuice/issues/42) 2. is implemented - re-packing can be unbound from re-size event
2. [Juicy/juicy-tile-list#28](https://github.com/Juicy/juicy-tile-list/issues/28) will finally be implemented

# Configuration life-cycle

## Initial (Pre-)configuration
When tiles comes  at first to be arranged, they come with configuration (JSON) for given view-port (window/container size, media-queries, etc)
> Consider a feature for wider community that uses DOM (order, element, styles, etc.) instead of abstract JSON
> We could use it as default if no JSON provided.

Naturally, configuration is strict and tightly related to the context of container size. (as it works with any regular DOM style)

So the properties for tiles are:
 - `priority`/order
 - `width` in px, in % relative to parent container(or group)
 - `height` as above
 - `items` - grouping

Who can deliver it:
 - DOM ;)
 - Tiles vendor
 - and naturally Custom element owner


## Bin-Packing / Masonry

Setup from above is used by bin-packing algorithm packs tiles into container(-s) to avoid gaps

## CSS processing & behavioral configuration

Once tiles are packed, Juicy component uses abstract results to apply W3C CSS styles, to let browser handle the rest. 

At this point specific custom elements may use additional **behavioral configuration** to define better, more flexible, responsive behavior for end result. For example, how tiles should behave when container, or content inside changes size, etc.

For the configuration, we could use the same tree as for _initial configuration_ but with more specific properties. (see below)


# Advanced CSS rendering features (:sparkles:WHERE THE MAGIC HAPPENS:tophat:)
To improve responsive experience of end result, we provide different renderers, and rendering properties.
Renderers:
 - absolute - primitive, but fast, and supported everywhere (juicy-tile-list)
 - flexbox - more flexible, but still with constraints (not implemented)
 - CSS grid - CSS Grid layout, rich in features (juicy-tile-grid)

Properties:
 - (not sure if needed) height-/widhtAuto - pre-calculate size on re-packing 
Grid Layout rendering properties
 - (not sure if needed) height/widhtDynamic - mark tile as able to grow(change size internally)
   consider split to 
  - widthMaxContent == minmax(width, max-content)
  - widthMinContent == minmax(min-content, width)
   or auto in terms of CSS Grid column width == minmax(min-content, max-content)
   same for height
 - expandableWidth/expandableHeight - tile should expand according to containers changes. Which means current size (width/height used for this specific resolution/view-port/container size) would be used as proportional fraction of container size. Then when size change, alignment should behave like desired, with pure CSS setup, without need of re-packing or any JS work.


# Adaptive features
Juicy components serves also for more adaptive approach, as tiles could be re-packed, and re-arranged, on specific breakpoints or events, to different layout, for example to fit much bigger space, or different shape or scale.

We strongly suggest the use of `juicy-tile-grid` as CSS Grid Layout gives richest support natively http://www.w3.org/TR/css-grid-1/#source-independence