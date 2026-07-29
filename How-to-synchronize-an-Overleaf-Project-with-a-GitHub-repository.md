Writing papers with a large number of co-authors can be complicated endeavour. This why [Overleaf](https://www.overleaf.com/) is an interesting choice, as it allows for multiple people to edit a same LaTeX document simultaneously. However, online compiling on Overleaf requires time and you will also want to have access to your files on your laptop and use your favorite LaTeX editor. This is why synchronizing your paper in an Overleaf project as well as in a GitHub repository [GitHub](https://github.com/). This will also grant you access to the laboratory's [LaTeX good practices repository](https://github.com/norlab-ulaval/latexGoodPractices).

# Main reasons why you will want to synchronize your paper on Github and Overleaf

- 	Allows for multiple contributors to work on a project simultaneously
- 	Allows to backup and archive your paper in the common laboratory repository
-  	Allows to easily export your paper in [arXiv](https://arxiv.org/) friendly format

# Procedure

1. In your Overleaf dashboard, create a new blank project using <img width="254" height="40" alt="overleaf_new_project" src="https://github.com/user-attachments/assets/802099d7-9b44-4c6e-b806-e4252dd113e4" /> and give it a relevant name (e.g., publication_conference/journal_name_firstnameLastname)
2. In the project page on Overleaf, select<img width="99" height="46" alt="overleaf_menu" src="https://github.com/user-attachments/assets/37aac3b2-81d5-42fb-8fcb-75d66fc4a14e" /> and <img width="270" height="41" alt="overleaf_github" src="https://github.com/user-attachments/assets/9fc6fe17-54fd-4284-bbbe-c8bde9966c94" />
3. Select "Create a Github repository"
4. Select "norlab-ulaval" as Owner and select the "Private" option so you can choose who can commit to the repository

5. The repository should now be visible on the laboratory's GitHub page :
<p style="text-align: center;">
<a href="https://github.com/norlab-ulaval" target="_blank" class="btn">
<img width="24" height="23" alt="git" src="https://github.com/user-attachments/assets/437e242f-59f2-4ba8-a8fb-767014b00489" />
norlab-ulaval
</a>
</p>

6. Clone the repository on you computer

 	```shell
 	git clone <github_repo_url>
 	```
7. Add the [LaTeX good practices repository](https://github.com/norlab-ulaval/latexGoodPractices) as a [Git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules), as shown below : 

 	```shell
	git submodule add https://github.com/norlab-ulaval/latexGoodPractices.git
 	```

8. Push the changes from your local repository to the remote GitHub repository
9. Pull the changes from the Overleaf project page by selecting <img width="99" height="46" alt="overleaf_menu" src="https://github.com/user-attachments/assets/bb951913-cf06-43eb-ac52-5d5e306fe41a" style="width: 12%" /> , <img width="270" height="41" alt="overleaf_github" src="https://github.com/user-attachments/assets/5c1e8e7f-a98a-46a2-96f2-9049613f46f4" style="width: 12%" /> and <img width="412" height="40" alt="pull_overleaf" src="https://github.com/user-attachments/assets/75a59662-20a3-4e86-882e-6c8add4492e0" style="width: 12%" />

Your project is now synchronized between the two platforms and you can now push or pull changes directly from the Overleaf project page. Be careful when editing the document on your laptop at the same time as it is being changed on Overleaf as this may cause merging conflicts. 

# Exporting an article using Overleaf

One of the main advantages of using this method for your projects is that Overleaf offers a tool to export your project for numerous publishing platforms, notably [arXiv](https://arxiv.org/). Simply compile your project once it is completed and select <img width="114" height="46" alt="overleaf_submit" src="https://github.com/user-attachments/assets/e2f5bd05-dce5-4fab-9579-a0b460bbb337" style="width: 5%"  /> tab on the top left of the project page. Then select the platform where you wish to publish and Overleaf will create the necessary files. 

It should be noted that an issue related to the biblatex file format is likely to happen when compiling the project on arXiv. This issue can be resolved by cloning [this Python script](https://github.com/djsutherland/arxiv-collector) in your local repository and following the instructions to create a biblatex file that is compatible with arXiv. More details on this issue can be found [here](https://github.com/plk/biblatex/wiki/biblatex-and-the-arXiv#uploading-the-relevant-parts-of-biblatex).

