Brief note on features that we (have implemented and) will implement to achieve nice responsive design, with intuitive setup using Juicy custom elements.
(Separated components for individual parts are considered)

# Assumptions
1. [Polyjuice/Polyjuice#42](https://github.com/Polyjuice/Polyjuice/issues/42) 2. is implemented - re-packing can be unbound from re-size event
2. [Juicy/juicy-tile-list#28](https://github.com/Juicy/juicy-tile-list/issues/28) will finally be implemented

# Configuration life-cycle

## Pre-configuration
When tiles comes  at first to arranged, they come with configuration (JSON) for given view-port (window/container size, media-queries, etc)
> Consider a feature for wider community that uses DOM (order, element, styles, etc.) instead of ambstract JSON

Naturally, configuration is strict and tightly related to the context of container size. (as it works with any regular DOM style)

So the properties for tiles are:
 - priority/order
 - width: in px, in % relative to parent container(or group)
 - height: as above

## Bin-Packing / Masonry

With such setup bin-packing algorithm packs tiles into container(-s) to avoid gaps

## CSS processing 

Once tiles are packed, Juicy component uses abstract results to apply W3C CSS styles, to let browser handle the rest.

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
  - heigtMaxContent == minmax(heignt, max-content)
  - heightMinContent
   or auto in terms of 
 - expandable - tile should expand according to containers changes


# Adaptive features
Juicy components serves also for more adaptive approach, as tiles could be re-packed, and re-arranged, on specific breakpoints or events, to different layout, for example to fit much bigger space, or different shape or scale.