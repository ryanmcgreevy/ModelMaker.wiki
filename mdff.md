
Refining a model with Rosetta and then running an MDFF refinement of the best structure from the [tutorial](http://www.ks.uiuc.edu/Training/Tutorials/science/rosetta-mdff/rosetta-mdff-tutorial-html/node6.html):
 
 ```
 modelmaker refine -model rpn11_yeast.pdb -anchor "resid 23"  -sel {{resid 212 to 228} {resid 296 to 306}} -density rpn11_model_5_2594_density.mrc -res 7.7 -nstruct 4 -jobname rpn11_refine -np 4
 modelmaker mdff -pdb rpn11_yeast.pdb -density rpn11_model_5_2594_density.mrc -res 7.7 -namdargs "+p16" -jobname rpn11_refine
 ```
