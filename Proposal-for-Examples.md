All examples are adapted from http://c3js.org/examples.html. 

# Data Series
```
<c3-chart>
  <c3-data>
    <c3-column value="['data1', 30, 200, 100, 400, 150, 250]" />
    <c3-column value="['data2', 50, 20, 10, 40, 15, 25]" />
  </c3-data>
</c3-chart>
```
```
<c3-chart>
  <c3-data>
    <c3-column key="data1" value="[30, 200, 100, 400, 150, 250]" />
    <c3-column key="data2" value="[50, 20, 10, 40, 15, 25]" />
  </c3-data>
</c3-chart>
```
The above format is used for all proceeding examples, but we could use the top format, which is more c3-like. For the top example, it is assumed the first value of each column's data is the "key", not another data point.

# Graph Types
## One Type For All Columns
```
<c3-chart>
  <c3-data type="bar">
    <c3-column key="data1" value="[30, 200, 100, 400, 150, 250]" />
    <c3-column key="data2" value="[50, 20, 10, 40, 15, 25]" />
  </c3-data>
</c3-chart>
```

## Multiple Types
```
<c3-chart>
  <c3-data types="{data1:'step',data2:'area-step'}">
  <c3-column key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column key="data2" data="[50, 20, 10, 40, 15, 25]" />
</c3-chart>
```
```
<c3-chart>
  <c3-data>
    <c3-column key="data1" data="[300, 350, 300, 0, 0, 100]" />
    <c3-column key="data2" data="[130, 100, 140, 200, 150, 50]" />
    <c3-type for="data1" value="step" />
    <c3-type for="data2" value="area-step" />
  </c3-data>
</c3-chart>
```
The above format is used for all proceeding examples, but we could use the first format as well. Other options:
```
<c3-chart>
  <c3-data>
    <c3-column key="data1" value="[30, 200, 100, 400, 150, 250]" />
    <c3-column key="data2" value="[50, 20, 10, 40, 15, 25]" />
    <c3-types data1="step" data2="area-step" />
  </c3-data>
</c3-chart>
```
```
<c3-chart>
  <c3-series key="data1" data="[300, 350, 300, 0, 0, 100]" type="step" />
  <c3-series key="data2" data="[130, 100, 140, 200, 150, 50]" type="area-step" />
</c3-chart>
```

# X Axes Values
## One Set
```
<c3-chart>
  <c3-data xs="{x:'x'}">
    <c3-column key="x" value="[30, 50, 100, 230, 300, 310]" />
    <c3-column key="data1" value="[30, 200, 100, 400, 150, 250]" />
    <c3-column key="data2" value="[130, 300, 200, 300, 250, 450]" />
  </c3-data>
</c3-chart>
```
```
<c3-chart>
  <c3-data>  
    <c3-x value="x" /> <!-- for="*"? -->
    <c3-column key="x" values="[30, 50, 100, 230, 300, 310]" />
    <c3-column key="data1" data="[30, 200, 100, 400, 150, 250]" />
    <c3-column key="data2" data="[130, 300, 200, 300, 250, 450]" />
  </c3-data>
</c3-chart>
```
The above format is used for all proceeding examples, but we could use the first format as well. Other options:
```
<c3-chart>
  <c3-data>
    <c3-xs x="x" />
    <c3-column key="x" value="[30, 50, 100, 230, 300, 310]" />
    <c3-column key="data1" value="[30, 200, 100, 400, 150, 250]" />
    <c3-column key="data2" value="[130, 300, 200, 300, 250, 450]" />
  </c3-data>
</c3-chart>
```
```
<c3-chart>
  <c3-series key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-series key="data2" data="[130, 300, 200, 300, 250, 450]" />
  <c3-x-axis values="[30, 50, 100, 230, 300, 310]" />
</c3-chart>
```

