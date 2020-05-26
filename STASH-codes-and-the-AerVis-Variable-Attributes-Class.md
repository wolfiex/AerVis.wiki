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


stashname = '_'.join([ __FILE_STASHmaster__,__FILE_mapping__,__FILE_STASH_From_UMUI__ ])

var_ref = aervis.variable_dict.makeVR( stashname )
var_ref.save(stashname+'.dl')



```