# Desktop Profiling test
4 cores 2014 mac

## Reading time 4 months .pp 2GB total
```
---- Reading data for bk417a ----
 2.60 minutes: 5 files 177 cubes
```
## Write and process
```
2.4GB file:  8.23 minutes - written to /Users/wolfiex/UKCA_postproc/data/bk417a.nc


```






## Loading NC file
loading entire file into memory (lazy=False) or lazy loading. 

This option was removed in favour of lazy loading every time. Use <adclass>.data = <adclass>.data.load() to get everything.
```
            In [2]: d = AerData('bk417a',lazy=False)                                    
            ---- Loading File ---- : /Users/wolfiex/UKCA_postproc/data/bk417a.nc
             30.91 loadtime - lazy: False

            In [3]: d = AerData('bk417a',lazy=True)                                   
            ---- Loading File ---- : /Users/wolfiex/UKCA_postproc/data/bk417a.nc
             0.05 loadtime - lazy: True
```