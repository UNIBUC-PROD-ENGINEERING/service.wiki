# Overview

In this lab, you'll extend the suite of tests in your project by adding integration tests. As we already discussed in the previous course, integration tests focus on integrating different layers of the application. This means no mocking is involved at this step.

# Integration Testing in Spring Boot

The integration tests need to start up a container to execute the test cases. 

Additional setup is required for this:

`@SpringBootTest` annotation is used when we need to bootstrap the entire container. The annotation works by creating the ApplicationContext that will be utilized in our tests. This means we can `@Autowire` any bean that's picked up by component scanning into our test:

```
package ro.unibuc.hello.service;

import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import ro.unibuc.hello.data.InformationRepository;
import ro.unibuc.hello.dto.Greeting;

@SpringBootTest
class HelloWorldServiceTestIT {

    @Autowired
    InformationRepository mockInformationRepository;

    @Autowired
    HelloWorldService helloWorldService;

    @Test
    void test_buildGreetingFromInfo_returnsGreetingWithInformation() {
        // Arrange
        String title = "Overview";

        // Act
        Greeting greeting = helloWorldService.buildGreetingFromInfo(title);

        // Assert
        Assertions.assertEquals(1, greeting.getId());
        Assertions.assertEquals("Overview : This is an example of using a data storage engine" +
                " running separately from our applications server!", greeting.getContent());
    }
}
```

# Integration Testing using other frameworks (Cucumber)

***

Useful Resources: 
* https://spring.io/guides/gs/testing-web/
