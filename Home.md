Welcome to the spring-boot-custom-annotation-aop wiki!

### What is an AOP Annotation?
it is a way for adding behavior to existing code without modifying that code.<br>
### Maven Dependency
First, let’s add our Maven dependencies.

For this example, we’ll be using Spring Boot, as its convention over configuration approach lets us get up and running as quickly as possible:
 
`<dependencies>`<br/>
   ` <dependency>`<br/>
       ` <groupId>org.springframework.boot</groupId>`<br/>
       ` <artifactId>spring-boot-starter-aop</artifactId>`<br/>
   ` </dependency>`<br/>
`</dependencies>`<br/>
Note that we’ve included the AOP starter, which pulls in the libraries we need to start implementing aspects.

### Creating our Custom Annotation
The annotation we are going to create is one which will be used to log the amount of time it takes a method to execute. Let’s create our annotation:

`@Target(ElementType.METHOD)`<br/>
`@Retention(RetentionPolicy.RUNTIME)`<br/>
`public @interface LoggedInBy{`<br/>
 String id() default "0";
String name() default "'DEFAULT'";  
`}`<br/>
Although a relatively simple implementation, it’s worth noting what the two meta-annotations are used for.

The *@Target* annotation tells us where our annotation will be applicable. Here we are using *ElementType.Method*, which means it will only work on methods. If we tried to use the annotation anywhere else, then our code would fail to compile. This behavior makes sense, as our annotation will be used for logging method execution time.

And *@Retention* just states whether the annotation will be available to the <b>JVM at runtime</b> or not. By default it is not, so Spring AOP would not be able to see the annotation. This is why it’s been reconfigured.

### Creating our Aspect
 This is just the module that will encapsulate our cross-cutting concern, which is our case is method execution time logging. 


`@Aspect`<br/>
`@Component`<br/>
`public class ExampleAspect {`<br/>
 
`}`<br/>
We’ve also included the @Component annotation, as our class also needs to be a Spring bean to be detected. Essentially, this is the class where we will implement the logic that we want our custom annotation to inject.

### Creating our Pointcut and Advice
This will be an annotated method that lives in our aspect:


`@Around("@annotation(LoggedInBy)")`<br/>
`public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {`<br/>
   ` return joinPoint.proceed();`<br/>
`}`<br/>
Technically this doesn’t change the behavior of anything yet, but there’s still quite a lot going on that needs analysis.

First, we have annotated our method with @Around. This is our advice, and around advice means we are adding extra code both before and after method execution. There are other types of advice, such as before and after but they will be left out of scope for this article.

Next, our @Around annotation has a point cut argument. Our pointcut just says, ‘Apply this advice any method which is annotated with @LoggedInBy.’ There are lots of other types of pointcuts, but they will again be left out if scope.

The method LoggedInBy() itself is our advice. There is a single argument, ProceedingJoinPoint. In our case, this will be an executing method which has been annotated with @LoggedInBy. 

Finally, when our annotated method ends up being called, what will happen is our advice will be called first. Then it’s up to our advice to decide what to do next. In our case, our advice is doing nothing other than calling proceed(), which is the just calling the original annotated method.

### Logging our Execution Time
Now we have our skeleton in place, all we need to do is add some extra logic to our advice. This will be what logs the execution time in addition to calling the original method. Let’s add this extra behavior to our advice:


`@Around("@annotation(LoggedInBy)")`<br/>
`public Object LoggedInBy(ProceedingJoinPoint joinPoint) throws Throwable {`<br/>
  `  long start = System.currentTimeMillis();`<br/>
 
    `Object proceed = joinPoint.proceed();`<br/>
 
   ` long executionTime = System.currentTimeMillis() - start;`<br/>
 
   ` System.out.println(joinPoint.getSignature().getName() + " executed in " + executionTime + "ms");`<br/>
   ` return proceed;`<br/>
`}`<br/>
Again, we’ve not done anything that’s particularly complicated here. We’ve just recorded the current time, executed the method, then printed the amount of time it took to the console. We’re also logging the method signature, which is provided to use the joinpoint instance. We would also be able to gain access to other bits of information if we wanted to, such as method arguments.

Now, let’s try annotating a method with @LoggedInBy, and then executing it to see what happens. Note that this must be a Spring Bean to work correctly:

`@LoggedInBy`<br/>
`public void serve() throws InterruptedException {`<br/>
    `Thread.sleep(2000);`<br/>
`}`<br/>
After execution, we should see the following logged to the console:

*void serve() executed in 2030ms*
### Conclusion
In this article, we’ve leveraged Spring Boot AOP to create our custom annotation, which we can apply to Spring beans to inject extra behavior to them at runtime.