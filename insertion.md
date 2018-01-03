An example of how to use ModelMaker to model amino acid insertions from the [tutorial](http://www.ks.uiuc.edu/Training/Tutorials/science/rosetta-mdff/rosetta-mdff-tutorial-html/node5.html) is below:

```
modelmaker insertion -model rpn11_yeast_4ocm.pdb_full_length.pdb -fragfiles {rpn11_yeast_23-306_frag9 rpn11_yeast_23-306_frag3} -sel "resid 160 to 179" -nstruct 5 -fasta rpn11_yeast_23-306.fasta -jobname rpn11_insertion

modelmaker analyze -model rpn11_yeast_4ocm.pdb_full_length.pdb -template rpn11_yeast_4ocm.pdb_full_length.pdb -nstruct 5 -align_template "resid 23 to 159 or resid 180 to 216" -comps  {{ss 160 179 "A"} {cluster 160 179 "A" 2}} -jobname rpn11_insertion -insertion yes
```
