## Declaring an object

The second step is to declare a *Source* object. This object has as attributes an array with the names of the parameters (*parameters*), a *Data* object to project the results from the model (*data*), an initial guess for the parameters (*x0*), the lower (*low_bounds*) and upper bounds (*high_bounds*) for the parameters and two boolean parameters to indicate if the model is a discretization from another model (*reg*, False by default), and a parameter to indicate if the model should resolve for an offset on each of the components in the data (*offsets*).

<img src="https://github.com/uafgeotools/vmod/assets/16811978/1de473d9-4feb-43bd-a89e-7636c2be9931" width="600">

To declare a *Source* object the user should give an initial guess (*set_x0*) for the parameters and the bounds for these (*set_bounds*). 

### Mogi model

VMOD implements the point source model from Mogi (1958). The parameters for this model are the location, depth and change of volume.

<img src="https://github.com/uafgeotools/vmod/assets/16811978/1be8cf6d-3d30-4569-8881-9ebc96d61efa" width="600">

```python
from source import Mogi

mog = Mogi(obs)

# The order of the parameters are xcen, ycen, depth, and change of volume
mog.set_x0([0,0,4e3,1e6])
mog.set_bounds(low_bounds=[-2e3,-2e3,0,-1e6], high_bounds=[2e3,2e3,4e3,1e6])
```