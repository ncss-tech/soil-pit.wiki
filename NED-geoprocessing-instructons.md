<p>This document displays some R batch functions for downloading, mosaicing, warping, adding pyramids, and calculating terrain derivatives from the USGS seamless 10-meter NED (National Elevation Dataset), using the R package gdalUtils. As a bonus many of the raster outputs are tiled and compressed. This shrunk some rasters to a third of their original size, and also increased the rendering speed.</p>

<p>The batch commands are designed to run again the NED tile index, the NLCD dataset, and the SAPOLYGON layer for each MLRA office. Also it presumes a certain file organization structure, in order to write the files to their respective folders.</p>

<p>The primary workhorse of these batch functions is GDAL (Geospatial Data Abstraction Library). GDAL is a popular library for reading, writing, and converting various raster and vector formats, and is incorporated into most GIS software, including ArcGIS since version 10.0. The particuar version I used came included with QGIS (which is CCE approved).</p>

<p>Once you begin this sequence of commands will last several days. However it is not terribly memory intensize, so you should be able to work on other projects while it is running. The first thing that needs to be done, is loading the necessary R libraries. If they&#39;re not already installed you will have to do this the first time (e.g. &ldquo;install.packages(&quot;gdalUtils&rdquo;, dependencies=TRUE)&ldquo;).</p>

<pre><code class="r install and load packages, eval=FALSE">install.packages(c(&quot;gdalUtils&quot;, &quot;foreign&quot;, &quot;rgdal&quot;, &quot;raster&quot;), dependencies=TRUE)
library(gdalUtils)
library(rgdal)
library(raster)
</code></pre>

<p>Next the proper GDAL path has to be set. The first location is the default path on my work computer, the second my personal computer. If this isn&#39;t set gdalUtils will do a brute force search of your computer, which usually finds GDAL 1.7 instead of the GDAL 10.1. The new version has additional features, which many these batch functions use. </p>

<pre><code class="r set gdal path, eval=FALSE">gdal_setInstallation(search_path=&quot;C:/Program Files/QGIS Dufour/bin&quot;, rescan=T)
gdal_setInstallation(search_path=&quot;C:/OSGeo4W64/bin&quot;, rescan=T)
</code></pre>

<p>Next numerous parameters need to be set which get used later by many of the functions or commands. Modify these file paths and lists as necessary. For example, I organized my files by &quot;D:/geodata/project_data/11ATL&rdquo;&ldquo;, so 11 will have to replace by 10 or 2 for your respective Regions.</p>

<pre><code class="r, eval=FALSE"># Set parameters
source(&quot;C:/Users/stephen/Documents/Github/soil-pit/geoprocessing/nedFunctions.R&quot;)
source(&quot;C:/Users/stephen/Documents/Github/soil-pit/geoprocessing/gdalUtilsFunctions.R&quot;)
tile.p &lt;- &quot;D:/geodata/elevation/ned/tiles/img/&quot;
office.l &lt;- c(&quot;8VIC&quot;)
pd.p &lt;- &quot;D:/geodata/project_data/&quot;
dsn &lt;- paste(&quot;D:/geodata/project_data/8VIC&quot;)
layer &lt;- &quot;test3&quot;
nlcd.p &lt;- &quot;D:/geodata/land_use_land_cover/nlcd_2011_landcover_2011_edition_2014_03_31.img&quot;
nlcd.p.l &lt;- paste(pd.p, office.l,&quot;/nlcd&quot;, 30, &quot;m_&quot;, office.l, &quot;_lulc2011.tif&quot;, sep=&quot;&quot;)
crsarg &lt;- CRSargs(CRS(&quot;+init=epsg:5070&quot;))
</code></pre>

<h2>Download and unzip tile list</h2>

<p>To start you need to download the 10-meter NED tiles from the USGS. Because the USGS manages these tiles using an ftp server it&#39;s easy for R download them one at a time with the following function. For whatever reason the downloading fuction doesn&#39;t work from RStudio, so this function needs to be run from the vanilla R console. Due to hickups in the downloading some files maynot download completely. I still need to write a function to identify corrupt or missing zip files.</p>

<pre><code class="r, eval=FALSE">tiles &lt;- &quot;D:/geodata/elevation/ned/tiles&quot;
setwd(paste0(tiles,&quot;/img&quot;))
ned.l&lt;- makeNedList(tiles, dsn, office.l)
download.l &lt;- sort(unlist(ned.l))

batchDownload(download.l)
batchUnzip(ned.l)
</code></pre>

