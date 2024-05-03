# Overview
[[assets/Expression.png]]
*The Expression Heatmap*

Heatmapper is a Shiny Application that borrows much of its design from the previous, R-Based iteration. All the applications are structured similarly, with three important parts:
1. The Navigation Bar. At the top of the window, the Navigation Bar holds a collection of links to the other projects, alongside a link to this About Wiki. Application links open in the same tab to speed up loading, with the about page being opened in a separate tab. 
2. The Main Tab. The center and focus of the application, where the Heatmap is displayed, the Table to the underlying data can be inspected and modified, and any other functionalities can be displayed (Such as Expression’s Dendrogram tabs).
3. The Sidebar. On the left of the window, the Sidebar holds all the functionality for selecting examples, uploading files, and all the settings that can be configured for whatever is currently selected in the Main Tab. 

## Column Filtering
For most of the applications, Heatmapper will try to intelligently choose columns based on a simple white/black listing scheme. When input is provided, Heatmapper will look within the data for column names associated with values such as *Names*, *Values*, or *Dates*, and will remove columns that don’t match what is requested (For example, if looking for a *Names* Column, Heatmapper will exclude column names such as “Longitude”). These values are then presented in the Sidebar, so that the user can make manual changes, or change which column should be used if there are multiple candidates. For more information about this filtering, check the [Source Code](https://github.com/WishartLab/heatmapper2/blob/main/shared/shared.py#L52)

Filtering also ignores the order of columns, which means the internal ordering of data does not matter. Heatmapper will look for a Name column, but it does not need to be the first, second, X column unless explicitly specified in [Format](https://github.com/WishartLab/heatmapper2/wiki/Format)
## Tables
[[assets/Table.png]]
*The Table for Example 1 of the Expression Heatmap*

Almost all of the applications within Heatmapper use tables are their inputs. These are internally stored as `pandas.DataFrames`, which means that they can be sourced from either comma-spaced values, tab-separated values, excel spreadsheets, or any format that can be parsed by `pandas.read_table`. These tables can then be investigated within the *Table* tab. Most of the tab is populated with the table itself, which can be scrolled through as expected; however, the table can also be modified via the controls above the tab:
* The *Row* input specifies which row the column to modify is located (With the first row being the zeroth row). The *Column* input operates identically.
* The *Value* input is where the new value for the cell should be input. The value in brackets shows the current value to help with orientation.
* The *Datatype* input specifies what kind of type the input in *Value* should be interpreted as. Internally, there are three types of data that can be stored within a table: *Integers*, which are whole numbers, *Floating-Point Numbers*, which are decimal numbers, and *Strings*, which are names and other non-numerical values. It’s important to select the correct type, as storing a value as string where a number was expected can cause Heatmapper to raise an error. The choice between Integers and Floats largely depends on the dataset, but Heatmapper is usually smart enough that it doesn’t matter.
* The *Update* button will commit the currently provided Value into the cell at the Row and Column specified. This change is immediate.
* The *Reset* button will return the table to the state it was when originally uploaded, undoing any changes made within Heatmapper itself. This change is immediate and cannot be undone.

## Global Settings
Many of the applications share settings in the Sidebar, which will be discussed in this section. The most important is the Upload/Example inputs, found at the top of the Sidebar. It consists of several components, some of which are conditionally:
* The *Data Format* link will take you to this About Wiki, where expected data formats are outlined in [Format](https://github.com/WishartLab/heatmapper2/wiki/Format).
* The *Source File* input defines whether you want to use an Example Input, or you want to upload your own data to Heatmapper. 
	* When *Example* is chosen, there is a input to select a specific example, alongside an *Info* hyperlink to provide information about that specific example. In a WebAssembly environment, these files are fetched from online; in a Python environment, they are fetched locally.
	* When *Upload* is chosen, a file-upload input is provided. These dialogues filter allowed files based on supported file extensions (IE `.csv`, `.txt`, etc). If your file is not showing up, it has an incompatible extension. It is usually possible to override this, but there may be unexpected behavior.

Additionally, there is also a *Download Table* button, that allows you to download the currently loaded input table as `download.csv` You may need to change the extension of this download to match the corresponding type. To download the heatmap itself, simply right-click the figure, and select “Save Image As” to download the figure as a `.png`.

# Expression

## Interactive
[[assets/Expression.png]]
*The Expression Heatmap*

Expression hosts numerous different settings that modifies the output visualization:
* *Names* specifies the column used for naming. It is often either NAME or UNIQID (In many cases, you can change between these if you want a more verbose name on the heatmap axis).
* *Clustering Method* defines the Clustering Method used to group the entries in the input. For more information, see [Here](https://docs.scipy.org/doc/scipy/reference/generated/scipy.cluster.hierarchy.linkage.html#scipy.cluster.hierarchy.linkage)
* *Distance Method* defines the Distance Metric to use. For more information, see [Here](https://docs.scipy.org/doc/scipy/reference/generated/scipy.cluster.hierarchy.linkage.html#scipy.cluster.hierarchy.linkage)
* *Text Size* defines the size of the text on the axis of the heatmap. 
* *Scale Type* specifies whether values in a respective cell should be normalized to either its Row, Column, or None.
* *Interpolation* defines the interpolation algorithm to apply to the figure. This can cause values to bleed together, which may not be wanted.  For more information, see [Here](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.imshow.html)
* *Color Map* defines the color scheme used to visualize the data. 
	* If “Custom” is chosen, Heatmapper will offer three input drop downs to select a Low, Middle, and High color respectively.
* *Heatmap Features* defines what visibility features should be displayed on the main figure.

## Dendrogram
[[assets/Dendrogram.png]]
*Row Dendrogram for Example 1 of the Expression Heatmap*

The Expression Heatmap has two additional entries in the Main Tab: *Row Dendrogram* and *Column Dendrogram*. These display the respective dendrogram’s that are affixed to the main figure’s axis.
* *Dendrogram Orientation* defines the orientation of figure. 

# Pairwise
[[assets/Pairwise.png]]
*The Pairwise Heatmap*

Pairwise has numerous toggle settings, some of which only apply to certain input types and modes:
* *Matrix Type* defines what kind of visualization to output. Choices include either *Distance* or *Correlation*. 
	* If *Distance* is selected, there is an input to provide the *Distance Method* used to calculate the distances between values. See [Here](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.pdist.html)
	* If *Correlation* is selected, there is an input to provide the *Correlation Method* used to calculate the correlation between values. See [Here](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.corr.html)
* *Text Size* defines the size of the text on the axis of the heatmap.
*  *Interpolation* defines the interpolation algorithm to apply to the figure. This can cause values to bleed together, which may not be wanted.  For more information, see [Here](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.imshow.html)
* *Color Map* defines the color scheme used to visualize the data. 
	* If “Custom” is chosen, Heatmapper will offer three input drop downs to select a Low, Middle, and High color respectively.
* *Heatmap Features* defines what visibility features should be displayed on the main figure.
	* The *Data Labels* feature displays the associated value for *each point* on the Heatmap. For large data files, this can be a taxing operation, and likely ineligible to read. 
* *PDB Chain* is used only when the input file is a PDB file, and defines which Chain within the file should be displayed. See [Here](https://biopython.org/docs/1.75/api/Bio.PDB.PDBParser.html?highlight=get_structure#Bio.PDB.PDBParser.PDBParser.get_structure)
* *K-Mer Length* is used only when then input file is a FASTA file, and defines K.  See [Here](https://github.com/WishartLab/heatmapper2/blob/21c0439d13c3a02f41db66572ab3cba2226eccd3/pairwise/src/app.py#L45)
# Image
[[assets/Image.png]]
*The Image Heatmap*

Image only has a single mode of visualization, so the follow settings apply universally:
* *Text Size* defines the size of the text on the axis of the heatmap.
* *Heatmap Opacity* defines the opacity of the heatmap overlain on the underlying image. Lower values make the background image more visible.
* *Color Map* defines the color scheme used to visualize the data.
* *Contour Algorithm* defines the algorithm used to generate the contours of the heatmap. See [Here](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.contourf.html)
* *Spline Interpolation* defines the method that takes the original data of $X \times Y$ and converts it into a square with shape defined by the *Smoothing Input*. See [Here](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.interp2d.html)
* *Line Style* defines how the lines for each contour are rendered. See  [Here](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.contourf.html)
* *Number of Levels* defines the number of contour levels generated. Higher numbers create more refined contours.
* *Smoothing* defines a value to which input is interpolated, in order to add more detail in the absence of data in the input. Heatmapper interpolates input data to reach the size defined by this variable, which helps with visualization. 
* *Heatmap Features* defines what visibility features should be displayed on the main figure.
# Geomap
[[assets/Geomap.png]]
*The Geomap Heatmap*

Geomap has two modes of visualization, static or temporal, with some changes between each:
* *Specify a GeoJSON File* defines the source for the `.geojson` that is used to lookup locations and their coordinates. If *Provided*, a drop-down input is shown to select a `.geojson` provided by Heatmapper. If data has a corresponding `.geojson`, *Upload* provided a file-upload to use instead.
* *Temporal Choropleth* defines whether the input should be interpreted as data over time, which can be navigated with a time slider embedded into the map. The input semantics of Temporal Choropleths can differ from regular choropleths, consult [Format](https://github.com/WishartLab/heatmapper2/wiki/Format) for details
* *Key* specifies the column name Heatmapper will use to determine names, associated with values with the `.geojson`. These values must match; the *GeoJSON* tab on the Main Tab provides a immutable table of the names within the latter, which can be used to modify the values in input via the *Table* tab.
* *Value* specifies which column has the data that should be plotted. If *Temporal Choropleth* is specified, and the data does not have an associated Temporal column, this value is disregarded.
* *Map Type* determines the underlying map type. OpenStreetMap is map used in the original Heatmapper, where CartoDB is a more modern,  grayscale map type.
* *Color Map* defines the color scheme used to visualize the data.
* *Heatmap Opacity* defines the opacity of the heatmap overlain on the underlying image. Lower values make the background image more visible.
* *Number of Colors* defines how many colors should be used in the Heatmap. In essence, this controls the number of bins that data is put into.
* *Range of Interest* defines a minimum and maximum bound to which data in the input will be disregarded if it falls below or above respectively. Note that for Temporal Choropleth’s, these values are applied universally, even if these is a unique column for time stamp.
* *Download Heatmap* will generate an HTML version of the map that can be locally downloaded. 
# Geocoordinate
[[assets/Geocoordinate.png]]
*The Geocoordinate Heatmap*

Geocoordinate, like Geomap, has both a static and temporal visualization, which changes the functionality and what some settings do:
* *Temporal Heatmap* will treat input as values over time. The map will have a player that allows for time to visualized like a video, where controls for rewinding, stopping, playing, and setting FPS can be defined. There are some difference in file format between normal Geocoordinate input, and temporal geocoordinate input outlined in [Format](https://github.com/WishartLab/heatmapper2/wiki/Format).
* *Uniform Values* determines whether Geocoordinate will use an associated Value column for each data-point, or will assign a uniform value to all data-points. This can be useful is Geocoordinate is incorrectly assigning a column to value data-points, or where no value column exists. If Geocoordinate cannot determine a value column, it will force-enable this option.
* *Scale Intensity with Zoom* will switch the rendering method from a dynamic method where intensity changes based on zoom level, to a static image raster placed atop the map. Temporal heatmaps are unaffected. 
* *Value Column* specifies which column in the input data has the associated values for each longitude, latitude pair. 
* *Map Type* determines the underlying map type. OpenStreetMap is map used in the original Heatmapper, where CartoDB is a more modern,  grayscale map type.
* *Heatmap Opacity* defines the opacity of the heatmap overlain on the underlying image. Lower values make the background image more visible.
* *Size of Points* defines how large each point on the map are visualized. 
* *Blurring* defines how much points within a similar location bleed into one another. This can make the heatmap appear more homogeneous, rather than being made up of individual points. 
* *Range of Interest* defines a minimum and maximum bound to which data in the input will be disregarded if it falls below or above respectively. Note that for Temporal Heatmap’s, these values are applied universally, even if these is a unique column for time stamp.
* *Download Heatmap* will generate an HTML version of the map that can be locally downloaded. 
# 3D
[[assets/3D.png]]
*The 3D Heatmapper*

3D has two modes of operation, one when working with a table of values, and another with textures.
* *Heatmap Opacity* defines the opacity of the Heatmap, only applicable to table input.
* *Number of Colors* defines how many colors are used in the Heatmap, essentially defining the number of bins, only applicable to table input. 
* *Color Map* defines the color scheme used to visualize the data, only applicable to table input
* *Style* dictates how to render the model. 
* *Heatmap Features* defines optional features that can modify the appearance of the model.

# Spatial

One important deviation across all of Spatial’s visualization is that the *Download Table* button will save user-uploaded files into a single `h5ad` file, that can be re-read by Heatmapper at a later date. Importantly, calculations, such as centrality scores and co-occurrence, are saved into this file, which means subsequent loads of the application with this file will not need to re-compute these values. 

## Interactive
[[assets/Spatial.png]]
*The Spatial Heatmapper*

Spatial has numerous different visualizations, with a wealth of functionality for each type. The *Interactive Tab* contains the most settings:
* *Static* is the statistic to be calculated. Options include:
	* Moran’s I auto-correlation: See [Here](https://en.wikipedia.org/wiki/Moran%27s_I)
	* Geary’s C auto-correlation: “A measure of spatial auto-correlation that attempts to determine if observations of the same variable are spatially autocorrelated globally". See [Here](https://en.wikipedia.org/wiki/Geary%27s_C)
	* Sepal Score: “Simulates a diffusion process to quantify spatial structure in tissue.” See [Here](https://academic.oup.com/bioinformatics/article/37/17/2644/6168120)
* *Permutations* defines the number of permutations for the permutation test. See [Here](https://squidpy.readthedocs.io/en/stable/api/squidpy.gr.spatial_autocorr.html)
* *P-Value Distribution* defines whether to use two-tailed or one-trailed p-values. See [Here](https://squidpy.readthedocs.io/en/stable/api/squidpy.gr.spatial_autocorr.html)
* *Correlation Method* defines the correlation method used. See [Here](https://www.statsmodels.org/stable/generated/statsmodels.stats.multitest.multipletests.html#statsmodels.stats.multitest.multipletests)
* *Annotation Keys* defines which key is used for annotation within the variables/genes. See [Here](https://squidpy.readthedocs.io/en/stable/api/squidpy.pl.spatial_scatter.html)
* *Color Map* defines the color scheme used to visualize the data.
* *Shape* defines whether the shape of the individual points on the heatmap.
* *Image Opacity* defines the opacity of the underlying image behind the data.
* *Data Opacity* defines the opacity of the data rendered on top of the image.
* *Heatmap Features* defines optional features that can modify the appearance of the heatmap.

## Centrality Scores
[[assets/Centrality.png]]
*Closeness Centrality computed for Example 1*

Centrality Score has one major setting to determine which score is visualized:
* *Score* defines which score is displayed. Options include:
	* *Closeness Centrality*: measure of how close the group is to other nodes.
	* *Average Clustering*: measure of the degree to which nodes cluster together.
	* *Degree Centrality*: fraction of non-group members connected to group member
See [Here](https://squidpy.readthedocs.io/en/stable/api/squidpy.gr.centrality_scores.html)

## Ripley’s Function
[[assets/Ripley.png]]
*Ripley’s L-Function computed for Example 1*

Ripley’s have two settings to determine which function is used, and the metric to compute it:
* *Function* defines which function should be used. Options include:
	* *L*: “[A] descriptive statistic for detecting deviations from spatial homogeneity.” See [Here](https://en.wikipedia.org/wiki/Spatial_descriptive_statistics#Ripley's_K_and_L_functions)
	* *F*: "Works by analyzing the distance _to_ points in the pattern from locations in empty space." See [Here](https://geographicdata.science/book/notebooks/08_point_pattern_analysis.html)
	* *G*: “Summarizes the distances between each point in the pattern and its nearest neighbor.” See [Here](https://geographicdata.science/book/notebooks/08_point_pattern_analysis.html)
* *Distance Method* defines the Distance Metric to use. For more information, see [Here](https://docs.scipy.org/doc/scipy/reference/generated/scipy.cluster.hierarchy.linkage.html#scipy.cluster.hierarchy.linkage)

## Co-Occurrence
[[assets/Occurrence.png]]
*Co-Occurrence computed for Example 1*

Co-Occurrence has two different forms of visualization:
* *Graph Type* defines whether to visualize co-occurrence in a scatter plot, or in a line plot.
	* If *Line* is selected, the *Cluster* will need to be defined.
* *Distance Interval* defines the interval at which co-occurrence is computed. See [Here](https://squidpy.readthedocs.io/en/stable/api/squidpy.gr.co_occurrence.html)
* *Splits* defines the number of splits in which to divide spatial coordinates. Leaving it at $0$ will tell Heatmapper to automatically choose a sensible value. See [Here](https://squidpy.readthedocs.io/en/stable/api/squidpy.gr.co_occurrence.html)