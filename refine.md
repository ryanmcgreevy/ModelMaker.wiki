An example of how to use ModelMaker to refine a model against a mid-resolution density from the [tutorial](http://www.ks.uiuc.edu/Training/Tutorials/science/rosetta-mdff/rosetta-mdff-tutorial-html/node6.html) is below:

```
modelmaker refine -model rpn11_yeast.pdb -anchor "resid 23"  -sel {"resid 212 to 228" "resid 296 to 306"} -density rpn11_model_5_2594_density.mrc -res 7.7 -nstruct 1 -jobname rpn11_refine -score -0.3
```

Usage:

```
modelmaker refine -model <full length template pdb>
    -sel <list of atomselection texts with selections to fold> -anchor <anchor residue for coordinate restraints>
    -density <density file to refine against in .mrc format> -res <resolution of the density in Angstroms>
     ?options?
  Options:
  -mode       <refinement mode (backbone, sidechain, or cartesian> (default: backbone)"
  -jobname    <name prefix for job> (default: taken from -model) "
  -workdir    <working/project directory for job> (default: workdir/)"
  -nstruct    <number of structures to predict> (default: 5000) "
  -bestN      <number of structures with best scores to save> (default: same as -nstruct) "
  -score      <Rosetta density score; lower values indicate lower weight> (default: -0.3) "
  -np         <Number of processors to use. MPI version only> "
  ```
