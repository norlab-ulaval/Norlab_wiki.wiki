When submitting a revision, a pdf containing the track changes might be asked. To do it follow these steps: 

1. Upload main.tex used in the initial submission in your overleaf (old version) 
2. Create a file named latexmkrc in your overleaf project.   
3. Add this line in it:
`$pdflatex = "latexdiff <old version of the main.tex> <new version of the main.tex> main-d.tex; pdflatex %O  main-d"` 
4. Recompile your documentation
5. Verify the modifications are correct.  

*** For more information you can look at this  [page](https://www.overleaf.com/learn/latex/Articles/How_to_use_latexdiff_on_Overleaf) or this [documentation](https://ctan.mirror.globo.tech/support/latexdiff/doc/latexdiff-man.pdf) for more advanced features.