
## From HelpNDoc basic Markdown files to nice looking MkDocs documentation - an innovative idea ##

## Abstract ##


**[HelpNDoc](https://www.helpndoc.com/)** is a modern help authoring tool. It can automatically generate **Microsoft CHM** help files, **standard HTML** documentation pages, complete **Word** or **PDF** documents, cross-platform **Qt Help**, **Markdown** documents or whole **eBooks** without any extra work.

And although the output Word, HTML and PDF documents are well presented and formatted, the MarkDown files definitely need much more than just a final touch to meet the Customers and Technical Writers high expectations and demands.

The innovative idea that we will focus on in this user guide is about how to create MarkDown files not from the traditional HelpNDoc export option, but to generate them using a script written in Object Pascal (the only programming language that is allowed in the HelpNDoc sripting system).


## Prerequisites ##


Before you begin, there are a few things that you need:

1. **[HelpNDoc](https://www.helpndoc.com/) version 8.0.0** and above 
2. **[MkDocs Static Site Generator](https://www.mkdocs.org/) version 1.4** and above using **[Theme Material](https://squidfunk.github.io/mkdocs-material/)** and **[Admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/)** added
3. **[A test HelpNDoc file](https://github.com/tbioniq/docs/blob/main/Sharper.hnd)** with a structure similar to the following:

![](https://github.com/tbioniq/docs/blob/main/hnd_test_file_structure.jpg)

4. **[An Object Pascal script](https://github.com/tbioniq/docs/blob/main/HND_to_MD_Converting_Script.pas)** to generate your Markdown file
5. **[A picture from the movie:](https://github.com/tbioniq/docs/blob/main/sharper2.jpg)**

![](https://github.com/tbioniq/docs/blob/main/sharper.jpg)


## Steps to follow ##


### 1. Open the test .hnd file in HelpNDoc and go to the **Tools** menu: ###

![](https://github.com/tbioniq/docs/blob/main/hnd_tools.jpg)

### 2. Click on the script API icon: ###

![](https://github.com/tbioniq/docs/blob/main/hnd_tools_api_script.jpg)

### 3. In the **Script authoring and execution** screen click on **Load script**: ###

![](https://github.com/tbioniq/docs/blob/main/script_window_1.jpg)

### 4. Select the script file and click on **Open**: ###

![](https://github.com/tbioniq/docs/blob/main/script_window_2.jpg)

### 5. After the script is successfully loaded, click on **Run script**: ###

![](https://github.com/tbioniq/docs/blob/main/script_window_3.jpg)

### 6. In case the build succeeds without any messages, click on **Close**: ###

![](https://github.com/tbioniq/docs/blob/main/script_window_4.jpg)

### 7. Copy the newly generated Markdown file and the movie picture in your MkDocs documents folder: ###

![](https://github.com/tbioniq/docs/blob/main/mkdocs_markdown.jpg)

### 8. Reload the MkDocs page to display the new Markdown file. ###


## Result ##


Your Markdown file is very well formatted and has a new fresh look:

![](https://github.com/tbioniq/docs/blob/main/themovie_1.jpg)

![](https://github.com/tbioniq/docs/blob/main/themovie_2.jpg)

### In comparison with the traditional HelpNDoc export: ###

1) There is no single Markdown file but several are created, one for each topic:

![](https://github.com/tbioniq/docs/blob/main/hndexport.jpg)

2) The "look and feel" in MkDocs is very different and less impressive. 
The topics are arranged in the Header part in alphabetical order instead of their inital sequence:

![](https://github.com/tbioniq/docs/blob/main/mkdocs_hnd_markdown.jpg)


## Conclusion ##

This innovative approach allows you to generate your own MarkDown files from HelpNDoc and, using just a bit of programming, to create great looking documentation.


