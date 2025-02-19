> [!WARNING]  
> GitHub uses cookies to provide services and site functionality. For more information, see the [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).  
<br>

# Heatmapper 2

Welcome to the Heatmapper Documentation! This documentation refers to [Heatmapper 2](https://wishartlab.github.io/heatmapper2). If you’re using the older, R-Based Heatmapper hosted at [http://heatmapper.ca](http://heatmapper.ca), you should looked [here](http://heatmapper.ca/about/instructions/) for relevant information.

If you’ve used the legacy Heatmapper, you may want to look at [Running](https://github.com/WishartLab/heatmapper2/wiki/Running) to see what’s new between versions, or if you want to better understand the core technologies used by the project. In summary, there are three ways to run Heatmapper:
1. As a Web-Assembly, Client-Side application run in your browser, hosted at https://heatmapper2.ca
2. As a PyShiny, Server-Side application run in your browser, hosted at https://server.heatmapper2.ca
3. As a Python application from your computer. See [Running](https://github.com/WishartLab/heatmapper2/wiki/Running) for details.

If your browser and system supports it, Heatmapper will run as a client-side, WASM application within your browser by default. Some applications, such as the Spatial Heatmapper, can only be run on the server, but Heatmapper will automatically switch the source based on the selected application and capabilities of the system.

Use the sidebar on the right to navigate through the documentation. For each heatmap, you can find general information about the heatmap is for, the input files that it supports, and a description of the settings and features that can be modified within the interface. For an outline of the interface, and an explanation of the various settings for each application, see [Interface](https://github.com/WishartLab/heatmapper2/wiki/Interface). For an outline of the support file formats each application supports, see [Format](https://github.com/WishartLab/heatmapper2/wiki/Format).

## Heatmap Overview

| Heatmap                                                                                 | Operating Mode                    |                                                                                                                                                                             | Screenshot                   |
| --------------------------------------------------------------------------------------- | --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| [Expression](https://wishartlab.github.io/heatmapper2/site/expression/index.html)       | All Modes                         | Displays unclustered (or previously clustered) data from transcriptomic (microarray or RNAseq), proteomic or metabolomic experiments.                                       | [[assets/Expression.png]]    |
| [Pairwise](https://wishartlab.github.io/heatmapper2/site/pairwise/index.html)           | All Modes                         | Displays two sub-classes of heatmaps: display all pairwise distances between the points in a data set or display correlations between all pairs of variables in a data set. | [[assets/Pairwise.png]]      |
| [Image](https://wishartlab.github.io/heatmapper2/site/image/index.html)                 | All Modes                         | Display a heatmap over any image.                                                                                                                                           | [[assets/Image.png]]         |
| [Geomap](https://wishartlab.github.io/heatmapper2/site/geomap/index.html)               | All Modes                         | Display a heatmap based on country, state, province etc. political boundaries.                                                                                              | [[assets/Geomap.png]]        |
| [Geocoordinate](https://wishartlab.github.io/heatmapper2/site/geocoordinate/index.html) | All Modes                         | Display data on geospatial coordinates (latitude and longitude).                                                                                                            | [[assets/Geocoordinate.png]] |
| [3D](https://server.heatmapper2.ca/3d)                                                  | PDB: All Modes<br>Object: No WASM | Displays data or textures on a 3D, interactive model, or render a PDB.                                                                                                      | [[assets/3D.png]]            |
| [Spatial](https://server.heatmapper2.ca/spatial/)                                                   | No WebAssembly Support            | Display spatial molecular data, and visualize various related metrics.                                                                                                      | [[assets/Spatial.png]]       |
| [Spectral](https://server.heatmapper2.ca/spectral/)           | All Modes                         | Display Mass Spectrometry data in a 3D plot, or compute a similarity matrix between spectra.                                                                                | [[assets/Spectral.png]]      |

## References

Thanks to the following libraries for making Heatmapper possible:
* [Shiny](https://shiny.posit.co/py/)
* [Matplotlib](https://matplotlib.org/)
* [SciPy](https://scipy.org/)
* [Pandas](https://pandas.pydata.org/)
* [Biopython](https://biopython.org/)
* [Folium](https://python-visualization.github.io/folium/latest/)
* [PyVista](https://pyvista.org/)
* [Trame](https://kitware.github.io/trame/)
* [Squidpy](https://squidpy.readthedocs.io/en/stable/#)
* [AnnData](https://anndata.readthedocs.io/en/latest/)
* [Scanpy](https://scanpy.readthedocs.io/en/stable/)
* [Scikit-Misc](https://has2k1.github.io/scikit-misc/stable/)

