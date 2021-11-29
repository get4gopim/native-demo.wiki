# Native Image

Native Image is a technology to ahead-of-time compile Java code to a standalone executable, called a native image. This executable includes the application classes, classes from its dependencies, runtime library classes, and statically linked native code from JDK. 

It does not run on the Java VM, but includes necessary components like memory management, thread scheduling, and so on from a different runtime system, called “Substrate VM”. 

Substrate VM is the name for the runtime components (like the deoptimizer, garbage collector, thread scheduling etc.). The resulting program has faster startup time and lower runtime memory overhead compared to a JVM.

***

The Native Image builder or native-image is a utility that processes all classes of an application and their dependencies, including those from the JDK. It statically analyzes these data to determine which classes and methods are reachable during the application execution. 

Then it ahead-of-time compiles that reachable code and data to a native executable for a specific operating system and architecture. 

This entire process is called building an image (or the image build time) to clearly distinguish it from the compilation of Java source code to bytecode.

## Install Native Image 

Native Image can be added to GraalVM with the GraalVM Updater tool.

Run this command to install Native Image:

gu install native-image



# AOT

Ahead-of-time compilation (AOT compilation) is the act of compiling an (often) higher-level programming language into an (often) lower-level language before execution of a program, usually at build-time, to reduce the amount of work needed to be performed at run time.

GraalVM is available as:
* GraalVM Enterprise
* GraalVM Community editions

# Garbage Collection

The Serial GC is the default GC in both GraalVM Community and Enterprise Edition. It is optimized for low memory footprint and small Java heap 
sizes.

The G1 GC (only available with GraalVM Enterprise Edition) is a multi-threaded GC that is optimized to reduce stop-the-world pauses and therefore improve latency, while achieving high throughput. To enable G1, specify the option --gc=G1

# Heap Dump

GraalVM Enterprise only.

Native Image does not implement JVMTI agent and it is not possible to trigger heap dump creation using tools like VisualVM or jmap. You can build a native image for your application in a way so that it can handle certain signals and then get a heap dump when the application receives the USR1 signal (other supported signals are QUIT/BREAK for stackdumps and USR2 to dump runtime compilation info). You only need to build your image with GraalVM Enterprise Native Image and use the -H:+AllowVMInspection option.

SIGUSR1 signal 


# spring-boot-maven-plugin

Open Container Initiative (OCI)

The plugin can create an OCI image from a jar or war file using Cloud Native Buildpacks (CNB). Images can be built using the build-image goal.

The easiest way to get started is to invoke mvn spring-boot:build-image on a project. It is possible to automate the creation of an image whenever the package phase is invoked, as shown in the following example:

The build-image goal requires access to a Docker daemon. By default, it will communicate with a Docker daemon over a local connection. This works with Docker Engine on all supported platforms without configuration.

### The native application can be built as follows:

mvn spring-boot:build-image
mvn clean package

To run the application, you can use docker the usual way :

docker run --rm -p 8080:8080 app-name

# spring-aot-maven-plugin

The Spring AOT plugin performs ahead-of-time transformations required to improve native image compatibility and footprint.
The plugin provides a number of options to customize the transformations, see Spring AOT source generation for more details.

# Spring Native dependency
org.springframework.experimental:spring-native provides native configuration APIs like @NativeHint as well as other mandatory classes required to run a Spring application as a native image.

### Native Hint

* For example, an application using WebClient to deserialize a Data class with a SuperHero nested class should be configured as below (see the Javadoc for more details):
* serializables which lists any serialization needs via a list of @SerializationHint annotations.
* resources which lists patterns that match resources (including .class files) that should be included in the image.

# Spring Cloud Function

* Promote the implementation of business logic via functions.

* Decouple the development lifecycle of business logic from any specific runtime target so that the same code can run as a web endpoint, a stream processor, or a task.

* Support a uniform programming model across serverless providers, as well as the ability to run standalone (locally or in a PaaS).

* Enable Spring Boot features (auto-configuration, dependency injection, metrics) on serverless providers.

* It abstracts away all of the transport details and infrastructure, allowing the developer to keep all the familiar tools and processes, and focus firmly on business logic.

## Spring Cloud Function features:

* Choice of programming styles - reactive, imperative or hybrid.

* POJO functions (i.e., if something fits the @FunctionalInterface semantics we’ll treat it as function)

* Transparent type conversion of inputs and outputs.

* Function composition which includes composing imperative functions with reactive.

* REST support to expose functions as HTTP endpoints etc.

* Streaming data (via Apache Kafka, Solace, RabbitMQ and more) to/from functions via Spring Cloud Stream framework.

* Deploying functions packaged as JAR files with an isolated classloader, to support multi-version deployments in a single JVM.

* Packaging functions for deployments, specific to the target platform (e.g., Project Riff, AWS Lambda and more)

* Adapters for AWS Lambda, Microsoft Azure, Apache OpenWhisk and possibly other "serverless" service providers.

* Support for reactive function with multiple inputs and outputs allowing merging, joining and other complex streaming operation to be handled by functions.