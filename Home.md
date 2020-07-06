## Welcome!

Welcome to the JavaKata project, Your Java training program! 
What is Kata? Kata is a Japanese word meaning literally "form". In martial arts, it means to develop by practicing the proper form in their body.

In this Java Training, you have to learn programming step by step by practice along with proper knowledge. 

But first you need to setup the requirements to this training.
<br>
<br>
<br>

## Setup Requirements
<br>
<br>

1. [Install Java specifically JDK 8](https://github.com/mikeey416/JavaKata/wiki#install-java-specifically-jdk-8-).<br>
2. [Install Intellij Community Edition](https://github.com/mikeey416/JavaKata/wiki#install-intellij-community-edition-).<br>
3. [Install Git for Windows](https://github.com/mikeey416/JavaKata/wiki#install-git-for-windows-).<br>
<br>
<br>

### Install Java specifically JDK 8 <br>
<br>
 
**Step 1**. You can download it from here [https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html). <br>
       For windows 10, choose `jdk-8u251-windows-x64.exe`. <br>
       For lower windows version that support only 32-bit, choose `jdk-8u251-windows-i586.exe`. <br>
       
**Step 2**. Once downloaded, run the installer and follow the installation wizard. This will install both the JDK and JRE.<br>
   For 64-bit such as windows 10, by default, installation directories are as follows:<br>
                **JDK** -  `C:\Program Files\Java\jdk1.8.0_251` <br>
                **JRE** - `C:\Program Files\Java\jre1.8.0_251` <br>
   <br>
   but for 32-bit, by default JDK  will be installed in directory `C:\Program Files\Java\jdk1.8.0_251`.<br>
                **JDK** -  `C:\Program Files (x86)\Java\jdk1.8.0_251` <br>
                **JRE** - `C:\Program Files (x86)\Java\jre1.8.0_251` <br>

   The main directory is C:\Program Files\Java\jdk1.8.0_251 or C:\Program Files (x86)\Java\jdk1.8.0_251. We will call this JAVA HOME.<br>
   <br>
**Step 3**. Include JDK 8 "bin" Directory in the Windows Environment PATH <br>
    <br>
    For Windows 10, <br>
    a. In windows start, search for `environment variables`, and click `Edit the system environment variables`. System Properties window shows up.<br>
           <img src="https://user-images.githubusercontent.com/63382360/86526623-e7357b80-bec8-11ea-92ef-9f2ec9c2a585.png" width="350" height="400"/>
       <br>
    b. Once , on the Advance Tab, click the `Environment Variables...` button. The Environment Variables will show up.<br>
           <img src="https://user-images.githubusercontent.com/63382360/86526651-3380bb80-bec9-11ea-875a-fedc9b22ef04.png" width="350" height="400"/>
       <br>
    c. Below, under System Variables, click the `New` button. Then set the JAVA_HOME. And Click ok. <br>
           <img src="https://user-images.githubusercontent.com/63382360/86526711-ebae6400-bec9-11ea-99ad-68074a70c32e.png" width="600" height="200"/>
       <br>
    d. You have to add the include the JAVA_HOME to the PATH variable now. Under System Variable, Look for `Path`. Select and Click `Edit` button.<br>
           <img src="https://user-images.githubusercontent.com/63382360/86526765-8dce4c00-beca-11ea-9b9f-500e45a356a1.png" width="600" height="200"/>
       <br>
    e. Once the Edit  environment variable window shows up, Click `New` button and enter `%JAVA_HOME%\bin`. Then click `OK` button. <br>   
           <img src="https://user-images.githubusercontent.com/63382360/86526784-cd953380-beca-11ea-891a-f3eba9e17285.png" width="300" height="350"/>
       <br>
    f. To check if you have set the java path properly, open the command prompt(CMD) and type the command `java -version`. It should show up `java version "1.8.0_251"` <br>
           <img src="https://user-images.githubusercontent.com/63382360/86526824-50b68980-becb-11ea-90c7-2216c96d4fc4.png" width="300" height="100"/>
        <br>
<br>
<br>
<br>
### Install Intellij Community Edition <br>

**Step 1**. Download and install Intellij Community Edition from [https://www.jetbrains.com/idea/download](https://www.jetbrains.com/idea/download). Choose Community Edition. <br>
**Step 2**. Open Intellij and Click Configure > Structure For New Project. <br>
           <img src="https://user-images.githubusercontent.com/63382360/86526982-f5859680-becc-11ea-902f-8bc5d73d9244.png" width="500" height="400"/>
           <br>
**Step 3**. Click the project SDK dropdown. If Java 8 is not yet added, Click Add SDK and Choose java 8 directory. Click `Apply` button and `Ok` button. <br>
           <img src="https://user-images.githubusercontent.com/63382360/86527006-341b5100-becd-11ea-9105-a79f7c4c9da8.png" width="300" height="100"/>
<br>
<br>
<br>    
### Install Git for Windows <br>
<br>

**Step 1**. Download Git for Windows here [https://git-scm.com/download/win](https://git-scm.com/download/win)<br>
              For Windows 10, Choose [64-bit Git for Windows Setup](https://github.com/git-for-windows/git/releases/download/v2.27.0.windows.1/Git-2.27.0-64-bit.exe), <br>
              For older Windows version, Choose [32-bit Git for Windows Setup](https://github.com/git-for-windows/git/releases/download/v2.27.0.windows.1/Git-2.27.0-32-bit.exe).<br>
<br>
**Step 2**. Once downloaded, install Git(use the default options by just keep on clicking next button)<br>
**Step 3**. To verify you have successfully installed git, in the command prompt(CMD), enter `git --version`, you will get the output of git version.<br>
<img src="https://user-images.githubusercontent.com/63382360/86529396-fc1f0880-bee2-11ea-9fa7-1b02632ab11b.png" width="150" height="50"/>
<br>