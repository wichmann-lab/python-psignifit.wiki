### Welcome to the python-psignifit 4 wiki!

This wiki hosts a manual and comments on a clone of our MATLAB toolbox [psignifit 4](https://github.com/wichmann-lab/psignifit/wiki) in python. We aimed to make this clone depend on as few as possible additional packages. The standard ones we could not avoid are: Numpy, Scipy, warnings and matplotlib for the plots. All tests of the code were run in python 3.4.. 

This code was tested against the MATLAB version and yields the same results up to numerical accuracy of the optimization algorithms for all fits and confidence intervals (see [here](https://github.com/wichmann-lab/python-psignifit/wiki/tests) for details on our tests). Nonetheless this version is considerably less tested than the MATLAB version. 

### Where to start?
First, [install](https://github.com/wichmann-lab/python-psignifit/wiki/Install) the toolbox.

Then, have a look at the [Basic Usage](https://github.com/wichmann-lab/python-psignifit/wiki/Basic-Usage) or at the "demo_001.py" file, which cover similar content.

### More information
The [wiki on the MATLAB version](https://github.com/wichmann-lab/psignifit/wiki) covers a broader discussion on how to apply our toolbox. Anything said there applies equally to the python version.

A paper describing our method in detail and showing tests for the congruency of our method is published at _Vision Research_: 
[Painfree and accurate Bayesian estimation of psychometric functions for (potentially) overdispersed data](http://www.sciencedirect.com/science/article/pii/S0042698916000390) by [Heiko H. Schütt](http://www.nip.uni-tuebingen.de/people/members.html), [Stefan Harmeling](http://www.cs.hhu.de/lehrstuehle-und-arbeitsgruppen/computer-vision-computer-graphics-and-pattern-recognition/unser-team/team/harmeling.html), [Jakob H. Macke](http://www.mackelab.org/people/), and [Felix A. Wichmann](http://www.nip.uni-tuebingen.de/people/members.html).

If you require additional information, or to report errors or questions please contact us: heiko.schuett@uni-tuebingen.de or felix.wichmann@uni-tuebingen.de

### Acknowledgements
First, we would like to thank Sophie Laturnus and Ole Fortmann who made this python clone.

Also, we would like to thank previous members of the Wichmann-lab who were involved in developing MCMC based methods of Bayesian inference for the psychometric function, most notably Ingo Fründ, Valentin Hänel, Frank Jäkel and Malte Kuss. 

Furthermore, our thanks go to the reviewers of our manuscript and the students and colleagues who read the paper or tested the software and provided feedback:
Nicole Eichert, Frank Jäkel, David Janssen, Britta Lewke, Lars Rothkegel, Joshua Solomon, Tom Wallis, Uli Wannek, Christian Wolf and Bei Xiao
