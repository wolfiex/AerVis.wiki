### OSError: [Errno -101] NetCDF: HDF error:
If the file is open from force killed python processes, the _update_ procedure does not work. 
Instead the except statement force kills the processes which are holding it up. 

https://medium.com/cemac/closing-all-processes-holding-a-file-open-8cc6b160e8eb