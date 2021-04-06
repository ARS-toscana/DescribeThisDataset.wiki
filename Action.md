1. Check that the assumptions of the parameters are correct (e.g. that all required parameters are included, that their assignment is coherent, etc), otherwise throw a error
2. Extract formats of variables contined  *(str(dataset))*
3. If *HeadOfDataset* ==TRUE, print head
4. For each type of variables process different outputs:
   - For numeric variables: boxplot, distribution statistics (mean, mode, …), missing values, histogram 
   - For categorical variables: compute n, percent for each modes, compute n of missing values, graph 
   - For dummy variables: compute n, percent for both mode, compute n of missing values, check name of the modes          
5. Put together all the outputs in a HTML file
6. Write the file, named as *output_file* in directory *output_dir* (see [render](https://www.rdocumentation.org/packages/rmarkdown/versions/2.6/topics/render) function)
 