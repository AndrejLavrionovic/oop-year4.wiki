## \#1 How to synchronize remote github repository with eclispe project

I thing different developers can tell different approaches about how to synchronize remote github repository with local eclipse project. Most of them will describe the publishing created project remotely, that is new project is created using eclipse first, and pushing it into github with creation new remote repository. Probably this is easiest and most proper approach, but I want to describe another way with counter-manner. As I can see the benefit of this approach is organizing the github without consideration of external features, such us programming language, IDE, tools etc. The drawback is the possibility of conflicts if some local and remote items will have similarity in further. In the scenario, that I going to describe, conflict situation is impossible. The main requirement is **DO NOT** create remote .gitignore file. So:

* I created new Github repository and named it *oop-year4*
* After writing of description I choose *GNU GENERAL PUBLIC LICENSE* and ticked '**Include README**' .
* I modified README file using github editor and committed. (some other github features was also done).
* Next I created *New Java Project* using eclipse.
* I added ReflectionExample.java file provided by John Healy into project environment.
* Using command prompt I initialized git repository in the project root repository
```bash
    cd /path/to/the/project/root/directory/
    git init
```
* In the project root directory I created .gitignore file and using command prompt (cat > .gitignore) added eclipse supporting files:
    * .classpath
    * .project
    * .settings/
    * bin/
* Then using command prompt I created git remote and fetched-pulled remote content.
```git
git remote add project https://github.com/user/repository
git fetch project master
git pull project master
```
* After successful remote pulling I added and committed local changes.
* On the end I pushed changes on the github.
```git
git add .
git commit -m "commit"
git push project master
```
### Summary
Every project is starting with its organization and planning. I tried to adjust the information and specifications of project using tools provided by github. Only, when I have got a picture of what the project is look like, I start to work locally and synchronized with github.