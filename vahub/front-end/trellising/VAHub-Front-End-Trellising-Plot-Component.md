Plot component (`<trellising-plot>`) shows plot of a particular type.  
A type of chart the component will show is specified in the property 'plotType' of 'plot' input parameter. 

Possible plot type values are listed in the 'PlotType' enum in `/src/app/common/trellising/store/ITrellising.ts`.
See table with illustrations of plot types below.

A particular plot's 'plotType' property is set on the front end side after getting plot data from the server. Each plugin tab has its own class responsible for getting plot data located in `/src/app/data` directory (see 'Fetching Data from Back End' section on [Trellising component](/vahub/front-end/VAHub-Front-End-Trellising-Component) page). You may check getPlotData() method of any of these classes to get the idea. E.g for class 'AesBarChartHttpService' you may see the following code in getPlotData() method:
```
this.http.post(path, data)
    .map((response) => {
        ...
        return {
            plotType: PlotType.STACKED_BARCHART,
            ...
        };
    })
```

Each plot type is rendered by a specific component with the help of [Highcharts](https://www.highcharts.com/docs/index) library. Plot-type-specific components can be found in the directory `/src/app/common/trellising/grid/plot/plottypes`, with subdirectories named after plot type.

|Plot type|Example tab / Illustration|
|---|---|
|BARLINECHART|Adverse Events -> AEs Over Time<br/>![Bar Line Chart Example](uploads/images/vahub/front-end/plot-types/bar-line-chart.png)|
|BOXPLOT|Respiratory -> Lung Function Measurements Over Time<br/>![Box Plot Example](uploads/images/vahub/front-end/plot-types/box-plot.png)|
|CHORD|Adverse Events -> AEs Chord Diagram<br/>![Chord Diagram Example](uploads/images/vahub/front-end/plot-types/chord.png)|
|COLUMNRANGE|Tumour Response -> Prior therapy vs. Time on compound (Beta)<br/>![Column Range Example](uploads/images/vahub/front-end/plot-types/column-range.png)|
|ERRORPLOT|Labs -> Shift Plot<br/>![Error Plot Example](uploads/images/vahub/front-end/plot-types/error-plot.png)|
|GROUPED_BARCHART|Adverse Events -> CI Event Counts<br/>![Grouped Bar Chart Example](uploads/images/vahub/front-end/plot-types/grouped-bar-chart.png)|
|HEATMAP|Oncogenic Biomarkers -> Genomic Profile<br/>![Heat Map Example](uploads/images/vahub/front-end/plot-types/heat-map.png)|
|JOINEDRANGEPLOT|Single Subject -> Renal<br/>![Joined Range Plot Example](uploads/images/vahub/front-end/plot-types/joined-range-plot.png)|
|LINECHART|Respiratory -> Exacerbations Onset<br/>![Line Chart Example](uploads/images/vahub/front-end/plot-types/line-chart.png)|
|RANGEPLOT|Single Subject -> Vitals<br/>![Range Plot Example](uploads/images/vahub/front-end/plot-types/range-plot.png)|
|SCATTERPLOT|Liver Function -> Hy's Law<br/>![Scatter Plot Example](uploads/images/vahub/front-end/plot-types/scatter-plot.png)|
|SIMPLE_LINEPLOT|Tumour Response -> TL diameters over time (Beta)<br/>![Simple Line Plot Example](uploads/images/vahub/front-end/plot-types/simple-line-plot.png)|
|STACKED_BARCHART|Population Summary -> Summary Plot<br/>![Stacked Bar Chart Example](uploads/images/vahub/front-end/plot-types/stacked-bar-chart.png)|
|WATERFALL|Tumour Response -> Waterfall plot (Beta)<br/>![Waterfall Example](uploads/images/vahub/front-end/plot-types/waterfall.png)|





## See also
* [Trellising Component](/digital-ECMT/acuity-docker/wiki/VAHub-Front-End-Trellising-Component)