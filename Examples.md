# Line Chart
Reference: http://c3js.org/samples/simple_multiple.html
```
<c3-chart>
  <c3-column label="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column label="data2" data="[50, 20, 10, 40, 15, 25]" />
</c3-chart>
```
```
<c3-chart>
  <c3-series label="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-series label="data2" data="[50, 20, 10, 40, 15, 25]" />
</c3-chart>
```

# Timeseries Chart
Reference: http://c3js.org/samples/timeseries.html
```
<c3-chart>
  <c3-column label="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column label="data2" data="[50, 20, 10, 40, 15, 25]" />
  <c3-column label="x" data="['2013-01-01', '2013-01-02', '2013-01-03', '2013-01-04', '2013-01-05', '2013-01-06']" />
  <c3-xs x="x" />
  <c3-x-axis type="timeseries">
    <c3-tick format="%Y-%m-%d" />
  </c3-x-axis>
</c3-chart>
```
```
<c3-chart>
  <c3-series label="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-series label="data2" data="[50, 20, 10, 40, 15, 25]" />
  <c3-x-axis type="timeseries" values="['2013-01-01', '2013-01-02', '2013-01-03', '2013-01-04', '2013-01-05', '2013-01-06']">
    <c3-tick format="%Y-%m-%d" />
  </c3-x-axis>
</c3-chart>
```

# Spline Chart
Reference: http://c3js.org/samples/chart_spline.html
```
<c3-chart type="spline">
  <c3-column label="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column label="data2" data="[50, 20, 10, 40, 15, 25]" />
</c3-chart>
```
```
<c3-chart type="spline">
  <c3-series label="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-series label="data2" data="[50, 20, 10, 40, 15, 25]" />
</c3-chart>
```

# Simple XY Line Chart
Reference: http://c3js.org/samples/simple_xy.html
```
<c3-chart>
  <c3-column label="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column label="data2" data="[50, 20, 10, 40, 15, 25]" />
  <c3-column label="x" values="[30, 50, 100, 230, 300, 310]" />
  <c3-xs x="x" />
</c3-chart>
```
```
<c3-chart>
  <c3-series label="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-series label="data2" data="[50, 20, 10, 40, 15, 25]" />
  <c3-x-axis values="[30, 50, 100, 230, 300, 310]" />
</c3-chart>
```

# Multiple XY Line Chart
Reference: http://c3js.org/samples/simple_xy_multiple.html
```
<c3-chart>
  <c3-column label="data1" data="[30, 200, 100, 400, 150, 250]" />
  <c3-column label="data2" data="[50, 20, 10, 40, 15, 25]" />
  <c3-column label="x1" values="[30, 50, 100, 230, 300, 310]" />
  <c3-column label="x2" values="[30, 50, 75, 100, 120]" />
  <c3-xs data1="x1" data2="x2" />
</c3-chart>
```
```
<c3-chart>
  <c3-series label="data1" data="[30, 200, 100, 400, 150, 250]" x="x1" />
  <c3-series label="data2" data="[50, 20, 10, 40, 15, 25]" x="x2" />
  <c3-x-axis id="x1" values="[30, 50, 100, 230, 300, 310]" />
  <c3-x-axis id="x2" values="[30, 50, 75, 100, 120]" />
</c3-chart>
```

```
<c3-chart>
  <c3-series label="data1" data="[{x: 10, y:30}, {x: 30, y:200}, {x: 45, y:100}, {x: 50, y:400}, {x: 70, y:150}, {x: 100, y:250}]" />
  <c3-series label="data2" data="[{x: 30, y:20}, {x: 50, y:180}, {x: 75, y:240}, {x: 100, y:100}, {x: 120, y:190}]" />
</c3-chart>
```

# Line Chart with Regions
Reference: http://c3js.org/samples/simple_regions.html
```
<c3-chart>
  <!-- TODO -->
</c3-chart>
```

# Step Chart
Reference: http://c3js.org/samples/chart_step.html
```
<c3-chart>
  <!-- TODO -->
</c3-chart>
```

# Area Chart
Reference: http://c3js.org/samples/chart_area.html
```
<c3-chart>
  <!-- TODO -->
</c3-chart>
```

# Stacked Area Chart
Reference: http://c3js.org/samples/chart_area_stacked.html
```
<c3-chart>
  <!-- TODO -->
</c3-chart>
```

# Bar Chart
Reference: http://c3js.org/samples/chart_bar.html
```
<c3-chart>
  <!-- TODO -->
</c3-chart>
```

# Stacked Bar Chart
Reference: http://c3js.org/samples/chart_bar_stacked.html
```
<c3-chart>
  <!-- TODO -->
</c3-chart>
```

# Scatter Plot
Reference: http://c3js.org/samples/chart_scatter.html
```
<c3-chart>
  <!-- TODO -->
</c3-chart>
```

# Pie Chart
Reference: http://c3js.org/samples/chart_pie.html
```
<c3-pie-chart>
  <!-- TODO -->
</c3-pie-chart>
```

# Donut Chart
Reference: http://c3js.org/samples/chart_donut.html
```
<c3-donut-chart>
  <!-- TODO -->
</c3-donut-chart>
```

# Gauge Chart
Reference: http://c3js.org/samples/chart_gauge.html
```
<c3-gauge-chart>
  <!-- TODO -->
</c3-gauge-chart>
```

# Combination Chart
Reference: http://c3js.org/samples/chart_combination.html
```
<c3-chart>
  <!-- TODO -->
</c3-chart>
```