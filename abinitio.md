An example of how to use ModelMaker to fold
protein termini from the [tutorial](http://www.ks.uiuc.edu/Research/ModelMaker/) is below:

```
modelmaker abinitio -np 4 -model rpn11_18-306_full_length.pdb -jobname rpn11_18-306 -anchor "resid 200" 
-fragfiles {{rpn11_280-306.frag9 rpn11_280-306.frag3}} -sel "resid 288 to 306" -nstruct 4

```
