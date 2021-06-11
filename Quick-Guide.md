
![IAPRAS](https://ipfran.ru/images/logo_white_94x60.png)

Welcome to the SeaWavePy wiki!
# Installation 

# Configure parameters of modeling

Для настройки параметров моделирования используется файл [config.toml](https://github.com/kannab98/seawavepy/blob/master/seawave/config.toml)

Копируйте файл настроек в текущую рабочую директорию, чтобы изменять задавать собственные параметры моделирования по умолчанию. 

### Change specific fields of config in Python scripts
В скриптах параметры можно изменять с помощью синтаксиса библиотеки [toml](https://pypi.org/project/toml/)
```
# example-script.py
from seawave import config
config['Surface']['GridSize'] = [128, 128]
config['Wind']['Speed'] = 5
# Smth other fields 
```
Что аналогично изменению полей в основном конфигурационном файле 
```
# config.toml
[Surface]
GridSize = [128, 128]
# Smth other fields in Surface section
[Wind]
Speed = 5
# Smth other fields in Wind section
```
# Примеры моделирования поверхности
Для быстрой оценки всё ли работает как надо стоит использовать файл [example_surfaces.py](examples/example_surfaces.py). Результат его выполнения должен получиться приблизительно следующим:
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
Вывод соответствует массиву класса [xarray.Dataset](http://xarray.pydata.org/en/stable/user-guide/data-structures.html) и после завершения работы переменная `ds` по умолчанию сохраняется в текущей рабочей директории в файле имя которого определяется значением поля `config['Dataset']['File']` в конфигурационном файле. 

Для построения изображения поверхности можно воспользоваться минималистичным [скриптом из примеров](examples/plot_surface_img.py) 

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
Однако, полученный файл имеет универсальную структуру и может прочитаться не только питоном, но и многими другими распространенными научными программами такими как Матлаб
```
fig = figure(); ax = gca;
hold on
file = 'test-dataset.nc';
X = ncread(file, 'X');
Y = ncread(file, 'Y');
elev = ncread(file, 'elevations');


s = surf(X(:,:,1), Y(:,:,1), elev(:,:,1));
```

Результат выполнения будет одинаковым 

![elev-srf](https://github.com/kannab98/seawavepy/blob/master/examples/elev-img.png?raw=true "Example image of elevations of the sea surface")



