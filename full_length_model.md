Usage: modelmaker full\_length\_model -template \<template pdb\> -fragfiles \<list of fragment files\>  
    -fasta \<fasta file\> ?options?  
Options:  
-resstart \<id of first residue\> (default: $DefaultResStart)  

An example of how to obtain full length models with ModelMaker from the [tutorial](http://www.ks.uiuc.edu/Research/ModelMaker/) is below:

```
modelmaker full_length_model -template rpn11_start_structure_288-306.pdb
-fragfiles {rpn11_18-306.frag9 rpn11_18-306.frag3} -fasta rpn11_18-306.fasta –resstart 18

```
