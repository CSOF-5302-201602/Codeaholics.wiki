This guide has been made to have a quick reference to create a team project using github with a javaEE project and improve the time of development.

1. A designed Member must be the one who creates the repository in github, creation the .ignore file and this lines of code at the gitignore file.

# NetBeans specific #
*/nbproject/*
*/build/*
*/nbbuild/*
*/dist/*
*/nbdist/*
*/nbactions.xml
*/nb-configuration.xml

# Class Files #
*.class

# Package Files #
*.jar
*.war
*.ear

# virtual machine crash logs, see http://www.java.com/en/download/help/error_hotspot.xml
hs_err_pid*

# generic files to ignore
*~
*.lock
*.DS_Store
*.swp
*.out

2. The project of the laboratories can be export as .ZIP (File -> Import Project -> From ZIP..) for laboratories purpose the project must be save in the D:// location. (sometimes there are problem in other location such as de Desktop)

3. Inicialice the repository select the three files created by the exportation of porject and right click -> GIT -> Inicialize Repository.

4. Pull the remote repository, it will be merge with the existing project

5. Select all the files of the project, right click -> GIT -> Commit. Here you need to unselect all /nbproject/ files and other which aren´t part of the project such as build.xml files. Fill the commit field and click commit.

6. Slect again all the files project and right click -> GIT -> push.

7. Ready, your project is ready to your partners. Now they can clone easily!!



