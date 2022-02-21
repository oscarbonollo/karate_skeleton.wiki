## About
This API test framework was built on a 64 bit Windows 10 Machine latest 21H2 using:
- Amazon Corretto JDK11
- Gradle 6.7 (for runtime, just in case)
- IntelliJ IDEA Community Version 2021.3.2
- Karate 1.1.0.RC1
- Gitbash

Tests are built using Karate's implementation of Cucumber/Gherkin with Annotations, and Groovy for Scripting inside feature files.

Main test folder location is at:
https://github.com/oscarbonollo/karate_skeleton/tree/main/src/test/java/features

Feel free to look at the sample test_openweather.feature file to familiarise yourself with karate's test syntax - this will run as part of our current demo and instructions
https://github.com/oscarbonollo/karate_skeleton/tree/main/src/test/java/features
 
## Pre-requisites and installation
Download and install Git for Windows Here:
https://github.com/git-for-windows/git/releases/download/v2.35.1.windows.2/Git-2.35.1.2-64-bit.exe

Download and install latest IntelliJ Community for Windows here:
https://www.jetbrains.com/idea/download/download-thanks.html?platform=windows

Download and install Amazon Corretto JDK11 here:
https://corretto.aws/downloads/latest/amazon-corretto-11-x64-windows-jdk.msi

In your Windows System Environment variables, verify your JAVA_HOME is set correctly to the location that Amazon Corretto 8 was installed as below: If this has not been added, please choose NEW and add it as below to your correct drive and install path.
![image](https://user-images.githubusercontent.com/100067284/154906673-bbffffc1-3669-4624-b9a8-6d69a36f22bd.png)

Verify your JAVA_HOME is set correctly in your Windows System Variables: If this has not been added, please choose NEW and add it as below to your correct drive and install path as below:
![image](https://user-images.githubusercontent.com/100067284/154909543-523e87e3-8819-4830-9e60-c77f7a9bf414.png)

Open a gitbash session and type java -version to verify installed correctly
![image](https://user-images.githubusercontent.com/100067284/154913056-50d05969-7e4f-4019-935f-b8f8d99aa54a.png)

Download the Gradle binary 6.7 here:
https://gradle.org/next-steps/?version=6.7&format=bin

Extract the contents of the downloaded zip to a folder, in this example we extract to C:\build\gradle-6-7 for the purposes of configuration and system variables.

Just like we did with Java setup, please click your Windows Start Menu, type 'environment' and select 'Edit the system environment variables'. This time we will add a User variable by editing the PATH.
![image](https://user-images.githubusercontent.com/100067284/154917546-9f39cc27-adb8-4f55-8532-938e41093db9.png)

Then select New and add the a new User variable for the location of your C:\build\gradle-6.7\bin folder.
![image](https://user-images.githubusercontent.com/100067284/154915083-27c69fda-8b88-4eeb-a803-2585c526ca58.png)

11. Open a new Gitbash terminal and type gradle -v to verify install was successful.
![image](https://user-images.githubusercontent.com/100067284/154916489-d957a59d-c449-4e7c-a27e-a629e813a07f.png)

## Checking out and building the project
