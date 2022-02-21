## About
This API test framework was built on a 64 bit Windows 10 Machine latest 21H2 using:
- Amazon Corretto JDK11
- Gradle 6.7 (for runtime, just in case)
- IntelliJ IDEA Community Version 2021.3.2
- Karate 1.1.0.RC1

I have used JUnit5 as the test runner of choice, and the framework runs karate's implementation of Cucumber with Groovy scripting at test runtime.

Recommend using your own personal Windows machine rather than something tied down to a corporate network as this could cause issues with dependencies and runtime issues (or potentially access to your environment variables)

## Pre-requisites and installation
1. Download and install Amazon Corretto JDK11 here:
https://corretto.aws/downloads/latest/amazon-corretto-11-x64-windows-jdk.msi

2. When you install please be sure to enable setup JAVA_HOME and PATH options if they are not enabled by default:
![image](https://user-images.githubusercontent.com/100067284/154906673-bbffffc1-3669-4624-b9a8-6d69a36f22bd.png)

