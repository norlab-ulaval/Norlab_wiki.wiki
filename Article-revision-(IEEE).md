





## Produce the diff-file 
The describe technique is to modify the overleaf compiler temporarely to produce a diff when compiling your project.   
To obtain the diff follow the steps:  

1. Upload main.tex used in the initial submission in your overleaf (old version) 
2. Create a file named latexmkrc in your overleaf project.   
3. Add this line in it:
`$pdflatex = "latexdiff --graphics-markup=1 <old version of the main.tex> <new version of the main.tex> main-d.tex; pdflatex %O  main-d"`
It should look like that : 
![image](https://github.com/user-attachments/assets/344a29b6-c28e-4d95-b9d2-6d0c05b797a1)



4. Recompile your documentation
5. Verify the modifications are correct. The diff should look like that : 
![image](https://github.com/user-attachments/assets/61aee767-5594-46e5-8a5f-9d0a9eb38ff5)
6. To go back to a non-diff compile document just add a % in front of the line `$pdflatex = "latexdiff --graphics-markup=1 <old version of the main.tex> <new version of the main.tex> main-d.tex; pdflatex %O  main-d"`

***Adjustment of the figure updated
The --graphics-markup arg is use to control how the figure are updated there is 3 options. 
1. --graphics-markup=0 : The updated figures do not have any visual marker indicating they have been changed.
2. --graphics-markup=1 : The updated figures have a blue contour.
3. --graphics-markup=2 : The old and the updated figures are presented. The old figure has a red X on it and is 50% the scale of the new figure that has a blue contour. **However, this method might destroy your alignment**. Folowing the documentation they do not have parameters to fix it. Thus, go back to --graphics-markup=1 instead. 
   

*** For more information you can look at this  [page](https://www.overleaf.com/learn/latex/Articles/How_to_use_latexdiff_on_Overleaf) or this [documentation](https://ctan.mirror.globo.tech/support/latexdiff/doc/latexdiff-man.pdf) for more advanced features.