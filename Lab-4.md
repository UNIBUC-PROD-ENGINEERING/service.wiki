# Overview

In this lab, you'll implement a couple of unit tests for your project.
Overall, your test coverage will have to be >70%.

IntelliJ IDEA works with multiple testing frameworks, one of them being JUnit and it is what you'll be using today.

 
# Prepare your project for testing 
Open the _build.gradle_ file and configure it for JUnit.

* add the following section


```    

    test {
       useJUnitPlatform()
    }

```

* to the **dependencies** section, add

```

    testImplementation 'org.junit.jupiter:junit-jupiter-api:5.3.1'

    testRuntimeOnly 'org.junit.jupiter:junit-jupiter-engine:5.3.1'

```

# Create tests

In IntelliJ, you can create a test class directly from the source code.
Just place the caret at the class definition for which you want to create the test, press Alt+Enter, and then select Create Test.

Example
```

    package ro.unibuc.hello.dto;

    import org.junit.Test;
    import org.junit.jupiter.api.Assertions;

    import static org.junit.jupiter.api.Assertions.assertEquals;

    class GreetingTests {

        Greeting myGreeting = new Greeting(1, "John");

        @Test
        public void testID(){
            assertEquals(3, myGreeting.getmyid());
        }
    }

```

# Run tests

Select the module/package and launch the "Run Context Configuration" action. By default, it is mapped to Ctrl+Shift+F10 or ⌃⇧R.

# Explore test results and fix failed test cases
# Run with coverage
# Write more tests


