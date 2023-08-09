Trellising component (`<trellising-component>`) encapsulates all trellising and plot rendering logic. The majority of VAHub plugins tabs visualize data with the help of this component. Trellising component code and related logic reside in the `/src/app/common/trellising` directory.


## Component structure
Trellising component consists of a set of sub-components, each responsible for a particular trellising control:  
* ['GridComponent'](./trellising/VAHub-Front-End-Trellising-Grid-Component) displays trellised plots
* 'TrellisingLegendComponent' is responsible for showing summary with plots legends
* 'YZoomComponent' and 'XZoomComponent' are displaying gray vertical and horizontal sliders responsible for zoom and offset
* 'YAxisLabelComponent' ('NewYAxisLabelComponent') and 'XAxisLabelComponent' ('NewXAxisLabelComponent') display labels and settings controls for Y and X axis. Using 'New...' prefix is explained later in section [New Approach Tabs and Old Approach Tabs](#new-approach-tabs-and-old-approach-tabs)
* 'DetailsOnDemandComponent' is responsible for showing DoD data for currently selected data points
* 'TrellisingPaginationComponent' allows navigation between pages with charts

![Trellising Component Structure](uploads/images/vahub/front-end/trellising-component-structure.png)  
[Trellising Component Structure.svg](uploads/images/vahub/front-end/trellising-component-structure.svg)

## Trellising Store

Trellising store is a data source for all plots displayed on the plugin tabs.
For each tab there is a corresponding 'TabRecord' entity with tab settings. It is persisted in the store in `store.trellisingReducer.tabs[tabId]`. The initial state of trellising store is set up in 'buildInitialStore()' method of 'TabStoreUtils' class (see `/src/app/common/trellising/store/utils/TabStoreUtils.ts`). For a complete list of tab settings see 'TabRecord' class in `/src/app/common/trellising/store/ITrellising.ts`.

All routines for the trellising store are located at `/src/app/common/trellising/store`.  
* `/actions` contains a class for creating actions ('TrellisingActionCreator') and a file with a list of available actions (TrellisingActions.ts)
* `/dispatcher` contains a class for dispatching actions ('TrellisingDispatcher').
    Trellising store actions are dispatched either by 'Trellising' class (see `/src/app/common/trellising/store/Trellising.ts`) also referred to as 'TrellisingMiddleware' or by 'TrellisingDispatcher' (see `/src/app/common/trellising/store/dispatcher/TrellisingDispatcher.ts`). When actions are dispatched through 'Trellising' class, additional steps are performed: for example, some data-fetching requests are sent to the backend 
* `/observable` contains class 'TrellisingObservables' that provides values from trellising store as observables (public properties) or as regular values using latest store state (public methods with 'getCurrent...' or 'get...' prefix)
* `/reducer` contains TrellisingReducer.ts with 'TrellisingReducer' class which process trellising-related actions and selectors for trellising store (see [reselect](https://github.com/reduxjs/reselect))

## Fetching Data from Back End

Data-fetching routines for trellising are implemented in the 'DataService' class (see `/src/app/common/trellising/data/DataService.ts`). Most methods of this class are relayed to 'BaseChartsHttpService' subclasses responsible for data fetching for a particular plugin tab. The picture below shows classes used for several plugins ('Exacerbation', 'BioMarkers', 'Population'):  

![Class Diagram: Implementation of 'BaseChartHttpService' for 'Exacerbations' and 'Population' plugins](uploads/images/vahub/front-end/base-chart-http-service.png) 

The concrete service responsible for HTTP calls to the back-end is selected by 'HttpServiceFactory' class (see `/src/app/data/HttpServiceFactory.ts`) and depends on TabId. The picture below shows example of getting plot data:  

![Sequence Diagram: Getting Plot Data](uploads/images/vahub/front-end/sequence-diagram-getting-plot-data.png) 

All 'BaseChartsHttpService' subclasses are stored in the `/src/app/data` directory and grouped in directories by plugin names: e.g. 'ExacerbationsBarLineChartHttpService' and 'ExacerbationsLineChartHttpService' classes reside in  `/src/app/data/exacerbations` directory.  

## New Approach Tabs and Old Approach Tabs
ACUITY project functionality has been evolving for a long time and at some point it became clear that it needs another approach for data storage and processing.<!-- //TODO: add description of what has been done --> The new approach introduced significant changes not only in the database layer, but also in the API provided by the back end. The changes were introduced gradually tab by tab. At the moment the switch to the new approach is not finished. That's why in the front end code you may see logic that checks if a plugin tab was switched to the new approach or not and depending on the result different components/different logic is used.  

For example, you may see it in the following places:
* 'Trellising' class  
    applies different side-effects for the same trellising actions depending on new approach flag (e.g. `resetAction` or `trellisResetAction$`, `updatePageAction` or `trellisUpdatePageAction$` etc)  
* 'TrellisingComponent' component  
    uses different components depending on new approach flag (`trellis-yaxis` or `new-trellis-yaxis`, `trellis-xaxis` or `new-trellis-xaxis`)
* 'BaseChartsHttpService' class  
    getData() and getPlotData() methods, getSelectionDetail() and getSelection() methods
* [TBA]

## See also
* [Grid Component](./trellising/VAHub-Front-End-Trellising-Grid-Component)
* [Plot Component](./trellising/VAHub-Front-End-Trellising-Plot-Component)
