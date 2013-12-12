Renderers are used by scene elements to represent themselves.

## Image
* class: image
* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/renderers/image.json)

A static image.

## Atlas Image
* class: atlasimage
* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/renderers/atlasimage.json)

A static image, that is contained in an atlas.

## Shapes
* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/renderers/shape.json)

A shape, with a defined paint. Shape is an abstract element, and can be particularized to rectangles, circles and polygons.

Paint is a string, representing the paint mode for the border and the fill of the shape. Follows the following syntax:
```
fill;border
```
If the string doesn't contain `;`, the whole string is interpreted as fill. There are two types of fills:
* **Color**: represented with a string following the hex format `RRGGBBAA` or `RRGGBB` is alpha is `FF`.
* **Linear gradient**: with two colors associated to two points, represented with a string following the format `RRGGBBAA:RRGGBBAA:x0:y0:x1:y1`. Again, alpha can be omitted in the color if its vavlue is `FF`. 

The param `border` only supports color.

The types of shapes supported by eAdventure are:

### Rectangle
* class: rectangle
* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/renderers/rectangle.json)

A rectangle, with bounds (left, right, top and bottom).

### Circle
* class: circle
* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/renderers/circle.json)

A circle, with a center and a radius.

### Polygon
* class: polygon
* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/renderers/polygon.json)

A polygon **falta explicar como se representa dentro del polígono líneas y curvas**