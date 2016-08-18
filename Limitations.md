# Formatter Limitations #
The following page aims to keep track of limitations of the implementation in this project compared to the latest [OBFL-version](http://braillespecs.github.io/obfl/obfl-specification.html).

The following is currently known not to be supported (since OBFL does not have finalized releases, this list is likely to be incomplete):

* marker-reference scope=volume and scope=document
* the text-style attribute outside of header/footers
* tables (incubating)
  * repeating headers
  * border intersections (see [issue #167](https://github.com/joeha480/dotify/issues/167))
  * render cell-border next to table border (see [issue #168](https://github.com/joeha480/dotify/issues/168))
  * table-row-spacing > 0 (see [issue #169](https://github.com/joeha480/dotify/issues/169))
