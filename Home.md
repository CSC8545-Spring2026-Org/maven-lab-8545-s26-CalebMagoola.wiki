# Maven Lab Wiki <br>
## Part 1
### Step 14
* Expand the project to view the directory structure and files within: We can clearly see the conventional maven project structure with the src file > main > java > edu > studio > sample > ConsoleApp.java. Similarly the test directory follows the same structure making it predicatable and easy to locate/organize as you work with multiple maven projects. I do find it interesting that there is an src folder as well as an src/main/java folder and I wonder why that is.
### Step 15
* Identify the key sections of the pom.xml: The key sections of the pom.xml appear to be properties, dependencies, and build along with the project header.

## Part 2
### Step 2
* Results of Maven Clean: From the maven clean we reset our target directory so now it's empty. It also gave the following output.
<br>
[INFO] Scanning for projects...<br>
[INFO] <br>
[INFO] [1m------------------------< [0;36medu.studio:maven-lab[0;1m >------------------------[m<br>
[INFO] [1mBuilding maven-lab 0.0.1-SNAPSHOT[m<br>
[INFO]   from pom.xml<br>
[INFO] [1m--------------------------------[ jar ]---------------------------------[m<br>
[INFO] <br>
[INFO] [1m--- [0;32mclean:3.2.0:clean[m [1m(default-clean)[m @ [36mmaven-lab[0;1m ---[m<br>
[INFO] Deleting /Users/calebmagoola/Documents/GitHub/maven-lab-8545-s26-CalebMagoola/target<br>
[INFO] [1m------------------------------------------------------------------------[m<br>
[INFO] [1;32mBUILD SUCCESS[m<br>
[INFO] [1m------------------------------------------------------------------------[m<br>
[INFO] Total time:  0.138 s<br>
[INFO] Finished at: 2026-03-28T16:43:38-04:00<br>
[INFO] [1m------------------------------------------------------------------------[m<br>

### Step 3
* Was your build successful?: Yes my build was successful!
* Where is the compiled code (i.e., where are the *.class files), according to the output?: target/classes
* Outside of Eclipse, navigate to the directory in your answer to (b). (Hint: Right-click project->Show In->System Explorer.) 
* How many compiled source classes are there? I see just 1 class file that was compiled. I think that's what I expected.
* How many compiled test classes? Is this what you expected? I don't see any compiled test classes. I know i have a test file though.
* Output 
<br>
[INFO] Scanning for projects...<br>
[INFO] <br>
[INFO] [1m------------------------< [0;36medu.studio:maven-lab[0;1m >------------------------[m<br>
[INFO] [1mBuilding maven-lab 0.0.1-SNAPSHOT[m<br>
[INFO]   from pom.xml<br>
[INFO] [1m--------------------------------[ jar ]---------------------------------[m<br>
[INFO] <br>
[INFO] [1m--- [0;32mclean:3.2.0:clean[m [1m(default-clean)[m @ [36mmaven-lab[0;1m ---[m<br>
[INFO] Deleting /Users/calebmagoola/Documents/GitHub/maven-lab-8545-s26-CalebMagoola/target<br>
[INFO] <br>
[INFO] [1m--- [0;32mresources:3.3.1:resources[m [1m(default-resources)[m @ [36mmaven-lab[0;1m ---[m<br>
[INFO] skip non existing resourceDirectory /Users/calebmagoola/Documents/GitHub/maven-lab-8545-s26-CalebMagoola/src/main/resources<br>
[INFO] <br>
[INFO] [1m--- [0;32mcompiler:3.13.0:compile[m [1m(default-compile)[m @ [36mmaven-lab[0;1m ---[m<br>
[INFO] Recompiling the module because of [1mchanged source code[m.<br>
[INFO] Compiling 1 source file with javac [debug target 25] to target/classes<br>
[INFO] [1m------------------------------------------------------------------------[m<br>
[INFO] [1;32mBUILD SUCCESS[m<br>
[INFO] [1m------------------------------------------------------------------------[m<br>
[INFO] Total time:  0.489 s<br>
[INFO] Finished at: 2026-03-24T19:24:24-04:00<br>
[INFO] [1m------------------------------------------------------------------------[m<br>

### Step 4
* Now that I cleaned, the compiled file is gone!

### Step 5
* Was anything new compiled this time? What was it and where is it located?: The tests file was compiled (SampleTest.class) Located underneath target/test classes/edu/studio/sample/
* Did your tests pass?: Yes they passed
* How many tests were run? Name the test(s): Only one test ran ("Running edu.studio.sample.SampleTest")
* Search the Console output for the word “plugin”. List all plugins found in the output in your Lab Report: resources:3.3.1, compiler:3.13.0, surefire:3.5.5

### Step 6
* a. What is the final output of the package phase?: It was a successful build but it first cleaned then ran tests. I think it built a jar at the very end.
* b. What new plugin was invoked to produce the final output?: assembly:3.8.0
* c. Navigate to the ‘target’ directory outside of Eclipse. Expand maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar (you can use a tool like 7zip to open an archive) and describe its contents in your Lab Report. Is it what you expected: It was kind of what I expected, as I can see no test code made it into the jar and I would presume the meta-inf folder holds the meta data and the dependencies. I think the structure is a bit more shallow than I expected though.

### Step 7
* The output was "Hello Maven"

### Step 8
* I learned about maven project structures, the lifecycle of a build and common trouble shooting, as well as the role of tests within this process. This greatly cleared up some questions I had during my DevOps class about builds and the value/role of automation.