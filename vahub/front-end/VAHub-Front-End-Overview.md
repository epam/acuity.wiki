VAHub front end application can be found in `<vahub-root>/boot/src/main/webapp` directory.  
The application runs on the Angular framework.


## Basic Technologies
Below is the list of libraries and technologies used in the project.  
You may explore their manuals beforehand to better understand project source code.  

Basics
* [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
* [JavaScript](https://javascript.info/)
* [CSS](https://developer.mozilla.org/en-US/docs/Learn/CSS)

Main Libraries
* [Angular](https://angular.io/docs) 
* [TypeScript](https://www.typescriptlang.org/)

Testing
* [Jasmine](https://jasmine.github.io/pages/getting_started.html)

State Management
* [RxJs](https://rxjs-dev.firebaseapp.com/guide/overview)
* [NgRx](https://ngrx.io/docs)
* [Immutable](https://immutable-js.github.io/immutable-js/docs/#/)
* [Reselect](https://github.com/reduxjs/reselect)

UI
* [D3](https://github.com/d3/d3/wiki)
* [ag-Grid](https://www.ag-grid.com/angular-more-details/)

CSS preprocessor
* [Stylus](https://stylus-lang.com/)

Utils
* [Lodash](https://lodash.com/docs/)

## Project Terminology and Abbreviations

### Abbreviations
**AE** — Adverse Events plugin  
**DoD** — Details on Demand component at the bottom of the plugin page. The component shows details for data points selected on the plot (to select you may click on a data point or draw a selection rectangle on a plot)

### Plugin
Plugin is a separate page that shows a particular visualization of the selected dataset. Plugins are shown on the application left side bar. Examples of plugins are: "Population Summary", "Adverse Events", "Respiratory", "Timeline".

### Trellising
Trellising is a technique of rendering series of similar graphs or charts using the same scale and axes, allowing them to be easily compared. It uses multiple views to show different partitions of a dataset. Example of trellis charts:  
  
![Trellising Example](uploads/images/vahub/front-end/trellising.png)

## Project Code Organization
All project source files are located in the `/src` directory.  
`/src` directory top-level folders:
* `/app`  - project source code
* `/assets` - project assets (images)
* `/environments` - environment configuration files

The contents of these directories are described below.
  
### /app
Contains project source code. The most part of the application logic resides in directories `/common` and `/plugins`.  

Below is the list of `/app` inner directories and description of their contents.

| Name | Description |
| ---  | --- |
|/about<br/>/home<br/>/manual<br/>/support| directories with respective page components (*About*, *Home*, *Manual*, *Support*) |
|/studyselection<br/>/studylist<br/>/studylistcontrols| directories with components for study selection (used on the start page) |
|/common         | components/directives/pipes/services etc used by more then one component/service;<br/>contains `/trellising` directory and [Trellising Component](/vahub/front-end/VAHub-Front-End-Trellising-Component) responsible for displaying all plots in the system |
|/configuration  | configuration service used to fetch environment settings (see [TODO: VAHub Branding](./VAHub-Branding))  |
|/data           | services for fetching data from the back end using HTTP requests<br/>organized by \<plugin name\>/\<plot type\><br/>(see [State Management and Data Retrieval](./VAHub-State-Management-and-Data-Retrieval)) |
|/filters        | all code related to filtering component and filtering functionality<br/>(see [TODO: Filtering Architecture Overview]()) |
|/nav            | navigation components (top navigation bar, left side navigation bar with plugins list, on-screen help)|
|/plugins        | components for rendering [plugins](/vahub/front-end/VAHub-Front-End-Plugins) |
|/resolvers      | router resolvers (see [Angular Docs: Angular Router Resolve](https://angular.io/api/router/Resolve)) |
|/security       | services for checking user permissions for viewing a dataset |
|/session        | services for user authentication and session maintenance<br/>(see [Authentication and Security](/vahub/front-end/VAHub-Front-End-Authentication-and-Security)) |

### /assets
Contains project assets (images). Child directories are:
* `/images`- common project images
* `/dECMT images` - branding images

### /environments
Angular auxiliary directory with config files for different environments (see [Angular Docs: Configuring application environments](https://angular.io/guide/build#configuring-application-environments))

## See also
* [Front End Arhitecture](/digital-ECMT/acuity-docker/wiki/VAHub-Front-End-Architecture)
* [Front End Plugins](/digital-ECMT/acuity-docker/wiki/VAHub-Front-End-Plugins)
* [Authentication and Security](/digital-ECMT/acuity-docker/wiki/VAHub-Front-End-Authentication-and-Security)
* [State Management and Data Retrieval](/digital-ECMT/acuity-docker/wiki/VAHub-State-Management-and-Data-Retrieval)
* [Trellising Component](/digital-ECMT/acuity-docker/wiki/VAHub-Front-End-Trellising-Component)
* [Vahub Charts](/digital-ECMT/acuity-docker/wiki/vahub-charts)
