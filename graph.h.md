This is the graphing library for the yb-boy. All option functions must come before the `plotData`, `drawGraph`, `make(Axes or Grid)` calls. Really just set options _before_ you plot.

### Bare Minimum Example

```
int N = 10;
float t[N],x[N];
graph plt(0,0,lcd.width(),lcd.height); //defines graph which will be drawn in the rectangle
// defined by corner points specified here i.e. (xmin,ymin, xmax,ymax);
plt.makeAxes(); plt.makeGrid();
plt.plotData(0,t,x,N); //specify plot to trace zero. 
plt.drawGraph();

```
### Setting X,Y limits

`setXauto()` and `setYauto()` and `setAuto()` are self explanatory. Just call them.
For manual limits, use `setXlims(xmin,xmax)` and `setYlims(ymin,ymax)`.

### Setting tic marks.
For no tick marks, run `setXtics(0)` for N tick marks run `setYtics(N)`.

### Setting Colors
You can set at most 10 colors. Pass 16bit colors `0xFFFF` to `setColors(int* colors, int len)`.
You need to specify the color of the grid. Even if you are not using it. So the second color will 
be the color of the first trace.

### Miscellaneous
For room around your graph call `setBoundary(N)` for N pixels on all sides of the graph.