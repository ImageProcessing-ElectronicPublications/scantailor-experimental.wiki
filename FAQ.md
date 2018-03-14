### 1. What does the question mark on a thumbnail in the preview panel mean?

![](https://d.radikal.ru/d42/1803/13/19c3217ec016.png)

It means that this page has not yet passed the current stage, and therefore, ST can not display it as being processed at this stage. For example, if the current stage is DESKEW, non-processed pages will be displayed without slope compensation and with a question mark. It is also possible that the page has passed the current stage, but after that, some changes were made that require the reprocess of this stage. For example, the page had passed the SPLIT PAGES stage, but after that you made changes at FIX ORIENTATION.
 


### 2. I'm not allowed to do Output, saying that I need to complete previous stages - but I've already  passed them !

![](https://a.radikal.ru/a17/1803/a7/8fc74b5b5f77.png)

It means, that after processing all the previous stages, you went several steps back and changed something. In this case, you will have to do batch processing at the stages "SELECT CONTENT" or "MARGINS" ("Page Layout") again. Do not worry, reprocessing will be finished much faster than the first time, because probably it will affect only several changed pages.
 


### 3. I started working on a scantailor project, but missed some pages. Can I add them to the existed project?

At all stages of the processing, it is possible to add / delete files from the project using the pop-up menu, which is called  by right-clicking on a page thumbnail. The new files don't have to be in the same directory. In fact, they are not even required to have names distinct from those files that are already in the project. If you try to add a file with an explicitly wrong DPI, the program will call the Fix DPI dialog.

![](https://d.radikal.ru/d36/1803/2b/28efc4b9e3fa.png)


