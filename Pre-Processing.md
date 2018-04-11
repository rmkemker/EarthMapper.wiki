# Pre-Processing
The pre-processing step is the first in the pipeline and scales the images pixel values before feature extraction. There are four types of pre-processing available in the toolbox:

* MinMaxScaler - Scale data (per-channel) between a given feature range (e.g., 0-1)
* StandardScaler - Scale data (per-channel) to zero-mean/unit-variance
* PCA - Reduce dimensionality via principal component analysis
* Normalize - Scale data using the per-channel L2 norm

## Example
The pre-processor is passed as the first argument in the 'Pipeline' 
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
