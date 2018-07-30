# Post-Processing
Two undirected graphical models are available for postprocessing. They are:

* Grid-structured pairwise Markov random fields (MRF)
* Fully-connected pairwise Conditional random fields (CRF)

## Usage
A string denoting the post-processor is supplied as the last argument ('post_processor') in the 'Pipeline' object's initializer. 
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
The argument 'post_processor' can be passed 'None', 'MRF', or 'CRF'. 'None' denotes that no postprocessing will be used by the pipeline. 'MRF' or 'CRF' denote the use of grid-structured pairwise Markov random fields or fully-connected pairwise conditional random fields, respectively. The parameters of the 'MRF' and the 'CRF' are automatically tuned inside the pipeline using grid-search over the validation set, therefore users do not have to set any parameter while using these options.

