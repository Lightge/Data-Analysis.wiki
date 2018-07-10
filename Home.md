# List of Outlier Detection Algorithms

## Angle-Based Algorithms

**1. `ABOD`:** Angle-Based Outlier Detection

> Original ABOD: consider all training points with high time complexity at O(n^3), which could be slow.

> _`parameters`_

* `contamination(float in (0, 0.5], optional (default=0.1))`: The amount of contamination of the data set, i.e. the proportion of outliers in the data set. Used when fitting to define the threshold on the decision function.
* `n_neighbors (int, optional (default=10))`: Number of neighbors to use by default for k neighbors queries.


**2. `FastABOD`:** Fast Angle-Based Outlier Detection

> 

> _`parameters`_

* `contamination(float in (0, 0.5], optional (default=0.1))`: The amount of contamination of the data set, i.e. the proportion of outliers in the data set. Used when fitting to define the threshold on the decision function.
* `n_neighbors (int, optional (default=10))`: Number of neighbors to use by default for k neighbors queries.

## Density-Based Algorithms 

**1. LOF:** Local Outlier Factor

> It measures the local deviation of density of a given sample with respect to its neighbors. It is local in that the anomaly score depends on how isolated the object is with respect to the surrounding neighborhood. More precisely, locality is given by k-nearest neighbors, whose distance is used to estimate the local density. By comparing the local density of a sample to the local densities of its neighbors, one can identify samples that have a substantially lower density than their neighbors. These are considered outliers.

> _`parameters`_

*`n_neighbors (int, optional (default=20))`: Number of neighbors to use by default for k neighbors. If n_neighbors is larger than the number of samples provided, all samples will be used.
*`algorithm ({'auto', 'ball_tree', 'kd_tree', 'brute'}, optional) –
Algorithm used to compute the nearest neighbors:

’ball_tree’ will use BallTree
’kd_tree’ will use KDTree
’brute’ will use a brute-force search.
’auto’ will attempt to decide the most appropriate algorithm based on the values passed to fit() method.
Note: fitting on sparse input will override the setting of this parameter, using brute force.

 





