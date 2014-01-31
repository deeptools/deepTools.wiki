[**WIKI-START**](Home) > [**deepTools technical documentation**](Technical-documentation) > [deepTools options and parameters (command-line)](deepTools-usage)


General information about deepTools usage
---------------------------------------------------------

All tools require the user to specify input files, output file names, optional and mandatory parameters.

Here we point out some parameters that you might find especially useful in your regular usage of deepTools.

#### Parameters to decrease the run time
  + numberOfProcessors 
  + region - in case you're testing whether a certain plot works and gives you the output you're hoping for, you can speed things up by focusing on a certain genome region, e.g. chr4 or chr2:100000200000

#### filtering BAMs while processing
  + ignoreDuplicates
  + minMappingQuality

#### random tips 
  + output format of plots should be indicted by the file ending, e.g. MyPlot.pdf will return a pdf, MyPlot.png a png-file
  + all tools that produce plots can also output the underlying data - this can be useful in case you don’t like the deepTools visualization as you can then use the data matrices produced by deepTools with your favourite plotting module, e.g. R or Excel


All options
------------
_still missing, needs to be exported from python scripts --> should get its page_