# **Spring application context with examples:**

1. **AnnotationConfigApplicationContext**:
   This application context is used when you have configured your Spring beans using Java-based configuration annotated with `@Configuration`.

   ```java
   // Java configuration class
   @Configuration
   public class AppConfig {
       @Bean
       public MyBean myBean() {
           return new MyBean();
       }
   }

   // Main class
   public class Main {
       public static void main(String[] args) {
           AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
           MyBean bean = context.getBean(MyBean.class);
           bean.doSomething();
           context.close();
       }
   }
   ```

2. **ClassPathXmlApplicationContext**:
   This application context is used when you have configured your Spring beans using XML-based configuration located in the classpath.

   ```xml
   <!-- applicationContext.xml -->
   <beans>
       <bean id="myBean" class="com.example.MyBean"/>
   </beans>
   ```

   ```java
   // Main class
   public class Main {
       public static void main(String[] args) {
           ClassPathXmlApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");
           MyBean bean = context.getBean(MyBean.class);
           bean.doSomething();
           context.close();
       }
   }
   ```

3. **FileSystemXmlApplicationContext**:
   This application context is used when you have configured your Spring beans using XML-based configuration located in the filesystem.

   ```java
   // Main class
   public class Main {
       public static void main(String[] args) {
           FileSystemXmlApplicationContext context = new FileSystemXmlApplicationContext("/path/to/applicationContext.xml");
           MyBean bean = context.getBean(MyBean.class);
           bean.doSomething();
           context.close();
       }
   }
   ```

4. **WebApplicationContext**:
   This application context is used in web applications and is typically loaded by a `ContextLoaderListener` or `DispatcherServlet`.

   ```xml
   <!-- web.xml -->
   <context-param>
       <param-name>contextConfigLocation</param-name>
       <param-value>/WEB-INF/applicationContext.xml</param-value>
   </context-param>
   <listener>
       <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
   </listener>
   ```

   ```xml
   <!-- applicationContext.xml -->
   <beans>
       <bean id="myBean" class="com.example.MyBean"/>
   </beans>
   ```

5. **GenericWebApplicationContext**:
   This is an extension of `WebApplicationContext` that allows for creating and managing multiple root application contexts within a single web application. An example usage would be similar to `WebApplicationContext` with multiple XML configuration files.

These examples cover various ways to configure and use different types of application contexts in Spring, catering to different needs and configurations of Spring-based applications.