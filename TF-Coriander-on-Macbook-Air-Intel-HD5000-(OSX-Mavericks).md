## Installation:
### TF-Coriander
Use the pre-built wheel [here](https://github.com/hughperkins/tf-coriander/releases/download/v0.18.3/tensorflow-cl-v0.18.3-macsierra-python3.zip).

### Keras
Installed Keras 1.1.1

## Important Notes for Newbies:
The documentation in keras.io currently is already for the new version (2.0), as following examples there may not be updated.

Update:  You should look into [https://faroit.github.io/keras-docs/1.1.1/](https://faroit.github.io/keras-docs/1.1.1/)

### Examples:

Check out the [code](https://gist.github.com/Dexdev08/0f01bf364e47d860443690c120410268)

#### to_categorically function
Keras Documentation: `keras.utils.to_categorically(y, num_classes)`

Keras v1.1.1: `keras.utils.np_utils.teo_categorically(y, nb_classes)`

### Running the examples:
* 1_Introduction
  * basic_operations.py - OK
  * helloworld.py - Error - This is expected see issue #55
* 2_Basic_models
  * linear_regression.py - OK
  * logistic_regression.py - OK
  * nearest_neighbor - OK
* 3_Neural_networks
  * autoencoder.py - OK
  * bidirectional.py - Error [edit from Hugh: I think you need to define the environment variable `export  COCL_OFFSETS_32BIT=1`, and then this should work ok
  * convolutional.py - Error

