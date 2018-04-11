# Spatial-Spectral Feature Extraction

We include the three following pre-trained spatial-spectral feature extracting frameworks (i.e., self-taught feature learning) to extract features from multispectral and hyperspectral imagery (HSI).

## Multi-Scale Independent Component Analysis (MICA)

MICA is a low-level spatial-spectral feature extractor introduces in [1].  We will provide more details on this soon.

## Stacked Convolutional Autoencoders (SCAE)

SCAE is a deep spatial-spectral feature extractor introduced in [1].  Pre-trained versions were trained on AVIRIS, Hyperion, and GLiHT HSI.  The 'StandardScaler' pre-processor should be used with SCAE.  To use SCAE, with five CAEs, for all three sensors, use the following code:

```python

from fileIO.utils import read
from feature_extraction.scae import SCAE

root = '/home/username/Documents/EarthMapper/'
fe_path = root + 'feature_extraction/pretrained/scae'
fe = []
target_bands = []
target_fwhm = []
fe_sensors = ['aviris', 'hyperion', 'gliht'] 
    
for ds in fe_sensors: 
    mat = read(fe_path + '/%s/scae_bands.mat' % (ds))
    fe.append(SCAE(ckpt_path=fe_path + '/%s' % ds, nb_cae=5))
    target_bands.append(mat['bands'][0])
    target_fwhm.append(mat['fwhm'][0])
```
The `fe` list of SCAE objects can then be passed to the EarthMapper in the `feature_extraction` argument, and the `target_bands` and `target_fwhm` lists can passed to those respective arguments in the pipeline.  The arguments for `source_bands` and `source_fwhm` and the band centers and FWHMs (respectively) for the image that will be classified.  The `feature_padding` argument is necessary if the image spatial dimensions don't easily divide by 8.  For example, Indian Pines is 145x145.  We need to pad each spatial dimensions by 7 (four on one side and three on the other) to get the spatial dimensions to 152x152.  

There are five pre-trained CAEs provided with our software.  Some of our examples include how to use SCAE with the rest of the pipeline.

```python
from classifier.svm_cv_workflow import SVMWorkflow
from pipeline import Pipeline
from preprocessing import ImagePreprocessor

# source_bands and source_fwhm are 1-D numpy arrays.
clf = SVMWorkflow(cv=7)
padding = ((4,3),(4,3),(0,0))  # This is the example for Indian Pines
pipe = Pipeline(pre_processor=[ImagePreprocessor('StandardScaler')], 
                feature_extractor=fe,
                feature_spatial_padding = padding, 
                feature_scaler=[ImagePreprocessor('MinMaxScaler')], 
                classifier=clf, source_bands=source_bands, 
                source_fwhm=source_fwhm,
                target_bands=target_bands, target_fwhm=target_fwhm)
```

## Stacked Multi-Loss Convolutional Autoencoders (SMCAE)

SMCAE is a deep spatial-spectral feature extractor introduced in [2].  Pre-trained versions were trained on AVIRIS, Hyperion, and GLiHT HSI.  The 'StandardScaler' pre-processor should be used with SMCAE.  To use SMCAE, with five MCAEs, for all three sensors, use the following code:

```python

from fileIO.utils import read
from feature_extraction.scae import SCAE

root = '/home/username/Documents/EarthMapper/'
fe_path = root + 'feature_extraction/pretrained/smcae'
fe = []
target_bands = []
target_fwhm = []
fe_sensors = ['aviris', 'hyperion', 'gliht'] 
    
for ds in fe_sensors: 
    mat = read(fe_path + '/%s/smcae_bands.mat' % (ds))
    fe.append(SCAE(ckpt_path=fe_path + '/%s' % ds, nb_cae=5))
    target_bands.append(mat['bands'][0])
    target_fwhm.append(mat['fwhm'][0])
```

The `fe` list of SMCAE objects can then be passed to the EarthMapper in the `feature_extraction` argument, and the `target_bands` and `target_fwhm` lists can passed to those respective arguments in the pipeline.  The arguments for `source_bands` and `source_fwhm` and the band centers and FWHMs (respectively) for the image that will be classified.  The `feature_padding` argument is necessary if the image spatial dimensions don't easily divide by 8.  For example, Indian Pines is 145x145.  We need to pad each spatial dimensions by 7 (four on one side and three on the other) to get the spatial dimensions to 152x152.  

There are five pre-trained MCAEs provided with our software.  Some of our examples include how to use SCAE with the rest of the pipeline.

```python
from preprocessing import ImagePreprocessor
from classifier.svm_cv_workflow import SVMWorkflow
from pipeline import Pipeline

# source_bands and source_fwhm are 1-D numpy arrays.
clf = SVMWorkflow(cv=7)
padding = ((4,3),(4,3),(0,0))  # This is the example for Indian Pines
pipe = Pipeline(pre_processor=[ImagePreprocessor('StandardScaler')], 
                feature_extractor=fe,
                feature_spatial_padding = padding, 
                feature_scaler=[ImagePreprocessor('MinMaxScaler')], 
                classifier=clf, source_bands=source_bands, 
                source_fwhm=source_fwhm,
                target_bands=target_bands, target_fwhm=target_fwhm)
```

### References
1. Kemker, R., Kanan C. (2017) [Self-Taught Feature Learning for Hyperspectral Image Classification](http://ieeexplore.ieee.org/document/7875467/). IEEE Transactions on Geoscience and Remote Sensing (TGRS), 55(5): 2693-2705. 10.1109/TGRS.2017.26516391. 
2. Kemker, R., Luu, R., and Kanan C. [Low-Shot Learning for the Semantic Segmentation of Remote Sensing Imagery](https://arxiv.org/abs/1803.09824). In review at the IEEE Transactions on Geoscience and Remote Sensing (TGRS).