# General Structure
## L0 - Concat different timesteps and generate a NETcdf file
## L1 calculate useful metrics
## L2 Plotting prep and presentation 
### colourmaps
### opearation functions
The basic plot function allows for a custom operation function to be employed on the data. 
```python

benchmark = AerData('normal')
perturbed = AerData('perturbed')


def plotfn(a,b):
   ''' a custom plotting function '''
   return a.data - b.data / a.data

aervis.plot(a=benchmark, b=perturbed, customfn = plotfn)

```