## Multiple Sets
```
<c3-chart>
  <c3-data xs="{data1:'x1',data2:"x2"}">
    <c3-column key="x1" value="[10, 30, 45, 50, 70, 100]" />
    <c3-column key="x2" value="[30, 50, 75, 100, 120]" />
    <c3-column key="data1" value="[30, 200, 100, 400, 150, 250]" />
    <c3-column key="data2" value="[20, 180, 240, 100, 190]" />
  </c3-data>
</c3-chart>
```
```
<c3-chart>
  <c3-data>
    <c3-x for="data1" value="x1" />
    <c3-x for="data2" value="x2" />
    <c3-column key="x1" value="[10, 30, 45, 50, 70, 100]" />
    <c3-column key="x2" value="[30, 50, 75, 100, 120]" />
    <c3-column key="data1" value="[30, 200, 100, 400, 150, 250]" />
    <c3-column key="data2" value="[20, 180, 240, 100, 190]" />
  </c3-data>
</c3-chart>
```
The above format is used for all proceeding examples, but we could use the first format as well. Other options:
```
<c3-chart>
  <c3-data>
    <c3-xs data1="x1" data2="x2" />
    <c3-column key="x1" value="[10, 30, 45, 50, 70, 100]" />
    <c3-column key="x2" value="[30, 50, 75, 100, 120]" />
    <c3-column key="data1" value="[30, 200, 100, 400, 150, 250]" />
    <c3-column key="data2" value="[20, 180, 240, 100, 190]" />
  </c3-data>
</c3-chart>
```
```
<c3-chart>
  <c3-series key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-series key="data2" data="[20, 180, 240, 100, 190]" />
  <c3-x-axis for="data1" values="[10, 30, 45, 50, 70, 100]" />
  <c3-x-axis for="data2" values="[30, 50, 75, 100, 120]" />
</c3-chart>
```
```
<c3-chart>
  <c3-series key="data1" data="[{x:10, y:30}, {x:30, y:200}, {x:45, y:100}, {x:50, y:400}, {x:70, y:150}, {x:100, y:250}]" />
  <c3-series key="data2" data="[{x:30, y:20}, {x:50, y:180}, {x:75, y:240}, {x:100, y:100}, {x:120, y:190}]" />
</c3-chart>
```

# Graph Examples
## Line Chart
Reference: http://c3js.org/samples/simple_multiple.html
```
<c3-chart>
  <c3-column key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column key="data2" data="[50, 20, 10, 40, 15, 25]" />
</c3-chart>
```
```
<c3-chart>
  <c3-series key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-series key="data2" data="[50, 20, 10, 40, 15, 25]" />
</c3-chart>
```

## Timeseries Chart
Reference: http://c3js.org/samples/timeseries.html
```
<c3-chart>
  <c3-x value="x" />
  <c3-column key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column key="data2" data="[50, 20, 10, 40, 15, 25]" />
  <c3-column key="x" data="['2013-01-01', '2013-01-02', '2013-01-03', '2013-01-04', '2013-01-05', '2013-01-06']" />
  <c3-x-axis type="timeseries">
    <c3-tick format="%Y-%m-%d" />
  </c3-x-axis>
</c3-chart>
```
```
<c3-chart>
  <c3-x x="x" />
  <c3-column key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column key="data2" data="[50, 20, 10, 40, 15, 25]" />
  <c3-column key="x" data="['2013-01-01', '2013-01-02', '2013-01-03', '2013-01-04', '2013-01-05', '2013-01-06']" />
  <c3-x-axis type="timeseries">
    <c3-tick format="%Y-%m-%d" />
  </c3-x-axis>
</c3-chart>
```
```
<c3-chart>
  <c3-series key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-series key="data2" data="[50, 20, 10, 40, 15, 25]" />
  <c3-x-axis type="timeseries" values="['2013-01-01', '2013-01-02', '2013-01-03', '2013-01-04', '2013-01-05', '2013-01-06']">
    <c3-tick format="%Y-%m-%d" />
  </c3-x-axis>
</c3-chart>
```

