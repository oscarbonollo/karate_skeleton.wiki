## About
This API test framework was built on a 64 bit Windows 10 Machine latest 21H2 using:
- Amazon Corretto JDK11
- Gradle 6.7 (for runtime, just in case)
- IntelliJ IDEA Community Version 2021.3.2
- Karate 1.1.0.RC1

Tests are built using Karate's implementation of Cucumber/Gherkin with Annotations, and Groovy for Scripting inside feature files.

Main test folder location is at:
https://github.com/oscarbonollo/karate_skeleton/tree/main/src/test/java/features

Feel free to look at the sample test_openweather.feature file to familiarise yourself with karate's test syntax - this will run as part of our current demo and instructions
https://github.com/oscarbonollo/karate_skeleton/tree/main/src/test/java/features
 
## Pre-requisites and installation
1. Download and install Amazon Corretto JDK11 here:
https://corretto.aws/downloads/latest/amazon-corretto-11-x64-windows-jdk.msi

2. When you install please be sure to enable setup JAVA_HOME and PATH options if they are not enabled by default:
![image](https://user-images.githubusercontent.com/100067284/154906673-bbffffc1-3669-4624-b9a8-6d69a36f22bd.png)

3. Verify your JAVA_HOME is set correctly in your Windows System Variables: If this has not been added, please choose NEW and add it as below to your correct drive and install path as below:
![image](https://user-images.githubusercontent.com/100067284/154909543-523e87e3-8819-4830-9e60-c77f7a9bf414.png)

4. Verify your JAVA_HOME is set correctly in your Windows System Variables: If this has not been added, please choose NEW and add it as below to your correct drive and install path as below:
![image](https://user-images.githubusercontent.com/100067284/154909543-523e87e3-8819-4830-9e60-c77f7a9bf414.png)

