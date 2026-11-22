## Setting up project using IntelliJ IDEA
### Cloning project
1. Open IntelliJ IDEA
2. Create new project from GIT repository
* If no project is opened, then
In "Projects and Files" section select "Clone Repository"

![New Project from Welcome screen](https://github.com/JanisDzalbe/selenium_java/blob/main/img/setup/new_project_get_from_vcs.png)

* If existing project is opened, then
Select "File" -> "New" -> "Get from Version Control..."

![New Project from Development screen](https://github.com/JanisDzalbe/selenium_java/blob/main/img/setup/new_project_get_from_vcs_2.png)

3. Set "URL" and "Directory" for the project
* Use `https://github.com/JanisDzalbe/selenium_java.git` for "URL"

![Creating project from Git repo](https://github.com/JanisDzalbe/selenium_java/blob/main/img/setup/copy_clone_url.png)

![Creating project from Git repo](https://github.com/JanisDzalbe/selenium_java/blob/main/img/setup/git_project_from_vcs.png)

4. Select "Clone"
* Select how to open project if asked - "This Window" or "New Window" (presence of this pop-up is controlled by user settings)
* Select "Trust Project" if prompted

![Trust Project created from Git repo](https://github.com/JanisDzalbe/selenium_java/blob/main/img/setup/new_project_trust.png)

### Setting up Java and libraries
1. Select "File" -> "Project Structure..."

![Open Project Structure](https://github.com/JanisDzalbe/selenium_java/blob/main/img/setup/open_project_structure.png)

2. Set Project SDK.
*Has to be at least Java 1.8 and Project language level at least 8*

![Project Structure](https://github.com/JanisDzalbe/selenium_java/blob/main/img/setup/project_structure_java.png)

### Install dependencies
1. On right side, select "Maven" (letter 'm')
2. Select "Reload All Maven Projects"

![Reload All Maven Projects](https://github.com/JanisDzalbe/selenium_java/blob/main/img/setup/maven_reload_all.png)

3. In some cases you might need to close and re-open project for all changes to take place

### Driver setup

See [WebDriver Setup](https://github.com/JanisDzalbe/selenium_java/wiki/WebDriver-Setup)