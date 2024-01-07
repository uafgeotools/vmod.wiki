## Declaring an object

The second step is to declare a *Source* object. This object has as attributes an array with the names of the parameters (*parameters*), a *Data* object to project the results from the model (*data*), an initial guess for the parameters (*x0*), the lower (*low_bounds*) and upper bounds (*high_bounds*) for the parameters and two boolean parameters to indicate if the model is a discretization from another model (*reg*, False by default), and a parameter to indicate if the model should resolve for an offset on each of the components in the data (*offsets*).

<img src="https://github.com/uafgeotools/vmod/assets/16811978/1de473d9-4feb-43bd-a89e-7636c2be9931" width="600">

### Mogi model