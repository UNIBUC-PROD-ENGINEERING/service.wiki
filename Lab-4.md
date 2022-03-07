Testing

IntelliJ IDEA works with multiple testing frameworks, one of them being JUnit.

In this lab, you'll implement a couple of unit tests for your project using JUnit so that the coverage is more than 70%.

 
1. First off, prepare your project for testing. Open the _build.gradle_ file and configure it for JUnit.

* add the following section

``test {
useJUnitPlatform()
}``

* to the **dependencies** section, add

``testImplementation 'org.junit.jupiter:junit-jupiter-api:5.3.1'
testRuntimeOnly 'org.junit.jupiter:junit-jupiter-engine:5.3.1'
``

In IntelliJ, you can create a test class directly from the source code.
Just place the caret at the class definition for which you want to create the test, press Alt+Enter, and then select Create Test.

For more instructions, follow https://www.jetbrains.com/help/idea/create-tests.html