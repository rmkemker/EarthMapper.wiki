# FileIO

## read

This is capable of reading most .npy, .pkl, .sav, .mat, .tif, or .pix files.  We may add further support, but this is all we needed for our work.

```python
from fileIO.utils import read
X = read(filename)
```

## write

This is capable of writing data to a .npy, .pkl, .sav, or .mat files.  We may add further support, but this is all we needed for our work.

```python
from fileIO.utils import write
write(filename.ext, data)
```

## AVIRIS

Processes [AVIRIS](https://aviris.jpl.nasa.gov/) hyperspectral imagery.  

```python
from fileIO.aviris import AVIRIS
av = AVIRIS(directory, calibrate=True, bands=None, fwhm=None)
data = av.data
mask = av.mask
```  
This automatically parses the directory (which is a string directory path name) and loads the orthomosaic image.  If `calibrate=True`, the digital count is converted to sensor measured radiance.  If `bands` and `fwhm` are numpy arrays of equal length, the data is band-resampled to those spectral bands.


## Hyperion

Processes [Hyperion](https://eo1.usgs.gov/sensors/hyperion) hyperspectral imagery acquired from [USGS EarthExplorer](https://earthexplorer.usgs.gov/).  

```python
from fileIO.hyperion import Hyperion
hyp = Hyperion(directory, calibrate=True, bands=None, fwhm=None)
data = hyp.data
mask = hyp.mask
```  

This automatically parses the directory (which is a string directory path name) and loads the orthomosaic image.  If `calibrate=True`, the digital count is converted to sensor measured radiance.  If `bands` and `fwhm` are numpy arrays of equal length, the data is band-resampled to those spectral bands.

## G-LiHT

Processes [GLiHT](https://gliht.gsfc.nasa.gov/) hyperspectral imagery acquired from [USGS EarthExplorer](https://earthexplorer.usgs.gov/).  

```python
from fileIO.gliht import GLiHT
gliht = GLiHT(directory, calibrate=True, bands=None, fwhm=None)
data = gliht.data
mask = gliht.mask
```  
This automatically parses the directory (which is a string directory path name) and loads the orthomosaic image.  If `calibrate=True`, the digital count is converted to sensor measured radiance.  If `bands` and `fwhm` are numpy arrays of equal length, the data is band-resampled to those spectral bands.