# i2i-Academy-SpringBoot-1

This repository contains a foundational Spring Boot web application. It demonstrates local environment setup and cloud deployment on an AWS EC2 virtual machine.

Application File:

In this file we run the SpringBoot applications. This is going to build backend system of our website. 
    
    package com.i2i.academy;
    
    import org.springframework.boot.SpringApplication;
    import org.springframework.boot.autoconfigure.SpringBootApplication;
    
    @SpringBootApplication
    public class Application {
        public static void main(String[] args) {
            SpringApplication.run(Application.class, args);
        }
    }


WelcomeController File:

This file was created to show that our web application is successfully running and built with SpringBoot.
    
    package com.i2i.academy;
    
    import org.springframework.web.bind.annotation.GetMapping;
    import org.springframework.web.bind.annotation.RestController;
    
    @RestController
    public class WelcomeController {
    
        @GetMapping("/")
        public String welcomeMessage() {
            return "Welcome to i2i Academy";
        }
    }


Cloud Deployment:

To see these result with our virtual machine we have to merge these files and transport to the VM. After that we can successfully connect the website.
