# Introduction
If you are familiar with Python this workshop is straightforward for you. However, you can also learn Python through this workshop. 

**Join the virtual AgReFed Python environment by clicking the button below and signing in with AAF:**

[AgReFed Python Environment](https://jupyterhub.rc.nectar.org.au/hub/login?next=%2Fhub%2F)
# Pre-workshop setup
## Jupyter Hub Python environment
We will be using an online "Jupyter Hub" python environment for the workshop. This environment contains all the required libraries and packages pre-configured to run the developed "notebooks" or your own notebooks on-demand with a "Jupyter Lab" ide. 

Navigate your browser to https://jupyterhub.rc.nectar.org.au/ 

Click the _Sign in with AAF_ button.  

![NectarJupyterService](https://user-images.githubusercontent.com/47757097/233511966-44684650-9ead-40b8-8f86-57ddcc7dc6f7.JPG)

Go through your institutional sign-in process then you can see the server options.

![ServerOptions](https://user-images.githubusercontent.com/47757097/233513251-6152f68b-16b8-45c6-9481-91db04081a72.JPG)

Select the _AgReFed Python environment_ option and then click _START_. The environment has all required packages to run the developed Ag Modelling notebooks. 

You should now be in a "Jupyter Lab" interface. Select the _Notebook>Python3(ipykernel)_ to get started!

![JuputerLab](https://user-images.githubusercontent.com/47757097/233523940-c6fb2c03-9277-4667-a49b-cb0bb49ce6e3.JPG)

You are now ready to try the drought status notebooks!

## Drought Monitor Dataset
We need to download a copy of the Drought Monitor dataset and save it locally. When running in the AgReFed container in the Nectar National Jupyterhub Service, a cache server is available. If running elsewhere, these URLs and paths will need to be adjusted accordingly. We can then list all the files in the local storage. We first load Python modules needed to pull the dataset. Later, we also load all other Python modules needed for each notebook.

```python
import os
import requests
```
### Configure data source and storage
Base URL to the Drought Monitor Dataset. When running in the Nectar JupyterHub Service, pull Drought Monitor data from AgReFed data cache:
```python
url_of_drought_monitor_data = 'https://data.agrefed.org.au/drought_monitor/'
```
Path to local storage - approx 4 GB required
```python
path_to_drought_monitor_data = os.path.join(os.sep, 'home', 'jovyan', 'drought_monitor_data')
```

### Download and cache the data
```python
drought_monitor_data_files = ['cdi_1.nc', 'cdi_3.nc', 'cdi_6.nc', 'cdi_9.nc', 'cdi_12.nc', 'cdi_24.nc', 'cdi_36.nc']
```
Create the local storage directory
```python
if not os.path.exists(path_to_drought_monitor_data):
    os.mkdir(path_to_drought_monitor_data)
```
Utility function to download and save a file
```python
def download_drought_monitor_data (url_base, filename, dest_dir):
    with requests.get(url_base + filename, stream=True) as r:
        r.raise_for_status()
        with open(os.path.join(dest_dir, filename), 'wb') as f:
            for chunk in r.iter_content(chunk_size=8192):
                f.write(chunk)
```
Download and save each NetCDF file
```python
for drought_monitor_filename in drought_monitor_data_files:
    if not os.path.isfile(os.path.join(path_to_drought_monitor_data, drought_monitor_filename)):
        download_drought_monitor_data(url_of_drought_monitor_data, drought_monitor_filename, path_to_drought_monitor_data)
```
### List the files
```python
for file in os.listdir(path_to_drought_monitor_data):
    print(file)
```
You can now see all the available netCDF files being ready for the notebooks.

![netCDF_files](https://user-images.githubusercontent.com/47757097/236118416-e67cc363-069f-4c3e-a02b-8897ef4fae1a.JPG)

## Other data
We also need other data for running notebooks of today's workshop. Let's use a _git_ command to put it onto our server:
```python
!git clone https://github.com/AgReFed/drought-status-notebooks.git && cd drought-status-notebooks && git checkout data
```

# Notebook 1: Combined drought indices

* **Compatibility:** You need to install the _netCDF4_ package to work with the dataset.
* **Products used:** [UniSQ Drought Monitor Data](https://eprints.usq.edu.au/48151/) were stored in netcdf files. Each netcdf file stores data for each monitoring timescale ranging in 1, 3, 6, 9, 12 ,24, 36 months.

## Background

Drought is one of the most severe natural disasters Australia faces, inflicting serious impacts on the agricultural industry. An Australia-wide drought monitor was developed to provide detailed and timely data regarding drought conditions that will aid producers and policy makers alike. The Australian Drought Monitor applies the benefits of multi-index drought monitoring techniques to the whole of Australia, combining the most drought-relevant data into a single idex called Combined Drought Index (CDI) for each time scale from 1 month to 36 months. We might be interested in how the Combined Drought Indices can represent the realisitc drought conditions at locations, supporting farm managers in their management decisions and policy makers in drought relief policies.

## Description

This notebook demonstrates how to access and analyse the data, data plotting and mapping. The drought conditions were categorised based on percentile rank values of the Austalian Combined Drought Indicator (CDI), given in below table

| Value | Category|
| --- | --- | 
| < 0.02 | Exceptional Drought |
| 0.02-0.05 | Extreme Drought |
| 0.05-0.1 | Severe Drought |
| 0.1-0.2 | Moderate Drought |
| 0.2-0.3 | Slightly Dry |
| 0.3-0.7 | Near Normal |
| 0.7-0.8 | Slightly Wet |
| 0.8-0.9 | Moderate Wet |
| 0.9-0.95 |Severe Wet |
| 0.95-0.98 | Extreme Wet |
| > 0.98 | Exceptional Wet |

You can learn:

## Getting started
Loading the modules and packages
```python
import netCDF4
from netCDF4 import num2date, date2num, date2index  # To deal with time variables
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import datetime as dt               # Python standard library datetime module
```
Specify the files and their paths
```python
file2read_1 = os.path.join(path_to_drought_monitor_data, 'cdi_1.nc')
file2read_2 = os.path.join(path_to_drought_monitor_data, 'cdi_3.nc')
file2read_3 = os.path.join(path_to_drought_monitor_data, 'cdi_6.nc')
file2read_4 = os.path.join(path_to_drought_monitor_data, 'cdi_9.nc')
file2read_5 = os.path.join(path_to_drought_monitor_data, 'cdi_12.nc')
file2read_6 = os.path.join(path_to_drought_monitor_data, 'cdi_24.nc')
file2read_7 = os.path.join(path_to_drought_monitor_data, 'cdi_36.nc')
```
Load the files into variables using the netCDF4 library
```python
cdi_1 = netCDF4.Dataset(file2read_1)
cdi_3 = netCDF4.Dataset(file2read_2)
cdi_6 = netCDF4.Dataset(file2read_3)
cdi_9 = netCDF4.Dataset(file2read_4)
cdi_12 = netCDF4.Dataset(file2read_5)
cdi_24 = netCDF4.Dataset(file2read_6)
cdi_36 = netCDF4.Dataset(file2read_7)
```
You can print the variables to see metadata
```python
print(cdi_1)
```
You can also print all variable keys (names) in the files
```python
print(cdi_1.variables.keys())
print(cdi_3.variables.keys())
print(cdi_6.variables.keys())
print(cdi_9.variables.keys())
print(cdi_12.variables.keys())
```
Print all dimensions to see their sizes, one per line
```python
for dims in cdi_1.dimensions.items():
    print(dims)
```
Print all attributes of each variable
```python
print(cdi_1.variables.items())
```
You can also individually access each variable
```python
lats = cdi_1.variables['latitude']
print(lats)
print(lats[:])
```

```python
lons = cdi_1.variables['longitude']
print(lons)
print(lons[:])
```

```python
times_1 = cdi_1.variables['time']
times_3 = cdi_3.variables['time']
times_6 = cdi_6.variables['time']
times_9 = cdi_9.variables['time']
times_12 = cdi_12.variables['time']
print('units = %s, \nvalues = %s' % (times_1.units, times_1[:]))
```

You can see the time series
```python
dates = num2date(times_1[:], times_1.units)
print([date.strftime('%Y-%m-%d') for date in dates])
```

You can also know the latest month
```python
time_of_data = [date.strftime("%Y-%m-%d") for date in dates]
time_of_data[-1] 
```

## Mapping
```python
data1 = cdi_1.variables['cdi'][:, :, times_1.size - 1]
data2 = cdi_3.variables['cdi'][:, :, times_3.size - 1]
data3 = cdi_6.variables['cdi'][:, :, times_6.size - 1]
data4 = cdi_9.variables['cdi'][:, :, times_9.size - 1]
data5 = cdi_12.variables['cdi'][:, :, times_12.size - 1]
```

```python
print(cdi_1.variables['cdi'])
print(lons[0:841:200])
```

```python
m1 = plt.contourf(data1)
cbar1 = plt.colorbar(m1, orientation='vertical', shrink=0.75)
plt.xticks(np.arange(0,841,200), lons[0:841:200])
plt.yticks(np.arange(0,681,100), lats[0:681:100])
plt.title("CDI for the current month" + " (" +time_of_data[-1][0:7]+ ")") 
plt.show()
#
m2 = plt.contourf(data2)
cbar2 = plt.colorbar(m2, orientation='vertical', shrink=0.75)
plt.xticks(np.arange(0,841,200), lons[0:841:200])
plt.yticks(np.arange(0,681,100), lats[0:681:100])
plt.title("CDI for the last 3 months") 
plt.show()
#
m3 = plt.contourf(data3)
cbar3 = plt.colorbar(m3, orientation='vertical', shrink=0.75)
plt.xticks(np.arange(0,841,200), lons[0:841:200])
plt.yticks(np.arange(0,681,100), lats[0:681:100])
plt.title("CDI for the last 6 months") 
plt.show()
#
m4 = plt.contourf(data4)
cbar4 = plt.colorbar(m4, orientation='vertical', shrink=0.75)
plt.xticks(np.arange(0,841,200), lons[0:841:200])
plt.yticks(np.arange(0,681,100), lats[0:681:100])
plt.title("CDI for the last 9 months") 
plt.show()
#
m5 = plt.contourf(data5)
cbar5 = plt.colorbar(m5, orientation='vertical', shrink=0.75)
plt.xticks(np.arange(0,841,200), lons[0:841:200])
plt.yticks(np.arange(0,681,100), lats[0:681:100])
plt.title("CDI for the last 12 months") 
plt.show()
```
![CDImap](https://user-images.githubusercontent.com/47757097/234296595-e8653969-829c-4f55-a1de-d6bd4317ac1a.JPG)

You can see the data values
```python
print(data1)
print(data1[400,:])
```
## CDI time series
```python
latpt, lonpt = -27.54, 151.93    # Toowoomba city
```
Finding the latitude index
```python
lat_dist = (lats[:] - latpt)**2
lat_index = np.argmin(lat_dist)
print(lat_index)
```
Finding the longitude index
```python
lon_dist = (lons[:] - lonpt)**2
lon_index = np.argmin(lon_dist)
print(lon_index)
```
CDI time series for the location
```python
cdis = cdi_1.variables['cdi'][lat_index, lon_index, :]
print(cdis)
```
## Plotting
```python
fig = plt.figure()
#fig, ax = plt.subplots()
plt.plot(time_of_data, cdis, c = 'r', linewidth=2)
plt.xticks(np.arange(0,291,10), time_of_data[0:291:10])
#xticks = np.arange(0,280,20)
#xticklabels = time_of_data[0:280:20]
#ax.set_xticks(xticklabels)
#ax.set_xticks(x, labels)
plt.xlabel("Time")
plt.ylabel("CDI")
plt.title("CDI for a site in Toowoomba") 
fig.autofmt_xdate()
fig.set_size_inches(12,9)
#fig.savefig('toowoomba.jpg', dpi = 100)
```
![Toowoomba](https://user-images.githubusercontent.com/47757097/234300418-a1db370e-fab9-45a2-ab02-ce89228e830e.JPG)

# Notebook 2: Drought assistance
* **Compatibility:** 
* **Products used:** [UniSQ Drought Monitor Data](https://eprints.usq.edu.au/48151/)

## Background

Current federal, state, and municipal policies seek to provide assistance to minimise the economic and environmental impacts of droughts. However, achieving effective allocation of these limited financial resources is complicated because droughts impose societal costs unevenly across the landscape and over time. For this reason, it is desirable for decision-makers in drought management to have the best possible understanding of the location, timing, and severity of droughts through the drought monitor data. The Australian Drought Monitor dataset has been developed and updated monthly and here we are developing an application to demonstrate the decision making and economic value of using the drought monitor information.  

### Decision model

Estimation of the economic impact of the information requires an explanation of how a decision-maker changes her decision as a result of the acquisition of new information and a way to quantify that value. For a given decision problem, information structures can provide different qualities of information that will lead to potentially different expected payoffs that need to be maximised for an optimal decision ([An-Vo _et al._ 2019a](https://www.sciencedirect.com/science/article/pii/S1161030118301990)&[b](https://www.publish.csiro.au/RJ/RJ18004), [An-Vo _et al._ 2021](https://www.sciencedirect.com/science/article/pii/S2405880721000224)). The optimal decision here is the optimal drought assistance provided to farmers in a local region (Local Government Administration (LGA)) to achieve the maximum payoff in reducing the drought impacts. 

![DroughtAsistanceConcept](https://user-images.githubusercontent.com/47757097/234472441-2bfe907a-9be4-45df-a7ff-2053f4278881.JPG)

**Figure 1**: Influence diagram describing the decision problem of issuing financial drought assistance.

### Bayesian approach

 
$S_{i,t}$: the intensity of drought in a LGA $i$ in month $t$; assumed by decision makers to be a normal distribution $N(\mu_{S_{i,t}}, \sigma^2_{S_{i,t}})$  

$d_{i,t}$: a drought category of a LGA $i$ in month $t$, which is the CDI value provided by the Australian Drought monitor

$D_{i,t}$: the drought category of a LGA $i$ in the previous month, assumed to be a normal distribution $N(\mu_{D_{i,t}}, \sigma^2_{D_{i,t}})$ 

$\rho$: the correlation coefficient between $S_{i,t}$ and $D_{i,t}$

The distribution of $S_{i,t}$, conditional on observing $D_{i,t} = d_{i,t}$, is given by
```math
    \left(S_{i,t}|D_{i,t} = d_{i,t}\right)
    \mathtt{\sim}
    N\left\{
    \mu_{S_{i,t}}+\rho\frac{\sigma^2_{S_{i,t}}}{\sigma^2_{D_{i,t}}}\left(d_{i,t}-\mu_{D_{i,t}}\right), 
    \left(1-\rho^2\right)\sigma^2_{S_{i,t}}
    \right\}. \tag{1}
```

This is the decision maker's posterior probability distribution, where the conditional posterior mean is equal to

```math
    \mathtt{E}\left[S_{i,t}|D_{i,t}=d_{i,t}\right]  = \mu_{S_{i,t}}+\rho\frac{\sigma^2_{S_{i,t}}}{\sigma^2_{D_{i,t}}}\left(d_{i,t}-\mu_{D_{i,t}}\right), \tag{2}
```

and the conditional posterior variance is equal to
```math
    \mathtt{Var}\left[S_{i,t}|D_{i,t}=d_{i,t}\right]  = \left(1-\rho^2\right)\sigma^2_{S_{i,t}}. \tag{3}
```

Equation (3) shows that the conditional posterior variance is decreasing in the correlation coefficient $\rho$. The relationship indicates that any change in the drought monitor that increases $\rho$, that is, the correlation between the 
CDI-based drought category assigned to a LGA and the actual drought intensity in that LGA, can reduce the variance that the decision-maker faces. 

### Value of information

The most effective decision is to use the expected value of a probability distribution of payoffs (Berger 1985). We apply a quadratic payoff function in the eligibility selection decision. Suppose that the risk neutral decision-maker's payoff associated with an action $A_{i,t}$ can be represented as being quadratic in the level of the action and the intensity of drought $S_{i,t}$:

```math
    \Pi\left(S_{i,t}, A_{i,t}\right) = \beta_1 + \beta_2 S_{i,t} + \beta_3 A_{i,t} + \beta_4 S_{i,t} A_{i,t}
                                  + \beta_5 S^2_{i,t} - \beta_6 A^2_{i,t}, \tag{4}
```

$A_{i,t}$: the amount of drought assistance allocated to a LGA $i$ in month $t$ 

$\Pi\left(S_{i,t}, A_{i,t}\right)$: the payoff represents the value of losses in the agricultural sector that were avoided, given that the LGA experienced a drought of intensity $S_{i,t}$ and received drought assistance in the amount of $A_{i,t}$  

Derivation of the first-order condition shows that the optimal prior choice is 
```math
    A^*_{i,t} = \beta_3 + \frac{\beta_4}{2\beta_6} \mu_{S_{i,t}}, \tag{5}
```

while the optimal conditional choice is

```math
    \left(A^*_{i,t}|D_{i,t}=d_{i,t}\right) = \beta_3 + \frac{\beta_4}{2\beta_6} \mathtt{E}\left[S_{i,t}|D_{i,t}=d_{i,t}\right], \tag{6}
```

The value of information was shown to be (Lawrence 1999)

```math
    VOI = \kappa_1\left(\rho^2 \sigma^2_{S_{i,t}}\right), \tag{7}
```

where $\kappa_1$ is a constant. The VOI is thus proportional to the variance of drought and the square of the correlation coefficient.

## Description

The Australian Drought Monitor (ADM) is an expert-based risk map that provides information about the severity of droughts across the Australian continent on a monthly basis and can be used to inform major drought management decisions. These maps are used to determine farmer eligibility for federal drought assistance programs and issue drought emergency declarations. We are going to use these maps determining drought assistance allocation and economic value of the information.

You can learn ...

## Getting started
Loading modules and packages
```python
import geopandas as gpd
import matplotlib
import matplotlib.pyplot as plt
import plotly.express as px
import pandas as pd
import json
import cartopy.crs as ccrs
import cartopy.feature as cfeature
from cartopy.feature import ShapelyFeature
from cartopy.io.shapereader import Reader
import numpy as np
import netCDF4
from netCDF4 import num2date, date2num, date2index  # To deal with time variables
from scipy import signal
import math
from mpl_toolkits.basemap import Basemap
from mpl_toolkits.axes_grid1 import make_axes_locatable
import mapclassify as mc
```

Loading required data other than the drought monitor data
```python
stations = r'stations.csv'                                                # Data regarding information for studied sites
wheat_yield = r'Mean_yield_at_sites.csv'                                   # Wheat yield data based on APSIM simulation
states_path = 'STE_2021_AUST_GDA2020.shp'                                 # Shapefile for Australia states
state_feature = ShapelyFeature(Reader(states_path).geometries(),          # Get the state features for later mapping
                               crs=ccrs.PlateCarree(), 
                               edgecolor = 'black')
shapefile = gpd.read_file(states_path)
shapefile
```

Loading the data
```python
df_station = pd.read_csv(stations, sep = r'\s*,\s*', engine = 'python')
df_yield = pd.read_csv(wheat_yield, sep = r'\s*,\s*', engine = 'python')
```

Using _geopandas_ to convert _long_ and _lat_ to points
```python
df_geo = gpd.GeoDataFrame(df_station, geometry = gpd.points_from_xy(
df_station.Longitude, df_station.Latitude))   
```

Plotting Australia map
```python
axis = world_data[world_data.continent == 'Oceania'].plot(
color = 'lightblue', edgecolor = 'black')

df_geo.plot(ax = axis, color = 'black')
plt.title('Australia')
#plt.title('WA Countries')
plt.xlim([112.5, 154])
plt.ylim([-44, -10.5])

fig = matplotlib.pyplot.gcf()
fig.set_size_inches(9,6)
fig.savefig('australia.tiff', dpi = 200)
plt.show()
```
![AustraliaMap](https://user-images.githubusercontent.com/47757097/234493090-4287b1be-b54e-4445-818a-cac35376bf17.JPG)

Accessing the drought monitor data
```python
CDI_file = 'cdi_1.nc'                     # Use this file for now but need to use the path to stratum 0 later
cdi_1 = netCDF4.Dataset(CDI_file)
lats = cdi_1.variables['latitude']
lons = cdi_1.variables['longitude']
times = cdi_1.variables['time'] 
dates = num2date(times[:], times.units)
```

Extracting CDI time series for all the sites
```python
df_cdi = pd.DataFrame({})         # Create an empty DataFrame
df_cdi['Time'] = [date.strftime('%Y-%m-%d') for date in dates[:]]     # Time as the first column
lat_ind = []
lon_ind = []
for i in np.arange(0,59,1):
    #print('Site = %s: Lat = %s, Lon = %s' % (df_station.Sites[i], df_station.Latitude[i], df_station.Longitude[i]))
    latpt, lonpt = df_station.Latitude[i], df_station.Longitude[i]
    # Finding the latitude index
    lat_dist = (lats[:] - latpt)**2
    lat_index = np.argmin(lat_dist)
    lat_ind.append(lat_index)
    # Finding the longitude index
    lon_dist = (lons[:] - lonpt)**2
    lon_index = np.argmin(lon_dist)
    lon_ind.append(lon_index)
    cdis = cdi_1.variables['cdi'][lat_index, lon_index, :]
    # Checking if CDI of a site is a NaN series such as what happens at PortPirie
    if math.isnan(cdis[1]):
        cdis = cdi_1.variables['cdi'][lat_index-1, lon_index, :]
    df_cdi[df_station.Sites[i]] = cdis     # Add CDI time series for each site to the DataFrame 
```

Adding closest latitude and longitude indices for each site (station) into the DataFrame
```python
lat_ind = pd.Series(lat_ind)
lon_ind = pd.Series(lon_ind)
df_station['Latitude index'] = lat_ind
df_station['Longitude index'] = lon_ind
```

Plotting full CDI time series
```python
fig, axs = plt.subplots(2,2)
axs[0,0].plot(df_cdi.Goondiwindi, linewidth=3)
axs[0,0].set_title('Goondiwindi (East)')
axs[0,0].set_ylabel('CDI')
axs[0,0].set_xticks(np.arange(0, 283, 20))
##
axs[0,1].plot(df_cdi.Birchip, 'tab:green', linewidth=3)
axs[0,1].set_title('Birchip (South East)')
axs[0,1].set_ylabel('CDI')
axs[0,1].set_xticks(np.arange(0, 283, 20))
##
axs[1,0].plot(df_cdi.PortPirie, 'tab:orange', linewidth=3)
axs[1,0].set_title('PortPirie (South)')
axs[1,0].set_ylabel('CDI')
axs[1,0].set_xticks(np.arange(0, 283, 20), df_cdi.Time[np.arange(0, 283, 20)])
##
axs[1,1].plot(df_cdi.Bencubbin, 'tab:red', linewidth=3)
axs[1,1].set_title('Bencubbin (West)')
axs[1,1].set_ylabel('CDI')
axs[1,1].set_xticks(np.arange(0, 283, 20), df_cdi.Time[np.arange(0, 283, 20)])
fig.set_size_inches(20,12)
fig.autofmt_xdate()
```
![CDIseries](https://user-images.githubusercontent.com/47757097/234494784-09174454-cfd0-4ab5-a8ee-b8341c83e1cd.JPG)

Indices for monthly CDI time series
```python
apr_ind = np.arange(0, 15*12+1, 12)       # index array for April
may_ind = np.arange(1, 15*12+2, 12)       # index array for May
jun_ind = np.arange(2, 15*12+3, 12)       # index array for June
jul_ind = np.arange(3, 15*12+4, 12)       # index array for July
aug_ind = np.arange(4, 15*12+5, 12)       # index array for August
sep_ind = np.arange(5, 15*12+6, 12)       # index array for September
```

Plotting CDI time series for April
```python
fig, axs = plt.subplots(2,2)
axs[0,0].plot(df_cdi.Goondiwindi[apr_ind], linewidth=3)
axs[0,0].set_title('Goondiwindi (East)')
axs[0,0].set_ylabel('CDI')
axs[0,0].set_xticks(apr_ind)
##
axs[0,1].plot(df_cdi.Birchip[apr_ind], 'tab:green', linewidth=3)
axs[0,1].set_title('Birchip (South East)')
axs[0,1].set_ylabel('CDI')
axs[0,1].set_xticks(apr_ind)
##
axs[1,0].plot(df_cdi.PortPirie[apr_ind], 'tab:orange', linewidth=3)
axs[1,0].set_title('PortPirie (South)')
axs[1,0].set_ylabel('CDI')
axs[1,0].set_xticks(apr_ind, df_cdi.Time[apr_ind])
##
axs[1,1].plot(df_cdi.Bencubbin[apr_ind], 'tab:red', linewidth=3)
axs[1,1].set_title('Bencubbin (West)')
axs[1,1].set_ylabel('CDI')
axs[1,1].set_xticks(apr_ind, df_cdi.Time[apr_ind])
fig.set_size_inches(20,12)
fig.autofmt_xdate()
```
![CDIseriesApril](https://user-images.githubusercontent.com/47757097/234495618-ff8c5d56-1723-415e-9b1b-cdd8eb5c3d9e.JPG)

## Wheat yield data
Plotting wheat yield time series
```python
fig, axs = plt.subplots(2,2)
axs[0,0].plot(df_yield.Goondiwindi, linewidth=3)
axs[0,0].set_title('Goondiwindi (East)')
axs[0,0].set_ylabel('Wheat yield ($t$ $ha^{-1}$)')
axs[0,0].set_xticks(np.arange(0,16,1), df_yield.Year[:])
##
axs[0,1].plot(df_yield.Birchip, 'tab:green', linewidth=3)
axs[0,1].set_title('Birchip (South East)')
axs[0,1].set_ylabel('Wheat yield ($t$ $ha^{-1}$)')
axs[0,1].set_xticks(np.arange(0,16,1), df_yield.Year[:])
##
axs[1,0].plot(df_yield.PortPirie, 'tab:orange', linewidth=3)
axs[1,0].set_title('PortPirie (South)')
axs[1,0].set_ylabel('Wheat yield ($t$ $ha^{-1}$)')
axs[1,0].set_xticks(np.arange(0,16,1), df_yield.Year[:])
##
axs[1,1].plot(df_yield.Bencubbin, 'tab:red', linewidth=3)
axs[1,1].set_title('Bencubbin (West)')
axs[1,1].set_ylabel('Wheat yield ($t$ $ha^{-1}$)')
axs[1,1].set_xticks(np.arange(0,16,1), df_yield.Year[:])
fig.set_size_inches(20,12)
fig.autofmt_xdate()
```
![WheatYieldSeries](https://user-images.githubusercontent.com/47757097/234496024-993dc33a-ef82-428a-8558-c41ffc3159c4.JPG)

Detrending the yield time series
```python
y1_detrended = signal.detrend(df_yield.Goondiwindi)
y2_detrended = signal.detrend(df_yield.Birchip)
y3_detrended = signal.detrend(df_yield.PortPirie)
y4_detrended = signal.detrend(df_yield.Bencubbin)
```

Detrended wheat yield DataFrame
```python
y_matrix = df_yield.loc[:, 'Goondiwindi':]                # Form a matrix of wheat yields as a DataFrame
y_detrended = signal.detrend(y_matrix, axis = 0)          # Set "axis = 0" to detrend in the vertical direction, return a 2-D array
y_matrix_detrended = y_matrix                             # 2-D array of detrended wheat yield becomes a DataFrame 
y_matrix_detrended.loc[:, 'Goondiwindi':] = y_detrended   # Assign detrended wheat yields to the DataFrame
```

## Correlation between wheat yield anomalies and monthly CDIs
Monthly CDI DataFrame for all sites from April to August
```python
cdi_apr = df_cdi.loc[apr_ind, 'Goondiwindi':]             # April CDIs at sites as a DataFrame
cdi_may = df_cdi.loc[may_ind, 'Goondiwindi':]             # May CDIs at sites as a DataFrame
cdi_jun = df_cdi.loc[jun_ind, 'Goondiwindi':]             # June CDIs at sites as a DataFrame
cdi_jul = df_cdi.loc[jul_ind, 'Goondiwindi':]             # July CDIs at sites as a DataFrame
cdi_aug = df_cdi.loc[aug_ind, 'Goondiwindi':]             # August CDIs at sites as a DataFrame
cdi_sep = df_cdi.loc[sep_ind, 'Goondiwindi':]             # September CDIs at sites as a DataFrame
```

Estimating the correlation between wheat yield anomalies and monthly CDIs
```python
rhos_apr = []
rhos_may = []
rhos_jun = []
rhos_jul = []
rhos_aug = []
rhos_sep = []
for i in np.arange(0,59,1):
    # April CDI
    rho_apr = np.corrcoef(cdi_apr[df_station.Sites[i]], y_matrix_detrended[df_station.Sites[i]])
    rho_v_apr = rho_apr[0,1]
    rhos_apr.append(rho_v_apr)
    # May CDI
    rho_may = np.corrcoef(cdi_may[df_station.Sites[i]], y_matrix_detrended[df_station.Sites[i]])
    rho_v_may = rho_may[0,1]
    rhos_may.append(rho_v_may)
    # June CDI
    rho_jun = np.corrcoef(cdi_jun[df_station.Sites[i]], y_matrix_detrended[df_station.Sites[i]])
    rho_v_jun = rho_jun[0,1]
    rhos_jun.append(rho_v_jun)
    # July CDI
    rho_jul = np.corrcoef(cdi_jul[df_station.Sites[i]], y_matrix_detrended[df_station.Sites[i]])
    rho_v_jul = rho_jul[0,1]
    rhos_jul.append(rho_v_jul)
    # August CDI
    rho_aug = np.corrcoef(cdi_aug[df_station.Sites[i]], y_matrix_detrended[df_station.Sites[i]])
    rho_v_aug = rho_aug[0,1]
    rhos_aug.append(rho_v_aug)
    # September CDI
    rho_sep = np.corrcoef(cdi_sep[df_station.Sites[i]], y_matrix_detrended[df_station.Sites[i]])
    rho_v_sep = rho_sep[0,1]
    rhos_sep.append(rho_v_sep)
```

Adding correlation coefficients to the DataFrame
```python
# April
rhos_apr = pd.Series(rhos_apr)
df_station['April CDI'] = rhos_apr
# May
rhos_may = pd.Series(rhos_may)
df_station['May CDI'] = rhos_may
# June
rhos_jun = pd.Series(rhos_jun)
df_station['June CDI'] = rhos_jun
# July
rhos_jul = pd.Series(rhos_jul)
df_station['July CDI'] = rhos_jul
# August
rhos_aug = pd.Series(rhos_aug)
df_station['August CDI'] = rhos_aug
# September
rhos_sep = pd.Series(rhos_sep)
df_station['September CDI'] = rhos_sep
df_station
```

## Mapping the correlation data
Deciles classification
```python
cor_val = [df_station['April CDI'][:], 
           df_station['May CDI'][:],
           df_station['June CDI'][:],
           df_station['July CDI'][:],
           df_station['August CDI'][:],
           df_station['September CDI'][:]]
q10 = mc.Quantiles(cor_val, k=10)
df_geo['Apr_Class'] = q10.yb[0:59]
df_geo['May_Class'] = q10.yb[59:2*59]
df_geo['Jun_Class'] = q10.yb[2*59:3*59]
df_geo['Jul_Class'] = q10.yb[3*59:4*59]
df_geo['Aug_Class'] = q10.yb[4*59:5*59]
df_geo['Sep_Class'] = q10.yb[5*59:6*59]
df_geo
```

Customising the legend by creating a function
```python
def replace_legend_items(legend, mapping):
    for txt in legend.texts:
        for k,v in mapping.items():
            if txt.get_text() == str(k):
                txt.set_text(v)
```

Mapping the legend classes
```python
mapping = dict([(i,s) for i,s in enumerate(q10.get_legend_classes())])
```

Visualisation
```python
fig, axs = plt.subplots(3,2, subplot_kw=dict(projection=ccrs.PlateCarree()))
# April CDI
axs[0,0].set_extent([112.5, 154, -37, -22])
axs[0,0].coastlines(color='black', linewidth=1, resolution='50m')
axs[0,0].set_title('April CDI')
axs[0,0].set_axis_off()
axs[0,0].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
df_geo.plot(column = 'Apr_Class', 
            categorical=True,
            k=10,
            cmap = 'viridis',
            ax = axs[0,0],
            markersize=90, 
            zorder=2)
#
# May CDI
axs[0,1].set_extent([112.5, 154, -37, -22])
axs[0,1].coastlines(color='black', linewidth=1, resolution='50m')
axs[0,1].set_title('May CDI')
axs[0,1].set_axis_off()
axs[0,1].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
df_geo.plot(column = 'May_Class', 
            categorical=True,
            k=10,
            cmap = 'viridis',
            ax = axs[0,1],
            markersize=90, 
            zorder=2)
#
# June CDI
axs[1,0].set_extent([112.5, 154, -37, -22])
axs[1,0].coastlines(color='black', linewidth=1, resolution='50m')
axs[1,0].set_title('June CDI')
axs[1,0].set_axis_off()
axs[1,0].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
df_geo.plot(column = 'Jun_Class', 
            categorical=True,
            k=10,
            cmap = 'viridis',
            ax = axs[1,0],
            markersize=90, 
            zorder=2)
#
# July CDI
axs[1,1].set_extent([112.5, 154, -37, -22])
axs[1,1].coastlines(color='black', linewidth=1, resolution='50m')
axs[1,1].set_title('July CDI')
axs[1,1].set_axis_off()
axs[1,1].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
df_geo.plot(column = 'Jul_Class', 
            categorical=True,
            k=10,
            cmap = 'viridis',
            ax = axs[1,1],
            markersize=90, 
            legend=True,
            legend_kwds={'loc': 'upper center'},
            zorder=2)
replace_legend_items(axs[1,1].get_legend(),mapping)
leg = axs[1,1].get_legend()
leg.set_bbox_to_anchor((0.02, 0.5, 0.5, 0.8))
#
# August CDI
axs[2,0].set_extent([112.5, 154, -37, -22])
axs[2,0].coastlines(color='black', linewidth=1, resolution='50m')
axs[2,0].set_title('August CDI')
axs[2,0].set_axis_off()
axs[2,0].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
df_geo.plot(column = 'Aug_Class', 
            categorical=True,
            k=10,
            cmap = 'viridis',
            ax = axs[2,0],
            markersize=90, 
            zorder=2)
#
# September CDI
axs[2,1].set_extent([112.5, 154, -37, -22])
axs[2,1].coastlines(color='black', linewidth=1, resolution='50m')
axs[2,1].set_title('September CDI')
axs[2,1].set_axis_off()
axs[2,1].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
df_geo.plot(column = 'Sep_Class', 
            categorical=True,
            k=10,
            cmap = 'viridis',
            ax = axs[2,1],
            markersize=90, 
            zorder=2)
#
fig.set_size_inches(30,14)
fig.subplots_adjust(wspace=-0.4)
fig.savefig('wheatbelt2.tiff', dpi = 200)
```
![CorrelationMap](https://user-images.githubusercontent.com/47757097/234499354-d433d0d5-a594-433a-a4c6-8cbad0da0976.JPG)

## Decision making without and with drought monitor information
It can be seen from equation (5) that the optimal prior choice (the decision without drought monitor information) is linear in the expectation of $S_{i,t}$ ($\mu_{S_{i,t}}$) while the optimal posterior choice (the decision with drought monitor information) is linear in the conditional expectation of $S_{i,t}$ i.e. $\mathtt{E}\left[S_{i,t}|D_{i,t}=d_{i,t}\right]$ (see equation (6)).

### Optimal prior choice $\mu_{S_{i,t}}$
Adding a column of expected observed wheat yields for each site
```python
df_yield_m = df_yield.mean()
df_station['AverageYield']=[df_yield_m[:][i] for i in np.arange(1,60,1)]
```
Adding a column for variances of observed wheat yields for each site
```python
df_yield_v = df_yield.var()
df_station['VarYield']=[df_yield_v[:][i] for i in np.arange(1,60,1)]
df_station.head()
```

### Optimal posterior choice $\mathtt{E}\left[S_{i,t}|D_{i,t}=d_{i,t}\right]$
Means and variances of CDI for each month from April to September
```python
cdi_stat = pd.DataFrame({})
cdi_stat['Sites'] = df_station.Sites
```

Define a function to estimate mean and variance from a CDI DataFrame
```python
def stat(data):
    data_m = data.mean()
    m = [data_m[:][i] for i in np.arange(0,59,1)]
    data_v = data.var()
    v = [data_v[:][i] for i in np.arange(0,59,1)]
    return m, v
```

```python
# April CDI
apr_m, apr_v = stat(cdi_apr) 
cdi_stat['MeanApr'], cdi_stat['VarApr'] = apr_m, apr_v
#
# May CDI
may_m, may_v = stat(cdi_may) 
cdi_stat['MeanMay'], cdi_stat['VarMay'] = may_m, may_v
#
# June CDI
jun_m, jun_v = stat(cdi_jun) 
cdi_stat['MeanJun'], cdi_stat['VarJun'] = jun_m, jun_v
#
# July CDI
jul_m, jul_v = stat(cdi_jul) 
cdi_stat['MeanJul'], cdi_stat['VarJul'] = jul_m, jul_v
#
# August CDI
aug_m, aug_v = stat(cdi_aug) 
cdi_stat['MeanAug'], cdi_stat['VarAug'] = aug_m, aug_v
#
# September CDI
sep_m, sep_v = stat(cdi_sep) 
cdi_stat['MeanSep'], cdi_stat['VarSep'] = sep_m, sep_v
cdi_stat
```

Estimating optimal posterior choice for each month at all sites
```python
post_ch = pd.DataFrame({})
post_ch['Sites'] = df_station.Sites
```
April
```python
d_apr = [cdi_apr.loc[180][i] for i in np.arange(0,59,1)]
# Since CDI values being close to 0 represent severe drought
del_y_apr = df_station['April CDI']*(cdi_stat.MeanApr - d_apr)*(df_station.VarYield/cdi_stat.VarApr)  # This can also be considered as drought assistance
# April assistance
apr_as = df_station.AverageYield + del_y_apr
post_ch['AprAs'] = apr_as
```

May
```python
# Latest May CDI
d_may = [cdi_may.loc[181][i] for i in np.arange(0,59,1)]
del_y_may = df_station['May CDI']*(cdi_stat.MeanMay - d_may)*(df_station.VarYield/cdi_stat.VarMay)  
# May assistance
may_as = df_station.AverageYield + del_y_may
post_ch['MayAs'] = may_as
```

June
```python
# Latest June CDI
d_jun = [cdi_jun.loc[182][i] for i in np.arange(0,59,1)]
del_y_jun = df_station['June CDI']*(cdi_stat.MeanJun - d_jun)*(df_station.VarYield/cdi_stat.VarJun)  
# June assistance
jun_as = df_station.AverageYield + del_y_jun
post_ch['JunAs'] = jun_as
```

July
```python
# Latest July CDI
d_jul = [cdi_jul.loc[183][i] for i in np.arange(0,59,1)]
del_y_jul = df_station['July CDI']*(cdi_stat.MeanJul - d_jul)*(df_station.VarYield/cdi_stat.VarJul)  
# July assistance
jul_as = df_station.AverageYield + del_y_jul
post_ch['JulAs'] = jul_as
```

August
```python
# Latest August CDI
d_aug = [cdi_aug.loc[184][i] for i in np.arange(0,59,1)]
del_y_aug = df_station['August CDI']*(cdi_stat.MeanAug - d_aug)*(df_station.VarYield/cdi_stat.VarAug)  
# August assistance
aug_as = df_station.AverageYield + del_y_aug
post_ch['AugAs'] = aug_as
```

September
```python
d_sep = [cdi_sep.loc[185][i] for i in np.arange(0,59,1)]
del_y_sep = df_station['September CDI']*(cdi_stat.MeanSep - d_sep)*(df_station.VarYield/cdi_stat.VarSep)  
# September assistance
sep_as = df_station.AverageYield + del_y_sep
post_ch['SepAs'] = sep_as
```

### Mapping drought assistance
Converting posterior choice _DataFrame_ (_post_ch_) to _geoDataFrame_
```python
post_ch['Latitude'] = df_station.Latitude
post_ch['Longitude'] = df_station.Longitude
post_ch_geo = gpd.GeoDataFrame(post_ch, geometry = gpd.points_from_xy(post_ch.Longitude, post_ch.Latitude))
post_ch_geo
```

April drought assistance
```python
all_as = np.array([df_geo.AverageYield, post_ch_geo.AprAs])
min_val, max_val = np.amin(all_as), np.amax(all_as)

fig, axs = plt.subplots(2,1, subplot_kw=dict(projection=ccrs.PlateCarree()))
# Without drought monitor 
axs[0].set_extent([112.5, 154, -37, -22])
axs[0].coastlines(color='black', linewidth=1, resolution='50m')
axs[0].set_title('Without drought minitor')
axs[0].set_axis_off()
axs[0].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
df_geo.plot(column = 'AverageYield', 
            cmap = 'rainbow',
            vmin = min_val,
            vmax = max_val,
            ax = axs[0],
            markersize=150, 
#            legend=True, 
            zorder=2)
# With drought monitor 
axs[1].set_extent([112.5, 154, -37, -22])
axs[1].coastlines(color='black', linewidth=1, resolution='50m')
axs[1].set_title('With drought minitor')
axs[1].set_axis_off()
axs[1].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
cax = plt.axes([0.82, 0.1, 0.05, 0.8])
post_ch_geo.plot(column = 'AprAs', 
            cmap = 'rainbow',
            vmin = min_val,
            vmax = max_val,
            ax = axs[1],
            cax = cax,
            markersize=150, 
            legend=True,
            legend_kwds={'label': "Scaled drought assistance (t$ha^{-1}$)", 'orientation': "vertical"},
            zorder=2)
fig.set_size_inches(12,8)
fig.subplots_adjust(bottom = 0.1, right = 0.8, top = 0.9)
```
![AprilDroughtAssistance](https://user-images.githubusercontent.com/47757097/234503624-75653a17-5617-4f1d-bfa4-25fa16bf2138.JPG)

## Economic value of the drought monitor information
Scaled economic values for each month at all sites
```python
eco_val = pd.DataFrame({})
eco_val['Sites'] = df_station.Sites
eco_val['AprVal'] = df_station['April CDI']**2*df_station['VarYield']
eco_val['MayVal'] = df_station['May CDI']**2*df_station['VarYield']
eco_val['JunVal'] = df_station['June CDI']**2*df_station['VarYield']
eco_val['JulVal'] = df_station['July CDI']**2*df_station['VarYield']
eco_val['AugVal'] = df_station['August CDI']**2*df_station['VarYield']
eco_val['SepVal'] = df_station['September CDI']**2*df_station['VarYield']
df_eco = gpd.GeoDataFrame(eco_val, geometry = gpd.points_from_xy(df_station.Longitude, df_station.Latitude))
df_eco
```

Mapping
```python
all_val = np.array([eco_val.AprVal, eco_val.MayVal, eco_val.JunVal, eco_val.JulVal, eco_val.AugVal, eco_val.SepVal])
min_val, max_val = np.amin(all_val), np.amax(all_val)
#
fig, axs = plt.subplots(3,2, subplot_kw=dict(projection=ccrs.PlateCarree()))
# April economic values
axs[0,0].set_extent([112.5, 154, -37, -22])
axs[0,0].coastlines(color='black', linewidth=1, resolution='50m')
axs[0,0].set_title('Economic value of April CDI')
axs[0,0].set_axis_off()
axs[0,0].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
df_eco.plot(column = 'AprVal', 
            cmap = 'rainbow',
            vmin = min_val,
            vmax = max_val,
            ax = axs[0,0],
            markersize=90, 
#            legend=True, 
            zorder=2)
#
# May CDI
axs[0,1].set_extent([112.5, 154, -37, -22])
axs[0,1].coastlines(color='black', linewidth=1, resolution='50m')
axs[0,1].set_title('Economic value of May CDI')
axs[0,1].set_axis_off()
axs[0,1].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
df_eco.plot(column = 'MayVal', 
            cmap = 'rainbow',
            vmin = min_val,
            vmax = max_val,
            ax = axs[0,1],
            markersize=90, 
            legend=True, 
            zorder=2)
#
# June CDI
axs[1,0].set_extent([112.5, 154, -37, -22])
axs[1,0].coastlines(color='black', linewidth=1, resolution='50m')
axs[1,0].set_title('Economic value of June CDI')
axs[1,0].set_axis_off()
axs[1,0].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
df_eco.plot(column = 'JunVal', 
            cmap = 'rainbow',
            vmin = min_val,
            vmax = max_val,
            ax = axs[1,0],
            markersize=90, 
#            legend=True, 
            zorder=2)
#
# July CDI
axs[1,1].set_extent([112.5, 154, -37, -22])
axs[1,1].coastlines(color='black', linewidth=1, resolution='50m')
axs[1,1].set_title('Economic value of July CDI')
axs[1,1].set_axis_off()
axs[1,1].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
df_eco.plot(column = 'JulVal', 
            cmap = 'rainbow',
            vmin = min_val,
            vmax = max_val,
            ax = axs[1,1],
            markersize=90, 
            legend=True,
            zorder=2)
#
# August CDI
axs[2,0].set_extent([112.5, 154, -37, -22])
axs[2,0].coastlines(color='black', linewidth=1, resolution='50m')
axs[2,0].set_title('Economic value of August CDI')
axs[2,0].set_axis_off()
axs[2,0].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
df_eco.plot(column = 'AugVal', 
            cmap = 'rainbow',
            vmin = min_val,
            vmax = max_val,
            ax = axs[2,0],
            markersize=90, 
#            legend=True, 
            zorder=2)
#
# September CDI
axs[2,1].set_extent([112.5, 154, -37, -22])
axs[2,1].coastlines(color='black', linewidth=1, resolution='50m')
axs[2,1].set_title('Economic value of September CDI')
axs[2,1].set_axis_off()
axs[2,1].add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
df_eco.plot(column = 'SepVal', 
            cmap = 'rainbow',
            vmin = min_val,
            vmax = max_val,
            ax = axs[2,1],
            markersize=90, 
            legend=True, 
            zorder=2)
#
fig.set_size_inches(30,14)
fig.subplots_adjust(wspace=-0.55)
```
![EconomicValues](https://user-images.githubusercontent.com/47757097/234504309-2d0b2bb4-703c-4ed7-bcbe-3e3eaaa46e3b.JPG)

