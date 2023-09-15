## About
This API test framework was built on a 64 bit Windows 10 Machine latest 21H2 using:
- Amazon Corretto JDK17
- Gradle 8.2.1 (for runtime, just in case)
- IntelliJ IDEA Community or Enterprise
- Karate 1.4.0 or higher
- Gitbash

Tests are built using Karate's implementation of Cucumber/Gherkin with Annotations, and Groovy for Scripting inside feature files.

Main test folder location is at:
https://github.com/oscarbonollo/karate_skeleton/tree/main/src/test/java/features

Feel free to look at the sample test_openweather.feature file to familiarise yourself with karate's test syntax - this will run as part of our current demo and instructions:
https://github.com/oscarbonollo/karate_skeleton/blob/main/src/test/java/features/test_openweather.feature
 
## Pre-requisites and installation
**1)** Download and install Git for Windows Here:
https://github.com/git-for-windows/git/releases/download/v2.35.1.windows.2/Git-2.35.1.2-64-bit.exe

**2)** Download and install latest IntelliJ Community for Windows here:
https://www.jetbrains.com/idea/download/download-thanks.html?platform=windows

**3)** Download and install Amazon Corretto JDK17 here:
https://corretto.aws/downloads/latest/amazon-corretto-17-x64-windows-jdk.msi

**4)** In your Windows System Environment variables, verify your JAVA_HOME is set correctly to the location that Amazon Corretto 17 was installed. If this has not been added, please choose NEW and add it as below.

![image](https://user-images.githubusercontent.com/100067284/154906673-bbffffc1-3669-4624-b9a8-6d69a36f22bd.png)

**5)** Verify your JAVA_HOME is set correctly in your Windows System Variables: If this has not been added, please choose NEW and add it as below to your correct drive and install path as below:
![image](https://user-images.githubusercontent.com/100067284/154909543-523e87e3-8819-4830-9e60-c77f7a9bf414.png)

**6)** Open a gitbash session and type java -version to verify installed correctly
![image](https://user-images.githubusercontent.com/100067284/154913056-50d05969-7e4f-4019-935f-b8f8d99aa54a.png)

**7)** Download the Gradle binary 8.2.1 here:
https://gradle.org/next-steps/?version=8.2.1&format=bin

Extract the contents of the downloaded zip to a folder, in this example we extract to C:\build\gradle-6-7 for the purposes of configuration and system variables.

**8)** Just like we did with Java setup, please click your Windows Start Menu, type 'environment' and select 'Edit the system environment variables'. This time we will add a User variable by editing the PATH.
![image](https://user-images.githubusercontent.com/100067284/154917546-9f39cc27-adb8-4f55-8532-938e41093db9.png)

**9)** Then select New and add the a new User variable for the location of your C:\gradle-8.2.1\bin folder.
![image](https://user-images.githubusercontent.com/100067284/154915083-27c69fda-8b88-4eeb-a803-2585c526ca58.png)

**10)** Open a new Gitbash terminal and type gradle -v to verify install was successful.
![image](https://user-images.githubusercontent.com/100067284/154916489-d957a59d-c449-4e7c-a27e-a629e813a07f.png)

## Checking out and building the project
1) Open a gitbash terminal, and create a folder you would like to checkout the project to. In this example we will use c:\projects

2) Clone the karate_skeleton master branch by running the following command inside your projects folder:
<pre>
git clone https://github.com/oscarbonollo/karate_skeleton.git
</pre>

The project should download successfully and will now be ready for import into IntelliJ
![image](https://user-images.githubusercontent.com/100067284/154918831-72ec39e9-6929-4655-8ad7-75362a1d4b5e.png)

3) Open your IntelliJ, and click on Open -> double click on the location of your karate_skeleton/ folder.
![image](https://user-images.githubusercontent.com/100067284/154919324-972219b6-b1fe-4c0c-9430-74aa533a4faa.png)

4) Go to the File -> Project Structure Menu in IntelliJ, make sure your Project Settings are as follows:
![image](https://user-images.githubusercontent.com/100067284/154919577-ab6455fc-7268-439e-91ec-700b309f14b1.png)

5) Go to the SDK settings below and make sure they are the same as the following image:
![image](https://user-images.githubusercontent.com/100067284/154919686-c514f2d0-5a7c-4f8b-84f8-e4b4a765bd09.png)

6) Open File -> Settings and search for 'Gradle'. Please make sure the runner is 'IntelliJ Idea' and the settings match as below:
![image](https://user-images.githubusercontent.com/100067284/155040747-fc4cffb7-3a42-41f6-8629-cb5dd0f1f801.png)


7) Go to the Build menu in IntelliJ and select the Build option as below:
![image](https://user-images.githubusercontent.com/100067284/154920079-4251b87e-2ac5-4b12-8b7a-a93a6d12b070.png)

8) The build should succeed - some packages may download before hand so give it a chance to index and finish before doing so.
![image](https://user-images.githubusercontent.com/100067284/154920252-222d37b0-7fb0-4a49-bd5a-735acd130de8.png)

9) Go to the src/test/java/core/KarateRunner.Java class and right click on it then select 'Run KarateRunner'
![image](https://user-images.githubusercontent.com/100067284/154920735-571e7241-6a92-4461-9f7a-bf44255c29ac.png)

10) IntelliJ should automatically detect that you have Junit5 tests associated with this Class, and run as below with all three tests passing:
![image](https://user-images.githubusercontent.com/100067284/154921173-53321cb2-2e44-4f6c-8eeb-b3c6896dfbfc.png)

11) Test reports will be automatically generated at target/karate-reports/karate-summary.html. Right click on the file in IntelliJ and open in Google Chrome for best results.

## Advanced Runtime / Commandline / CICD Options
If the Gradle wrapper task fails for whatever reason please use the 'Gradle Method' in option 2.

This is also where we will show off the use of Annotations to run a particular feature file, or tests within a feature file:

### Option 1 - The Gradle Wrapper Method
Open a new gitbash terminal, and type the following command inside your karate_skeleton/ folder
<pre>
gradle wrapper --gradle-version 8.2.1 --distribution-type all
</pre>

Once this is completed, then run the project using the gradle wrapper bundled with the project from now on:
<pre>
./gradlew clean test -Dkarate.options"--tags @OpenWeather classpath:features" -Dkarate.env=myEnv -i
</pre>

You should then see the following summary, as well as be able to scroll up the logs in real-time that are generated on command line:

![image](https://user-images.githubusercontent.com/100067284/154924906-d5abd195-81d2-4b6c-aefb-c78b3c89975e.png)

Test reports will output to C:/projects/karate_skeleton/build/karate-reports/karate-summary.html

### Option 2 - The Gradle Runtime Method
This is just in the event you have issues running via the gradle wrapper task:

From the karate_skeleton/ folder run the following command. 
<pre>
gradle clean test -Dkarate.options"--tags @OpenWeather classpath:features" -Dkarate.env=myEnv -i
</pre>

Output and reporting should be identical to the behaviour covered in Option 1:

