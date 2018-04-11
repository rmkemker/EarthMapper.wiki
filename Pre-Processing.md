# Pre-Processing
The pre-processing step is the first in the pipeline and scales the images pixel values before feature extraction. There are four types of pre-processing available in the toolbox:

* MinMaxScaler - Scale data (per-channel) between a given feature range (e.g., 0-1)
* StandardScaler - Scale data (per-channel) to zero-mean/unit-variance
* PCA - Reduce dimensionality via principal component analysis
* Normalize - Scale data using the per-channel L2 norm

## Example
The pre-processor is passed as the first argument in the 'Pipeline' object's initilizer.  
 
```python
pipe = Pipeline(pre_processor=pre_processor, 
                feature_extractor=fe,
                feature_spatial_padding = padding, 
                feature_scaler=feature_scaler, 
                classifier=clf, source_bands=source_bands, 
                source_fwhm=source_fwhm,
                target_bands=target_bands, target_fwhm=target_fwhm,
                post_processor='CRF')
```
\
\
The 'pre_processor' is a list of strings or 'ImagePreprocessor' objects denoting the preprocessing operation. For example,
```python
pre_processor = ['MinMaxScaler']
```
selects the MinMaxScaler preprocessing. Other valid strings are 'StandardScaler', 'PCA', and 'Normalize'. When a string is used to denote the preprocessing operation, the defaults are used for the parameters of the pre-processor. The parameters of the pre-processor can be adjusted using the 'ImagePreprocessor' object as shown below: 
```python
pre_processor = [ImagePreprocessor(mode='PCA', PCA_components=0.99)]
```
This performs principal component analysis (PCA) on the image pixels and outputs the projections on to the axes explaining 99% of the variance in the data.
\
\
\
Multiple pre-processing steps can be cascading by passing a list of operations as shown below:
```python
pre_processor = ['StandardScaler', 'MinMaxScaler']
``` 
```python
pre_processor = [ImagePreprocessor(mode='PCA', PCA_components=0.99), 'MinMaxScaler']
``` 
In these examples, the output obtained from standardization and PCA are scaled to 0-1 range in the preprocessing step.