## Spline Chart
Reference: http://c3js.org/samples/chart_spline.html
```
<c3-chart type="spline">
  <c3-column key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column key="data2" data="[50, 20, 10, 40, 15, 25]" />
</c3-chart>
```
```
<c3-chart type="spline">
  <c3-series key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-series key="data2" data="[50, 20, 10, 40, 15, 25]" />
</c3-chart>
```

## Simple XY Line Chart
Reference: http://c3js.org/samples/simple_xy.html
```
<c3-chart>
  <c3-x value="x" />
  <c3-column key="x" values="[30, 50, 100, 230, 300, 310]" />
  <c3-column key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column key="data2" data="[130, 300, 200, 300, 250, 450]" />
</c3-chart>
```
```
<c3-chart>
  <c3-series key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-series key="data2" data="[130, 300, 200, 300, 250, 450]" />
  <c3-x-axis values="[30, 50, 100, 230, 300, 310]" />
</c3-chart>
```

## Multiple XY Line Chart
Reference: http://c3js.org/samples/simple_xy_multiple.html
```
<c3-chart>
  <c3-x for="data1" value="x1" />
  <c3-x for="data2" value="x2" />
  <c3-column key="x1" values="[10, 30, 45, 50, 70, 100]" />
  <c3-column key="x2" values="[30, 50, 75, 100, 120]" />
  <c3-column key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column key="data2" data="[20, 180, 240, 100, 190]" />
</c3-chart>
```
```
<c3-chart>
  <c3-series key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-series key="data2" data="[20, 180, 240, 100, 190]" />
  <c3-x-axis for="data1" values="[10, 30, 45, 50, 70, 100]" />
  <c3-x-axis for="data2" values="[30, 50, 75, 100, 120]" />
</c3-chart>
```
```
<c3-chart>
  <c3-series key="data1" data="[{x: 10, y:30}, {x: 30, y:200}, {x: 45, y:100}, {x: 50, y:400}, {x: 70, y:150}, {x: 100, y:250}]" />
  <c3-series key="data2" data="[{x: 30, y:20}, {x: 50, y:180}, {x: 75, y:240}, {x: 100, y:100}, {x: 120, y:190}]" />
</c3-chart>
```

## Line Chart with Regions
Reference: http://c3js.org/samples/simple_regions.html
```
<c3-chart>
  <c3-column key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column key="data2" data="[50, 20, 10, 40, 15, 25]" />
  <c3-regions data1="[{'start':1, 'end':2, 'style':'dashed'},{'start':3}]" data2="[{'end':3}]" />
</c3-chart>
```
```
<c3-chart>
  <c3-column key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column key="data2" data="[50, 20, 10, 40, 15, 25]" />
  <c3-region for="data1" start="1" end="2" style="dashed" />
  <c3-region for="data1" start="3" />
  <c3-region for="data2" end="3" />
</c3-chart>
```
```
<c3-chart>
  <c3-series key="data1" data="[30, 200, 100, 400, 150, 250]" regions="[{'start':1, 'end':2, 'style':'dashed'},{'start':3}]" />
  <c3-series key="data2" data="[50, 20, 10, 40, 15, 25]" regions="[{'end':3}]" />
</c3-chart>
```
```
<c3-chart>
  <c3-series key="data1" data="[30, 200, 100, 400, 150, 250]">
    <c3-region for="data1" start="1" end="2" style="dashed" />
    <c3-region for="data1" start="3" />
  </c3-series>
  <c3-series key="data2" data="[50, 20, 10, 40, 15, 25]">
    <c3-region for="data2" end="3" />
  </c3-series>
</c3-chart>
```

## Step Chart
Reference: http://c3js.org/samples/chart_step.html
```
<c3-chart>
  <c3-column key="data1" data="[300, 350, 300, 0, 0, 100]" />
  <c3-column key="data2" data="[130, 100, 140, 200, 150, 50]" />
  <c3-type for="data1" value="step" />
  <c3-type for="data2" value="area-step" />
</c3-chart>
```
```
<c3-chart>
  <c3-series key="data1" data="[300, 350, 300, 0, 0, 100]" type="step" />
  <c3-series key="data2" data="[130, 100, 140, 200, 150, 50]" type="area-step" />
</c3-chart>
```

