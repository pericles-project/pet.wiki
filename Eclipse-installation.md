The project can be imported into Eclipse using the m2eclipse extension:

1. Install the m2eclipse extension in eclipse; and the eclipse egit; 
This can be done with the [Eclipse Marketplace](http://marketplace.eclipse.org/).

2. Import the project from the git repository as a general project
 1. File -> Import... -> Git -> Projects from Git -> Clone URI
 2. URI: [https://github.com/pericles-project/pet/](https://github.com/pericles-project/pet/)
 3. Host: github.com; Repository path: /pericles-project/pet/; 
 4. Add your GitHub user name and passwort;

3. Convert it to a maven project
 1. Right click on project name
 2. Configure -> Convert to Maven Project

Afterwards you can [build the tool from within Eclipse](https://github.com/pericles-project/pet/wiki/Building-from-source).