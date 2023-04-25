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
file2read_1 = '/srv/cvmfs/agrefedst0.usq.edu.au/cdi_1.nc'
file2read_2 = '/srv/cvmfs/agrefedst0.usq.edu.au/cdi_3.nc'
file2read_3 = '/srv/cvmfs/agrefedst0.usq.edu.au/cdi_6.nc'
file2read_4 = '/srv/cvmfs/agrefedst0.usq.edu.au/cdi_9.nc'
file2read_5 = '/srv/cvmfs/agrefedst0.usq.edu.au/cdi_12.nc'
file2read_6 = '/srv/cvmfs/agrefedst0.usq.edu.au/cdi_24.nc'
file2read_7 = '/srv/cvmfs/agrefedst0.usq.edu.au/cdi_36.nc'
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