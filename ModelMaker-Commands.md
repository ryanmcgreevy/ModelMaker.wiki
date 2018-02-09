In VMD's TkConsole, type `modelmaker` to see a list of commands. You can also
type `modelmaker command` where 'command' is one of the available ModelMaker commands
to see more information about it.

Usage: modelmaker <command> [args...]  
Commands:   
  [gapfind](gapfind)               -- find gaps in structure   
  [full\_length\_model](full_length_model)     -- generate a complete template model  
  [abinitio](abinitio)              -- run Rosetta abinitio structure prediction  
  [insertion](insertion)             -- run Rosetta structure prediction for insertion folding  
  [analyze](analyze)               -- analyze results of Rosetta abinitio structure prediction  
  [refine](refine)                -- refine a structure with Rosetta using a density  
  [pdb2seq](pdb2seq)               -- get the single-letter amino acid sequence  
  [seqsub](seqsub)                -- extract subrange of fasta sequence   
  [makepsf](makepsf)               -- make a .psf file from a pdb  
  [mdff](mdff)                  -- run an MDFF simulation  
  [cccolor](cccolor)               -- calculate local cross correlations    
  [ssanalysis](ssanalysis)            -- analyze the secondary structure of the generated structures   
  [get\_empty\_density](get_empty_density)     -- find the unassigned empty density around a structure   
  [model](model)                 -- generate a homology model with MODELLER    
