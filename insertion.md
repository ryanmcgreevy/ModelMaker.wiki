An example of how to use ModelMaker to model amino acid insertions from the [tutorial](http://www.ks.uiuc.edu/Research/ModelMaker):

```
modelmaker insertion -np 4 -model rpn11_start_structure_18-306_full_length.pdb 
-jobname rpn11_200-271 -fasta rpn11_18-306.fasta -fragfiles {rpn11_18-306.frag9 rpn11_18-306.frag3}
-sel "resid 200 to 271" -nstruct 4
```
