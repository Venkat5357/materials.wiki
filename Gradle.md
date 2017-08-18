Gradle:- 
* Similar to Maven it's build by convention.
* Written in Java but the build language is a DSL(Domain specific language) that's written in Groovy.
* Supports Dependencies(Ivy and Maven dependencies)
* Supports Multi-Project Builds
* Gradle is task based and plugins provides tasks to use.


Gradle vs Maven:-

* 

Gradle Builds:-
* consists of build file typically build.gradle.
* This contains tasks - And plugins,dependencies
* apply plugin: 'java' specified in build.gradle file- uses java standard sturcture to create project.
* Marked UP-TO-DATE when run Gradle is noting to do.
* Builds Hierarchy of tasks to execute on our behalf.

Build Script:- 
* Uses Groovy 
* In Gradle build script,the top level object is project


Gradle Wrapper:- 
* Carries the gradle version along with the gradle file.
* Wrapper task is it setups something called the Gradle Wrapper.
* creates gradlew,gredlew.bat and gradle folder in project source directory.
* ablility to carry the gradle version along with itself and use the correct version to build applications.

Gradle Tasks:-
* code that Gradle will execute for us.
* all these tasks have a lifecycle.(Intiliazaiton phase,configuration phase and there's the execution phase).
* has properties.
* has actions - code that's going to execute and task actions are broken into 2 distinct parts - first action and last action
* first action - code that you know has to execute before other code within the task(doFirst{})
* last action - code that executes as part of the task.(doLast{} you can use << (left shift operator) instead of call doLast explictily.)
* has dependencies - one task may be depend on another.

Gradle Build Phases:-
 * Initialization phase (used to configure multi-project builds).
 * Configuration phase - (executes code in the task that's not the action.ex sets description and resolve dependencies).
 * Execution Phase - (executes the taks actions ex:- doFirst and doLast actions).
 
Setting Properties in Gradle :-
* done using local variables,ex def projectVersion = "2.0" - aviable with in the scope (particular build file)
* if you want larger scope that might share across my project use Extra properties (ex: project.ext.projectVersion or ext.projectVersion- available to multiple build files)

Creating Tasks:-
* define project.taks('Task1') equvilant to task('Task1) equvilant to task "Task1" (without brackets)
* You can define taks with out using project keyword use task('Task1)
* after defining task you can specify properties?(ex:Task1.description="Task 1 Description")

Defining Dependencies:
* Each task has a dependsOn method that we can use and we can pass dependsOn method that this task depends on.
* Ex : - Task6.dependsOn Task5 OR task6.dependsOn Task4, task5
* Gradle will determine the dependency order.
* othere ways of defining dependencies(mustRunAfter,shouldRunAfer,finalizedBy)
* mustRunAfter - says this task must run after another defined task.
* shouldRunAfter - says this task must run after another defined task but it igonores circular dependencies.
* finalizedBy - inverted dependency.

SourceSets:-
* Gradle has a concept called SourceSet - to define where we want our sources.
* Can configure project layout using a source set.

Sample :-

sourceSets{
 main{
  java{
	srcDir 'src/java'
  }
  resources{
	srcDir 'src/resources'
  }
 
 }
}

Gradle Dependencies:-

gradle -q dependencies - list dependencies
define dependencies in build.gradle file 
dependencies {
	compile files ('lib/.jar','lib/test.jar') - used for specifying local jars
	compile group: 'log4j' name: 'log4j' version: '1.2.17' -- shortname syntax:'log4j:log4j:1.2.17'

}

Gradle Testing :- 




MultiProject Builds:-
* Add top level settings.gradle and list of all the projects in the build.
* Add top level build.gradle file - configures all of the projects in this multi-project build,add all information that's common to all projects and add dependencies between these projects.
build.gradle  - allprojects { - applies to all projects
	apply plugins: 'java'
}


Gradle Deamon:-
* every time we do gradle build each time gradle has to relaunch the JVM to run the build.
* to reuse the already exisiting vm - use deamon.
command : - gradle --deamon build
 setting up Deamon :-
 * 2 ways to set up deamon 
 * one is set an environment variable called grale opt and insidie there specify a -d flag to turn the deamon on.
 * Best way specify property in gradle.properties file (org.gradle.deamon=true) 
 * --no-deamon to turnoff the deamon. 
 



Gradle Loggin:-

-q - for quiet logging.

Sample Taks:

task Task1 {
 description "Combining properties and actions"
 dependsOn taks5
 doLast{
	println("this is groovy taks")
 }
}

* Other Build tools like Maven and ANT(Another Neat tool)