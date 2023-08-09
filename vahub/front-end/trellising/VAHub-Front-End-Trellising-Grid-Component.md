Grid component (`<trellis-grid>`) shows trellised plots in a grid. Plots are shown in rows from left to right and then from top to bottom.  
Plots are displayed with the help of [Plot component](/digital-ECMT/acuity-docker/wiki/VAHub-Front-End-Trellising-Plot-Component) (`<trellising-plot>`).

![Grid Component Structure](uploads/images/vahub/front-end/trellising-grid-structure.png)  
[Grid Component Structure.svg](uploads/images/vahub/front-end/trellising-grid-structure.svg)  

Component inputs:
* **tabId**: TabId  
    current plugin tab id
* **limit**: number  
    maximum plots shown on grid  
    this value is taken from trellising store and set up in paginationLimit() method from TabStoreUtils class
* **actualLimit**: number  
    actual maximum number of plots shown on grid (see actualLimit() method in PagesService class)
* **columnLimit**: number  
    the number of columns per row. This value is taken from tabStore and has a default value 2 set in TabRecord, except for 'Population' plugin with a value of 1
* **columns**: number  
    actual number of columns to display (see actualColumns() method in PagesService class)
* **plots**: List<IPlot>  
    a list of plots to display taken from trellising store
* **trellisDesign**: TrellisDesign  
    a trellising approach applied to the plots
    can be one of TrellisDesign enum values (see TrellisDesign in ITrellising.ts)<!-- TODO: add trellis designs description -->
* **height**: number
    total grid height; the height will be split equally between grid rows

The number of grid rows to display is calculated using 'actualLimit' and 'columns' parameters

## See also
* [Trellising Component](/digital-ECMT/acuity-docker/wiki/VAHub-Front-End-Trellising-Component)
* [Plot Component](/digital-ECMT/acuity-docker/wiki/VAHub-Front-End-Trellising-Plot-Component)