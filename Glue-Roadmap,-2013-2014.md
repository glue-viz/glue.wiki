## Vision Statement:

Let’s make Glue the premiere environment for exploratory data analysis in Python.

## Glue’s Current Strengths

Glue provides an interactive layer on top of standard matplotlib plots, adding “linked-view” functionality found in projects like Tableau, Spotfire, GGobi, and DataDesk. With Glue, it is very easy to “drill down” into interesting regions of multidimensional data by lassoing regions of parameter space with the mouse.

Glue generalizes the notion of linked views to multiple files. User’s can specify (and even write functions for) functional relationships between different files (for example, spatial data in different coordinate systems in two datasets). Glue uses these links to overlay visualizations of multiple files, apply subset selections to multiple files at once, etc.

Glue is written in Python, and integrates well with Python-based data analysis workflows. User’s need not choose between pure GUI-driven or pure console-driven analysis with Glue.

## Glue’s Current Weaknesses

Aspects of the UI are still non-intuitive. While the ability to link data across files is Glue’s main asset, the interface for defining and editing these connections is confusing. Glue provides very little feedback when links are missing or mis-specified, leaving users guessing. 

Glue relies on Qt for all of it’s GUI functionality. Installing this dependency is non-trivial. 

Glue uses matplotlib as it’s plotting engine. Matplotlib becomes a performance bottleneck when visualizing point-data with >~100K points.

Glue doesn’t provide any quantitative analysis functionality (e.g. model fitting, source identification, classification).

Glue’s most-requested feature is the ability to export the current state to a human-readable, executable python script. Such functionality would make insights derived from Glue more reproducible. Such functionality requires an interface for “driving” Glue’s interactive features from the command line, which doesn’t exist.

The Python community is rapidly converging on the IPython html notebook as the preferred environment for using Python. Glue’s UI does not embed in the notebook. This would require an alternative JavaScript frontend.

The Glue documentation needs to be fleshed out, to draw in new users.

## Path Forward
All problems can be solved by another layer of indirection

Fortunately, many of these problems can be addressed simultaneously by a few architectural improvements. Below is a proposed task list for Glue development over the next ~12-24 months. I’ve included estimated (interpret: mostly made up) time commitments for a single developer.

### UI Improvement (1 month)

We need to invest effort into making data linking as intuitive as possible. We should conduct more user interviews, to see how users get tripped up when linking data. We should show the current data links graphically, and provide helpful error messages when the linking behaves unexpectedly.

We should also flesh out the online documentation, and make it easy for users to open a relevant help page from within Glue itself. When Glue runs into a problem, users should be easily able to send a quick error report to glue.viz@gmail.com.
 
### The Command pattern (2 months)

We should create a set of lightweight Command objects, which encapsulate the various user interactions that Glue supports. 

We should refactor Glue so that user interactions generate these commands, which a “Command processor” then translates into the lower-level method calls that Glue currently uses to respond to interaction. This reorganization will have no immediate impact on how Glue works, but should make several of the following tasks much easier.

### The Scripting Layer (1 month)

With the command infrastructure in place, we can define a user-friendly interface for driving Glue from the python prompt. This should be easy to implement, since most methods will create a few command objects and send them to the command processor.

### Export to Script  (3 months)

The scripting layer generates Commands to drive Glue. We can build an “inverse” layer that translates Commands back into scripting layer calls. Then, by keeping a log of commands generated during a Glue session, this translator can reproduce a script which uses the scripting layer to recreate Glue’s state. 

There are other projects that we should research, to implement this idea properly. In particular, the ChIPS developers (http://cxc.harvard.edu/chips4.4/index.html) use this approach extensively, and have put thought into how to simplify the list of commands to produce concise scripts.

### Enhanced Data Cube Functionality (1 month)

Glue replicates ds9’s basic cube functionality (i.e., 2D slices with a slider). Other tools like Gaia provide functionality that Glue would benefit from:

-  The ability to collapse a cube along different axes to make moment maps, velocity dispersion maps, etc. This integration can be along the entire axis, or on a subset of channels

- The ability to extract and visualize spectra along particular lines of sight

- A viewer for 3D rendering of data cubes (we have a demo for this that we should flesh out)

There is the potential here to collaborate with the astropy people who are thinking about GUIs for spectral analysis.


### Basic Analysis (2 months)

Glue’s main strength is exploratory, qualitative data exploration. However, many users want to do basic quantitative analysis with a GUI. We should consider a way to accommodate some of these analyses -- especially those that fit in with Glue’s central process of drilling down into data. Here’s an example list

1) Extracting line profiles or spectra in images and data cubes.
2) Basic regression / classification on point data, with the ability to flag outliers as new subsets
3) The ability to annotate visualizations with labels, lines, model fits, etc.

We should strive to make this analysis code modular and pluggable -- this code should not increase the complexity of the core Glue code, and cannot compromise the maintainability of Glue’s core functionality. The Ginga project might provide design inspiration here.

### Javascript Widgets and IPython notebook integration (6 months)

Version 1.3 of Matplotlib introduces the WebAgg backend, which provides a way to embed interactive matplotlib figures in the browser. Within the next few months, this functionality will be connected the IPython notebook itself. At this point, it will be possible to start porting some of Glue’s functionality into JavaScript widgets embedded in IPython notebooks.

This process can happen incrementally. We should think about how to simplify the monolithic, full-screen Qt UI into smaller standalone pieces (for example, a single plot) that a user could embed into the notebook. This better fits the style of the notebook, and will also suggest a simpler, more atomic organization for the Qt code.

With a sufficiently functional JavaScript UI, Qt becomes an optional dependency that users need not install to use Glue.

### Performance enhancements (2 - 6 months)

There are several parallel approaches to push Glue towards higher performance.

First is to invest in making matplotlib faster (as discussed at the recent Matplotlib BOF). There are several performance bottlenecks that could be improved in matplotlib. Matplotlib is modular enough that several of these solutions could be developed in Glue and added to matplotlib at import time. These could then be pushed upstream and incorporated into the matplotlib codebase.

The second approach is to create a smarter data extraction layer in Glue, such that instead of rendering million-point scatter plots (which are often overcrowded anyways), we plot a smaller amount of data more intelligently. This extraction layer would request data at a certain resolution, and receive more modest datasets to visualize. For example, zoomed-out scatter plots can represent unresolved clusters of points as single larger points (Think Google Heatmaps). This paradigm would also provide a protocol for sending data to Glue from other (potentially large) data sources (like databases, or simulation data loaded with yt)

We should also add the ability to disable auto-updating on plot windows, with “refresh” buttons to manually update a plot. Other programs (like VisIT) rely on this to avoid becoming unresponsive.

### Timeline

For the most part, these tasks could be tackled in any order (and broken up into sub-tasks that are implemented in pieces). The only “prerequisite” tasks are the “Command” project and the first part of the UI redesign -- these are likely to have the biggest impact on the internal API that Glue uses, and these should be tackled early on. The other tasks are all mostly standalone.


