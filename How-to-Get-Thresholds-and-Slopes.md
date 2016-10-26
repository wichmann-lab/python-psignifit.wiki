As we describe in detail for the MATLAB version [here](https://github.com/wichmann-lab/psignifit/wiki/How-to-Get-Thresholds-and-Slopes) psignifit contains utility functions to extract thresholds for different percent correct and slopes at given percent correct or stimulus levels. 

The python versions these functions are directly loaded when you import psignifit and can be called in the analogue syntax to MATLAB as follows:

    ps.getThreshold(res,percentCorrect)
    ps.getSlope(res,stimLevel)
    ps.getSlopePC(res,percentCorrect)