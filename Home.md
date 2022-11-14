# Create a jupyterbook (newbook)

## 1) Installation of jupyter book

`pip install -U jupyter-book` 

OR 

`conda install -c conda-forge jupyter-book`

![image](https://user-images.githubusercontent.com/22230774/201555076-aaa7dd76-29e4-4716-ac8c-8db8d0432eae.png)


## 2) Test Installation 

`jupyter-book --help`

OR 

`jb --help`

![image](https://user-images.githubusercontent.com/22230774/201555118-f069a855-6c5f-42ee-aa47-5ea661838139.png)


## 3) Create a Jupyter Book

`jupyter-book create new_folder/`

![image](https://user-images.githubusercontent.com/22230774/201555147-133bf401-b2f3-4c83-b3c1-7aa70b47dcea.png)

> new_folder is the folder containing all the file needed to make a book


**_config.yml-**
```
          title: title of the book
          author: footer note
          logo: logo on sidebar 
```

**_toc.yml-**
```
        format : jb-book or jb-article
        root: intro (the landing page set as default)
        chapters: (this defines the different chapters in the book)
		- files: markdown
		- files: notebooks
```
**intro.md → This is the landing page**\
**markdown.md**\
**notebooks.ipynb**

## 4) Build a book

`jupyter-book build new_folder`

![image](https://user-images.githubusercontent.com/22230774/201555179-4d128f4e-9bb5-4022-8380-1b35a4908b43.png)

> This build the book using sphnix. → it executes the cells and cache the output 

&emsp; **Create your own data**\
&emsp;&emsp; Name it as mymarkdown.md\
&emsp;&emsp; Add it on _toc.yml under chapter files\
&emsp;&emsp; Build again `jupyter-book build new_folder`

## 5) Publish it Online

1. Create a repo or use any existing repo → get a repo link
2. Clone the repo to your local\
&emsp;&emsp;&emsp;&emsp; 1) git clone {repo_link}\
&emsp;&emsp;&emsp;&emsp; 2) cp -r new_folder/\* {repo_name_of_the_git}\
&emsp;&emsp;&emsp;&emsp; 3) cd {repo_name_in_the_git}
3. Install ghp-import\
`pip install ghp-import`
> This is a CLI that helps to put html files to git repo in a particular branch. It uses the current active repo that is being used

&emsp;&emsp;&emsp;&emsp; On the terminal inside the git folder path&emsp;`ghp-import -n -p -f _build/html/`

> This will push all the html to the gp-pages branch in the repo. 

## 6) To check it in the Branch
In the setting page → pages tab → url of the page























