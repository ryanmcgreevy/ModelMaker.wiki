Usage: modelmaker analyze -model \<full length template pdb\>  -nstruct \<number of structures to analyze\>  
    -comps \<list of analysis tasks\> ?options?  
Options:  
  -jobname    \<name prefix for job\> (default: taken from -model)  
  -bestN      \<best N structures to analyze\> (default: same as -nstruct)  
  -align\_template      \<selection text of template PDB for alignment\> (default: $DefaultAlignTemplate)  
  -align\_rosetta       \<selection text of predicted models for alignment\> (default: taken from -align\_template)  
  -insertion   \<analyzing output from insertion? 'yes' or 'no'\> (default: $DefaultInsertion)  
  -cluster    \<clustering mode to use. 0 for Rosetta, 1 for Python\> (default: $DefaultCluster)  

An example of how to use ModelMaker to analyze a folded
protein termini from the [tutorial](http://www.ks.uiuc.edu/Research/ModelMaker/):
```
modelmaker analyze -model rpn11_18-306_full_length.pdb pdb -jobname rpn11_18-306 -template rpn11_18-306_full_length.pdb -nstruct 4 -align_template "resid 200" -comps {{ss 288 to 306 "V"} {cluster 288 306 "V" 4}}
```
An example of how to use ModelMaker to analyze a folded
protein isnertion from the [tutorial](http://www.ks.uiuc.edu/Research/ModelMaker/):
```
modelmaker analyze -insertion yes -model rpn11_start_structure_18-306_full_length.pdb 
-jobname rpn11_200-271 -template rpn11_start_structure_18-306_full_length.pdb -nstruct 4 
-align_template "resid 100 to 180" -comps {{ss 200 to 271 "V"} {cluster 200 271 "V" 4}}
```
