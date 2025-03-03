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

## 3. `jbreak`   
Break a super YAML file into small parts. Each observer is a subdirectory with each obs filter as a separate file.
```
jbreak samples/rdasapp_ens3dvar.yaml
```
You can view small parts in the `break_yaml` directory and put them online.    
Here is an online example:   
https://github.com/guoqing-noaa/myrrfsyamls/tree/main/rdasapp_ens3dvar


## 4. `jpack`
Pack the break yaml parts into a JEDI YAML file. This will enable one to modify small parts and then pack them into a JEDI YAML file.
```
jpack break_yaml > tmp.yaml
```
You can compare it to the original yaml files saved under `break_yaml/_save_/org.yaml`
```
vimdiff tmp.yaml break_yaml/_save_/org.yaml
```
There is an anchor/alias difference which does not affect the YAML content or functionality.

## 5. `juseobs`
Only use the specified observers.
```
juseobs tmp.yaml t188 > t188.yaml
juseobs tmp.yaml t188,t133 > t.yaml
```
Check the results:
```
vimdiff t188.yaml tmp.yaml
vimdiff t.yaml tmp.yaml
```

## 6. `jremoveobs`
Remove the specified observers
```
jremoveobs tmp.yaml t188 > no_t188.yaml
jremoveobs tmp.yaml t188,t133 > no_t.yaml
```
Check the results using `vimdiff` as in step 5.

## 7. `jcopyobs`
jcopyobs <obs_list> <yaml_file1> <yaml_file2>  
copy the observers from file1 to file2
```
jcopyobs uv233,t133 tmp.yaml t188.yaml > more.yaml 
```
Compare more.yaml with t188.yaml or tmp.yaml:
```
vimdiff more.yaml t188.yaml
vimdiff more.yaml tmp.yaml
```

## 8. `ycheck`
Check whether a YAML file is error-free in terms of grammar format
```
misc/ycheck tmp.yaml
```

## 9. `yaml_cat_together.py`
Cat the header and lots of individual observers into a super YAML file for JEDIVAR or GETKF. 
```
cd ${HOMErdasapp}/rrfs-test/validated_yamls/templates
git clone https://github.com/guoqing-noaa/jtools
jtools/misc/yaml_cat_together.py # show help information
jtools/misc/yaml_cat_together.py all # use all available observers
jtools/misc/yaml_cat_together.py t133,t187 # use only t133 and t187 observers
jtools/misc/yaml_cat_together.py ? # query available observers
```