## Area Chart
Reference: http://c3js.org/samples/chart_area.html
```
<c3-chart>
  <c3-column key="data1" data="[300, 350, 300, 0, 0, 100]" />
  <c3-column key="data2" data="[130, 100, 140, 200, 150, 50]" />
  <c3-type for="data1" value="area" />
  <c3-type for="data2" value="area-spline" />
</c3-chart>
```
```
<c3-chart>
  <c3-series key="data1" data="[300, 350, 300, 0, 0, 100]" type="area" />
  <c3-series key="data2" data="[130, 100, 140, 200, 150, 50]" type="area-spline" />
</c3-chart>
```

## Stacked Area Chart
Reference: http://c3js.org/samples/chart_area_stacked.html
```
<c3-chart type="area-spline">
  <c3-column key="data1" data="[300, 350, 300, 0, 0, 100]" />
  <c3-column key="data2" data="[130, 100, 140, 200, 150, 50]" />
  <c3-group value="['data1', 'data2']" />
</c3-chart>
```
```
<c3-chart type="area-spline">
  <c3-series key="data1" data="[300, 350, 300, 0, 0, 100]" group="data1and2" />
  <c3-series key="data2" data="[130, 100, 140, 200, 150, 50]" group="data1and2" />
</c3-chart>
```

## Bar Chart
Reference: http://c3js.org/samples/chart_bar.html
```
<c3-chart type="bar">
  <c3-column key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column key="data2" data="[130, 100, 140, 200, 150, 50]" />
  <c3-bar width-ratio="0.5" <!-- width="100" --> />
</c3-chart>
```
```
<c3-chart type="bar">
  <c3-series key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-series key="data2" data="[130, 100, 140, 200, 150, 50]" />
  <c3-bar width-ratio="0.5" <!-- width="100" --> />
</c3-chart>
```

## Stacked Bar Chart
Reference: http://c3js.org/samples/chart_bar_stacked.html
```
<c3-chart type="bar">
  <c3-column key="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column key="data2" data="[130, 100, 140, 200, 150, 50]" />
  <c3-bar width-ratio="0.5" <!-- width="100" --> />
  <c3-group value="['data1', 'data2']" />
  <c3-y-line value="0" />
</c3-chart>
```
```
<c3-chart type="bar">
  <c3-series key="data1" data="[30, 200, 100, 400, 150, 250]" group="data1and2" />
  <c3-series key="data2" data="[130, 100, 140, 200, 150, 50]" group="data2and2" />
  <c3-bar width-ratio="0.5" <!-- width="100" --> />
  <c3-y-line value="0" />
</c3-chart>
```

## Scatter Plot
Reference: http://c3js.org/samples/chart_scatter.html
```
<c3-chart type="scatter">
  <!-- see "X Axes: Multiple Sets", above -->
  <c3-x-axis label="Sepal.Width">
    <c3-tick no-fit />
  </c3-x-axis>
  <c3-y-axis label="Petal.Width" />
</c3-chart>
```

## Pie Chart
Reference: http://c3js.org/samples/chart_pie.html
```
<c3-pie-chart>
  <!-- TODO -->
</c3-pie-chart>
```

## Donut Chart
Reference: http://c3js.org/samples/chart_donut.html
```
<c3-donut-chart>
  <!-- TODO -->
</c3-donut-chart>
```

## Gauge Chart
Reference: http://c3js.org/samples/chart_gauge.html
```
<c3-gauge-chart>
  <!-- TODO -->
</c3-gauge-chart>
```

## Combination Chart
Reference: http://c3js.org/samples/chart_combination.html
```
<c3-chart>
  <!-- TODO -->
</c3-chart>
```