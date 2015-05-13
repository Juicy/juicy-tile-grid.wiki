To achieve responsive design, we provided `expandable`(-`Width`/`Height`) flag.
This helps us to map fixed (`px` and `%`) size into fractions:
Take for example, a setup with 5 tiles, first with fixed size, two with expandable given in `px`, two in `%`, here is packed result

![Initial setup](https://raw.github.com/wiki/Juicy/juicy-tile-grid/images/expandables/juicy-tile-grid_expandales_setup.png)
 > semi expandable %

Here is how juicy-tile-grid renderer translates `px` and `%` into fractions.

![Tiles given by fractions](https://raw.github.com/wiki/Juicy/juicy-tile-grid/images/expandables/juicy-tile-grid_expandales_setup_fractioned.png)
it divides entire layout into grid

Here is how it will behave when we stretch container by `300px`

![Stretched](https://raw.github.com/wiki/Juicy/juicy-tile-grid/images/expandables/juicy-tile-grid_expandales_setup_fractioned_stretched300.png)

And as gaps are fixed size this would be common case. However with proper tight (TBD) grouping, it easily avoidable.
