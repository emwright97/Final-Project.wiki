Welcome to the Final-Project wiki!
import arcpy
arcpy.env.overwriteOutput = True
# Download NTL data: https://ngdc.noaa.gov/eog/data/web_data/v4composites/F182013.v4.tar
# select F182013.v4c_web.stable_lights.avg_vis as ntl dat



# Download Population Data at 1km
# https://cidportal.jrc.ec.europa.eu/ftp/jrc-opendata/GHSL/GHS_POP_MT_GLOBE_R2019A/GHS_POP_E2015_GLOBE_R2019A_54009_250/V1-0/GHS_POP_E2015_GLOBE_R2019A_54009_250_V1_0.zip

# Downlod boundary files
# https://biogeo.ucdavis.edu/data/gadm3.6/gadm36_levels_shp.zip

# Unzip and Save them (shapefiles and geotif) into the exercise_data folder

# create GDB
# Set local variables
# replace my path with yours
out_folder_path = "C:/Users/erika/OneDrive - The University of Colorado Denver/E1" 
out_name = "fGDB.gdb"

# Execute CreateFileGDB
arcpy.CreateFileGDB_management(out_folder_path, out_name)




# However, because the input feature is very large
# let's merge the country boundaries based on different level - use level 1, national level
# use dissolve function to dissolve by country name

# for example, let's select USA
# GID_0 = USA
selection = "{field} = '{val}'".format(field= 'GID_0', val= 'USA')# this extra step is to avoid errors reading field
usa = arcpy.SelectLayerByAttribute_management("/fGDB.gdb/gadm36_shp", "NEW_SELECTION",selection)
# save layer to gdb
arcpy.CopyFeatures_management(usa, "/fGDB.gdb/usa")

# Dissolve and save
arcpy.Dissolve_management(usa, "/fGDB.gdb/usa_states","NAME_1", "", "", "")
print(arcpy.GetMessages())






# Zonal statistics as table - for Sum of NTL per state
# Set the local variables
# rename raster file to F182013 if arcpy can't find it
arcpy.env.workspace = "C:/Users/erika/OneDrive - The University of Colorado Denver/E1"
inZoneData = "/fGDB.gdb/usa_states"
zoneField = "NAME_1"
inValueRaster = "F182013.tif" 
outTable = "zonalstatsumntl.dbf"

# Check license requirment for Zonal Statistics
# Check out the ArcGIS Spatial Analyst extension license
arcpy.CheckOutExtension("Spatial")
from arcpy.sa import *

# Execute ZonalStatistics
ntlZonalStatistics = ZonalStatisticsAsTable(inZoneData, zoneField, inValueRaster,outTable)

# load gdb and table in Arcgis Pro to check





arcpy.env.workspace = "C:/Users/erika/OneDrive - The University of Colorado Denver/E1"
inZoneData = "/fGDB.gdb/usa_states"
zoneField = "NAME_1"
inValueRaster = "GHS_POP.tif" 
outTable = "zonalstatpopulation.dbf"

# Check license requirment for Zonal Statistics
# Check out the ArcGIS Spatial Analyst extension license
arcpy.CheckOutExtension("Spatial")
from arcpy.sa import *

# Execute ZonalStatistics
ntlZonalStatistics = ZonalStatisticsAsTable(inZoneData, zoneField, inValueRaster,outTable)

# load gdb and table in Arcgis Pro to check



# import data
arcpy.env.workspace = "C:/Users/erika/OneDrive - The University of Colorado Denver/E1"
# Set local variables - Note this is for Vector Data
in_features = ['gadm36.shp']
out_location = '/fGDB.gdb'
 
# Execute FeatureClassToGeodatabase
arcpy.FeatureClassToGeodatabase_conversion(in_features, out_location)