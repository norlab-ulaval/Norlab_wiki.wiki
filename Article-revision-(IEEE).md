## General step of the process
The steps for the article revision are: 
1. Comments dissection 
2. Deciding which comments will be applied and which will not be applied. Note that for a journal, you need to respond to all comments, even if you made major modifications or no modifications. 
3. Write the author's response
4. Pass Grammarly on everything 
5. Produce the diff if necessary. 
6. Ask the coauthors to re-read it.
7. Once François/Philippe has given you the ok, submit.   

## Comments dissection
The goal of the comment's dissection is to understand **what the comments mean**, **how important each comment is**, and **how much work it will require to answer**.

Understanding the comments might not always be clear, thus here's some advice: 
1. Read the comment, then go read the section. Repeat that loop multiple times. 
2. If it's not clear, you can also ask someone with a bit of distance from your work to read the section and then the comments. To see if they can point out the problem. 

When introducing your figure in the text, do you: 
* Introduce the axis (x,y, colormap)
* Explain what each row/column of graphs (i.e., 2 rows and 3 columns) has in common or not? 
* Explain the 'obvious' observation of each graph/row/columns
* Have useless colors that confuse the reader
* Have an unexplained color code in the text.
* Have unexplained symbols.
* Have an unexplained arrow format (solid,dashed) that is not explained or confusing ?
* Have sufficient spacing for each subpart of the figure. 
This checkup can also be used for caption. 

To determine which comments are most important, look at: 
1. Expressions like "Highly important" and other...
2. "should", "could", "would"  

Combine all the comments in one folder and rank them by priority. 
Then estimate the work for applying the modification to each comment. 

## Produce the Author response. 

### Title
For the title of your answer, add this code at the beginning of your document and replace the <manuscript number with your manuscript number>. 

`\begin{minipage}{0.5\textwidth}
	\begin{flushright} \large
	\end{flushright}
\end{minipage}\\
\rule{\linewidth}{0.2 mm} \vspace{0.1mm} 

\begin{centering}
        {\Large \bfseries Revision of Manuscript ID <**Manuscripot ID**> } \\
	\vspace{0.2 cm}\
	\rule{\linewidth}{0.2 mm}\vspace{0.1mm}
\end{centering}` 


### Introduction paragraph 

At the beginning of the author's response write a small paragraph to introduce the letter it should contain: 
1. Adresse the editor (ex: Dear Prof. <Editor's name>)
2. Recall the name of the manuscript, the journal/special edition.
3. Thanks for the comments.
4. Explain that each reviewer's comments are answered following the order you received them (reviewer one, then reviewer two).
4. Add a TLDR summarizing the major changes between the precedent and current submission.

### T-FR comments/answer section 
Divide the answer into two sections: one for the first reviewer and the other for the second reviewer. 
Verify if it is the case for the paper you are submitting, but for TFR-2024, it was necessary to write each comment, then write the answer to it.
* Write the number of the comment, then the comments in bold after.
* Write the number of the answer in the comment. 
This should give something similar to that for each comment:
![image](https://github.com/user-attachments/assets/783fbc8e-011c-41c6-a7c0-06011a792f02)

Here is a list of comments and advice for writing the answer: 
* Avoid addressing the reviewer directly as it gives the impression that you know who he is, which is not supposed to happen.
* Your answer is a TLDR explaining if you did the change or not, what change you made (TLDR), and where to find the change in the text (section). 

If you want an example click on this [link](https://www.overleaf.com/4521814763gnnjkfdrpbcb#b6d154)

## Produce the diff-file 
The describe technique is to modify the overleaf compiler temporarely to produce a diff when compiling your project.   
To obtain the diff follow the steps:  

1. Upload main.tex used in the initial submission in your overleaf (old version) 
2. Create a file named latexmkrc in your overleaf project.   
3. Add this line in it:
`$pdflatex = "latexdiff --graphics-markup=1 <old version of the main.tex> <new version of the main.tex> main-d.tex; pdflatex %O  main-d"`
Here is an example: 
//![image](https://github.com/user-attachments/assets/386dccac-bf86-4910-b525-73320e207a7c)



4. Recompile your documentation
5. Verify the modifications are correct. The diff should look like that : 
//![image](https://github.com/user-attachments/assets/61aee767-5594-46e5-8a5f-9d0a9eb38ff5)
6. To go back to a non-diff compile document just add a % in front of the line `$pdflatex = "latexdiff --graphics-markup=1 <old version of the main.tex> <new version of the main.tex> main-d.tex; pdflatex %O  main-d"`

***Adjustment of the figure updated
The --graphics-markup arg is use to control how the figure are updated there is 3 options. 
1. --graphics-markup=0 : The updated figures do not have any visual marker indicating they have been changed.
2. --graphics-markup=1 : The updated figures have a blue contour.
3. --graphics-markup=2 : The old and the updated figures are presented. The old figure has a red X on it and is 50% the scale of the new figure that has a blue contour. **However, this method might destroy your alignment**. Folowing the documentation they do not have parameters to fix it. Thus, go back to --graphics-markup=1 instead. 
   

*** For more information you can look at this  [page](https://www.overleaf.com/learn/latex/Articles/How_to_use_latexdiff_on_Overleaf) or this [documentation](https://ctan.mirror.globo.tech/support/latexdiff/doc/latexdiff-man.pdf) for more advanced features.