<h2>Subset NLCD by MLRA office</h2>

<p>The NLCD layer is used as a standard coordinate reference system from which to warp the NED mosaics too, and for subseting by MLRA office.</p>

<pre><code class="r, eval=FALSE">batchNlcdSubset(nlcd.p, nlcd.p.l)
</code></pre>

<h2>Mosaic tile list.</h2>

<pre><code class="r, eval=FALSE">mo.l &lt;- lapply(ned.l, function(x) paste(tile.p, &quot;img&quot;, x, &quot;_13.img&quot;, sep=&quot;&quot;))
dst.p &lt;- paste(pd.p, office.l, &quot;/ned09d_&quot;, office.l, &quot;.tif&quot;, sep=&quot;&quot;)

mosaicList(mo.l, dst.p, &quot;Float32&quot;, c(&quot;BIGTIFF=YES&quot;), -99999)
</code></pre>

<h2>Warp NED from a geographic to projected coordinate system</h2>

<p>For warping from EPSG:4326 to EPSG:5070, I&#39;ve used bilinear resampling which is my personal preference for some of the reasons discussed by Frank Warmerdam (<a href="http://courses.neteler.org/gdal-raster-data-tips-and-tricks/">http://courses.neteler.org/gdal-raster-data-tips-and-tricks/</a>). For upscaling or aggregating the 10-meter to 30-meter DEM I use average resampling. Consequentially this makes the most sense and has been the approach used in several studies (Smith et al, 2006; Roecker and Thompson, 2010). Because DEM are later used for terrain analysis they are left uncompressed and untiled, which results in file sizes of approximately 10GB.</p>

<pre><code class="r, eval=FALSE">dem.l &lt;- paste(pd.p, office.l, &quot;/ned09d_&quot;, office.l, &quot;.tif&quot;, sep=&quot;&quot;)
dem.w &lt;- paste(pd.p, office.l, &quot;/ned10m_&quot;, office.l, &quot;.tif&quot;, sep=&quot;&quot;)

batchWarp(dem.l, dem.w, nlcd.p.l, 10, &quot;bilinear&quot;, CRSargs(CRS(&quot;+init=epsg:4326&quot;)), crsarg, &quot;Float32&quot;, -99999, c(&quot;BIGTIFF=YES&quot;))

dem.l &lt;- paste(pd.p, office.l, &quot;/ned10m_&quot;, office.l, &quot;.tif&quot;, sep=&quot;&quot;)

batchWarpAverage(dem.l, &quot;10m&quot;, &quot;30m&quot;)

dem30.tif &lt;- paste(pd.p, office.l, &quot;/ned30m_&quot;, office.l, &quot;.tif&quot;, sep=&quot;&quot;)
</code></pre>

<h2>Calculate hillshade, slope, and aspect</h2>

<p>GDALs DEM tools use Horn&#39;n (1981) algorithms as the default, as does ArcInfo and GRASS.</p>

<pre><code class="r, eval=FALSE">dem.l &lt;- paste(pd.p, office.l, &quot;/ned10m_&quot;, office.l, &quot;.tif&quot;, sep=&quot;&quot;)

batchDEM(dem.l)
</code></pre>

<h2>Mosaic the 30-meter MLRA office mosaics into a Region office mosaic</h1>

<pre><code class="r, eval=FALSE">nlcd.l &lt;- list(nlcd.p)
dst.p &lt;- &quot;D:/geodata/project_data/REGION11/nlcd30m_R11.tif&quot;
mosaicNlcdList(nlcd.l, dst.p)

dem.l &lt;- list(paste(pd.p, office.l, &quot;/ned30m_11&quot;, office.l, &quot;.tif&quot;, sep=&quot;&quot;))
dem.p &lt;- &quot;D:/geodata/project_data/Region11/ned30m_R11.tif&quot;
mosaicList(dem.l, dem.p)
batchTerrain(dem.p)

hil.p &lt;- paste(pd.p, office.l, &quot;/&quot;, sep=&quot;&quot;)
hil.p.l &lt;- paste(hil.p, &quot;ned10m_11&quot;, office.l, &quot;_hillshade.tif&quot;, sep=&quot;&quot;)
mosaicList(list(hil.p.l), &quot;E:/geodata/project_data/11REGION/ned10m_11R_hillshade.tif&quot;, &quot;Byte&quot;, c(&quot;COMPRESS=DEFLATE&quot;, &quot;TILED=YES&quot;, &quot;BIGTIFF=YES&quot;), 0)
</code></pre>
