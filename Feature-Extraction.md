# Spatial-Spectral Feature Extraction

We include the three following pre-trained spatial-spectral feature extracting frameworks (i.e., self-taught feature learning) to extract features from multispectral and hyperspectral imagery (HSI).


## Multi-Scale Independent Component Analysis (MICA)

## Stacked Convolutional Autoencoders (SCAE)

SCAE is a deep spatial-spectral feature extraction introduced in Kemker & Kanan, 2017.  Pre-trained versions were trained on AVIRIS, Hyperion, and GLiHT HSI.  The 'StandardScaler' pre-processor should be used with SCAE.  To use SCAE, with five CAEs, for all three sensors, use the following code:

    from fileIO.utils import read
    from feature_extraction.scae import SCAE

    root = '/home/username/Documents/EarthMapper/'
    fe_path = root + 'feature_extraction/pretrained/scae'
    fe = []
    target_bands = []
    target_fwhm = []
    fe_sensors = ['aviris', 'hyperion', 'gliht'] 
    
    for ds in fe_sensors: 
        mat = read(fe_path + '/%s/%s_bands.mat' % (ds,fe_type))
        fe.append(SCAE(ckpt_path=fe_path + '/%s' % ds, nb_cae=5))
        target_bands.append(mat['bands'][0])
        target_fwhm.append(mat['fwhm'][0])

The `fe` list of SCAE objects can then be passed to the EarthMapper in the `feature_extraction` argument.  There are five pre-trained CAEs provided with our software.

## Stacked Multi-Loss Convolutional Autoencoders (SMCAE)