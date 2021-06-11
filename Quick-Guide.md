
![IAPRAS](https://ipfran.ru/images/logo_white_94x60.png)

Welcome to the SeaWavePy wiki!
# Installation 
To install SeaWavePy just (It's actually not that easy, I forgot to add some dependencies to the installation script) type `pip install git+https://github.com/kannab98/seawavepy.git` in your terminal. 

To upgrade from previous version of SeawavePy type 
```
pip uninstall seawavepy
pip install git+https://github.com/kannab98/seawavepy.git
```
or
```
pip install git+https://github.com/kannab98/seawavepy.git --upgrade
```

```
# Configuration parameters of modeling
The file [config.toml](https://github.com/kannab98/seawavepy/blob/master/seawave/config.toml) is used to set the simulation parameters.
Copy the settings file into the current working directory to change the default simulation parameters.
In python-scripts parameters can be changed using the [toml](https://pypi.org/project/toml/) library syntax.
```
# example-script.py
from seawave import config
config['Surface']['GridSize'] = [128, 128]
config['Wind']['Speed'] = 5
# Smth other fields 
```
Which is similar to changing fields in the main config file
```
# config.toml
[Surface]
GridSize = [128, 128]
# Smth other fields in Surface section
[Wind]
Speed = 5
# Smth other fields in Wind section
```
# Minimal startup example
For a quick assessment of whether everything is working as it should, use the file [example_surfaces.py](examples/example_surfaces.py). The result of its execution should be something like this:
```
>>> print(ds) 
Coordinates:
  * x           (x) float64 -50.0 -49.21 -48.43 -47.64 ... 48.43 49.21 50.0
  * y           (y) float64 -50.0 -49.21 -48.43 -47.64 ... 48.43 49.21 50.0
    X           (time, x, y) float64 -50.0 -50.0 -50.0 -50.0 ... 50.0 50.0 50.0
    Y           (time, x, y) float64 -50.0 -49.21 -48.43 ... 48.43 49.21 50.0
  * time        (time) float32 0.0
  * proj        (proj) <U1 'x' 'y' 'z'
    Z           (time, x, y) float64 -0.1511 -0.08142 ... 0.06536 0.06944
  * k           (k) float64 0.0684 0.06883 0.06926 0.0697 ... 42.28 42.55 42.82
  * phi         (phi) float64 -3.142 -3.093 -3.043 -2.994 ... 2.994 3.043 3.093
Data variables:
    elevations  (time, x, y) float64 -0.1511 -0.08142 ... 0.06536 0.06944
    slopes      (proj, time, x, y) float64 0.02049 -0.03052 -0.04751 ... 0.0 0.0
    velocities  (proj, time, x, y) float64 0.05808 0.008064 ... -0.154 -0.1463
    harmonics   (k, phi) float64 4.585e-18 2.747e-18 ... 7.313e-06 7.104e-06
    phases      (k, phi) float64 4.274 5.713 0.1794 3.494 ... 2.259 3.032 3.04
```
The output corresponds to the array of the class [xarray.Dataset](http://xarray.pydata.org/en/stable/user-guide/data-structures.html) and after completion of the work the variable `ds` is saved by default in the current working directory in file `dataset.nc`. The name of the saved file is determined by the variable `config ['Dataset'] ['File']`.

To plot an image of the surface you can use [the script from the examples](examples/plot_surface_img.py).

```
import xarray as xr
import matplotlib.pyplot as plt

srf = xr.open_dataset("test-dataset.nc")

elev = srf["elevations"].values
X = srf["X"].values
Y = srf["Y"].values

fig, ax = plt.subplots()
ax.contourf(X, Y, elev[0], levels=100)
```
The output file has a universal structure and can be read not only by Python, but also by many other common scientific programs such as Matlab. You can calculate the surface in Python and perform further calculations in Matlab.
```
fig = figure(); ax = gca;
hold on
file = 'test-dataset.nc';
X = ncread(file, 'X');
Y = ncread(file, 'Y');
elev = ncread(file, 'elevations');


s = surf(X(:,:,1), Y(:,:,1), elev(:,:,1));
```

The execution result will be the same:

![elev-srf](https://github.com/kannab98/seawavepy/blob/master/examples/elev-img.png?raw=true "Example image of elevations of the sea surface")



