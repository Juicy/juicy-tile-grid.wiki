It extends  [`<juicy-tile-list>` Configuration setup](https://github.com/Juicy/juicy-tile-list/wiki/Configuration-setup-description)

Mainly with post-packing adaptive features.

> Please note, that there is no declarative way to specify tile's (row,column) position.
> `<juicy-tile-grid>` and `<juicy-tile-list>` Elements were designed to layout variable amount of linearly ordered tiles.
> If you need row, column positioning, use just [CSS Grid Layout](http://dev.w3.org/csswg/css-grid/)

Row and column that we are referring to in here, are given, after tiles were packed with [`juicy-tile-list`](https://github.com/Juicy/juicy-tile-list)

### `heightAdaptive`
Default: `false`

If set to `true` tile height should adapt to dynamic (after grid was packed, and rendered) changes of row height. It adapts to any row that it spans.

So the height of tile should be *max( fixed [`.height`](https://github.com/Juicy/juicy-tile-list/wiki/Configuration-setup-description#height), sum(spanned rows' heights) )*

### `heightDynamic`
Default: `false`

If set to `true` tile's row should adapt to dynamic (after grid was packed, and rendered) changes of tile height. If tile spans, only first row adapts.


