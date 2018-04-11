# Classifiers

## Support Vector Machine (SVM)

We have two versions of the SVM Workflow.  The `svm_cv_workflow.py` performs k-fold cross-validation on the training set to find the optimal `C` and `gamma` (RBF kernel only) hyperparamters.  The `svm_workflow.py` allows you to pre-select your train and validation fold.  Both versions use a coarse grid search to find the optimal hyperparameters, and then it fine-tunes the classifier with a more narrow search.  Some arguments include

* `kernel` - (String) 'linear' and 'RBF' are the only supported kernels for our workflows.  If there is an interest for other kernels, let us know and we'll include it.  The default is 'linear'.
* `n_jobs` - (Int) The number of CPU cores to use to train the classifier.  It seems that sklearn has omitted this argument in more recent documentation; so if it breaks, we will remove it.
* `probability` - (Boolean) This should be `True` if you are using a post-processor (i.e., MRF, CRF); else, it should be `False` because it will run more slowly.
* `verbosity` - (Int) It is zero by default; but if you want to see how far along the classifier is, set it to a higher number.
* `cv` - (Int) This is used in `svm_cv_workflow.py` to define how many folds should be used in cross-validation.  The default is 3. 
* `max_iter` - (Int) The maximum number of iteration for the SVM classifier to run.
* `refit` - (Boolean) Used in `svm_workflow.py` to refit the SVM with the combined train/validation data after the optimal hyperparameters have been discovered.  The default is `True`.

An example of this being used is as follows:

```python
from classifier.svm_cv_workflow import SVMWorkflow
clf = SVMWorkflow(cv=7)
```
The `clf` object can be passed to the EarthMapper pipeline in the `classifier` argument.

## Random Forest

TODO

## Multi-Layer Perceptron (MLP) Neural Network

TODO

## Semi-Supervised MLP Neural Network

TODO