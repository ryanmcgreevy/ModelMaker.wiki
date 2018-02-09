ssanalysis: secondary structure analysis 
Usage: ssanalysis \[args...\]  
Args:  
  -workdir    (optional) \<working/project directory for job\> (default: current folder)  
  -mol        (optional if -molfile provided) VMD molecule containing the frames to be analyzed  
  -molfile    (optional if -mol provided) file containing the frames to be analyzed  
  -strtcfile  (mandatory file if -molfile provided as dcd) structure file containing structure information (e.g. *.psf or *.pdb)  
  -avg        flag to calculate avg secondary structure <0 or 1> (default 0)  
  -sel        (mandatory if -avg 1)atom selection text defining region to be analyzed (default:all )  
  -plot       plot tool to be used to display average ss \<multiplot or gnuplot\> (default multiplot and gnuplot on text mode)  
  -showplot   (only when plot = multiplot)show plot with average secondary structure analysis <0 or 1> (default 1)  
  -seqfind    flag to search for secondary sequence \<0 or 1\>  
  -seq        (mandatory if -seqfind 1) nested list of searching ss element and atom selection pairs. Search for consecutive ss elements in the atom selection. - e.g. {{\"H\" \"resid 1 to 10\",\"C\" \"resid 15 to 22\"}}   
  -output     prefix to be used in the naming of the output files (default: output)  
