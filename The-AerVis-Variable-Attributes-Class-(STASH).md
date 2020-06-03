## Summary

STASH codes are used within the UM to label the different variables within a simulations. 

These are generated using the following files:

* stashmaster
* file_mapping
* stash from UMI 


The [variable reference class](https://wolfiex.github.io/AerVis/Documentation/AerVis/variable_dict/var_classes.html) allows for a series of operations storing all the stash data in the form of a linked class. Here entries are saved as `var_id_#` which are then referenced by both the _stash code_ and _short name_ of the variable. This structure means that an edit with either stash number or short name will persist across all values - something not possible with dual key dictionaries in python. 


Once the stash information is loaded into the class, this can then be saved (dilled - a more powerful version of pickle). 
This means that future runs do not need to repopulate the stash class and can just load the data instead. 


## Example generation and saving of variable references

```python

import aervis

__FILE_STASHmaster__ = '..'
__FILE_mapping__ = '..'
__FILE_STASH_From_UMUI__ = '..'


stashname = '¬'.join([ __FILE_STASHmaster__,__FILE_mapping__,__FILE_STASH_From_UMUI__ ]).replace('/','~')
var_ref = aervis.variable_dict.makeVR( stashname )
var_ref.save(stashname+'.dl')



```


## Check the reference of a VariableReference item

You can use the built in `.get` function to extract information using the stash key or short name of a variable. 


```python 

In [23]: self.vr.get('m01s00i408')                                              
Out[23]: 
{'stash_code': 'm01s00i408',
 'name': 'PRESSURE_AT_THETA_LEVELS_AFTER_TS',
 'short_name': '',
 'long_name': '',
 'units': '',
 'description': ''}


In [24]: self.vr.get('PRESSURE_AT_THETA_LEVELS_AFTER_TS')                       
Out[24]: 
{'stash_code': 'm01s00i408',
 'name': 'PRESSURE_AT_THETA_LEVELS_AFTER_TS',
 'short_name': '',
 'long_name': '',
 'units': '',
 'description': ''}

```




