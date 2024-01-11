The last step to run an inversion with VMOD is to declare an Inverse object. The only attribute in this class stores the dataset in the attribute *data*. It is also necessary to include the sources that the user wants to retrieve the parameters with the method *register_source* 

<img src="https://github.com/uafgeotools/vmod/assets/16811978/20b7ec2d-8e65-4f6b-9a1b-f1476b215a29" width="600">

## Non-linear least squares algorithm

The user can choose to run a fast gradient based algorithm to find a good solution that match the observations.

