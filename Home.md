## 1. Clone the repo and load the EVA Python environment
```
git clone https://github.com/guoqing-noaa/jtools
cd jtools
source misc/load_eva.sh
```

## 2. `jquery`  
Query the number of observers in a JEDIVAR yaml file and the number of filters used by each observer
```
jquery samples/rdasapp_ens3dvar.yaml
jquery samples/ncar_reginal_3denvar.yaml
```
Example outputs:
```
8 observers:
t133,uv233,q133,t188,q188,p188,uv288,atms_npp

t133=aircar_airTemperature_133     : 13 filters
uv233=aircar_winds_233             : 12 filters
q133=aircar_specificHumidity_133   : 13 filters
t188=msonet_airTemperature_188     : 13 filters
q188=msonet_specificHumidity_188   : 13 filters
p188=msonet_stationPressure_188    : 13 filters
uv288=msonet_winds_288             : 56 filters
atms_npp=atms_npp                  : 32 filters

```