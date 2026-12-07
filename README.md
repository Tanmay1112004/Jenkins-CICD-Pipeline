# Java Maven Hello World

A small Java 21 application that demonstrates a Maven build, unit and integration tests, and a Jenkins CI pipeline.

## Requirements

- JDK 21
- Apache Maven 3.6.0 or later
- Git

Check that Java and Maven are available:

```bash
java --version
mvn --version
```

## Get Started

Clone the repository and enter the project directory:

```bash
git clone https://github.com/Tanmay1112004/Jenkins-CICD-Pipeline.git
cd Jenkins-CICD-Pipeline
```

Compile the application and run both unit and integration tests:

```bash
mvn clean verify
```

Run the application with Maven:

```bash
mvn exec:java
```

Or package and run the executable JAR:

```bash
mvn package
java -jar target/hello-maven-1.0-SNAPSHOT.jar
```

The application prints:

```text
Hello World Maven Project!
```

## Maven Lifecycle

| Command | Purpose |
| --- | --- |
| `mvn validate` | Check Maven and Java versions and validate the project. |
| `mvn compile` | Compile the application. |
| `mvn test` | Run unit tests (`*Test.java`). |
| `mvn package` | Build the executable JAR. |
| `mvn verify` | Run the build and integration tests (`*IT.java`). |
| `mvn install` | Install the artifact in the local Maven repository. |
| `mvn deploy` | Run the full lifecycle and deploy to the file-based repository configured in `pom.xml`. |

In this project, `mvn deploy` does not publish to a remote Maven service. The POM configures file-based destinations under `target/releases` and `target/snapshots`.

For detailed lifecycle notes, see [MAVEN_LIFECYCLE.md](MAVEN_LIFECYCLE.md).

## Jenkins Pipeline

The root [Jenkinsfile](Jenkinsfile) runs Maven validation, compilation, tests, packaging, deployment, and application execution, then cleans the workspace.

Before running the pipeline, configure a Maven installation named `myMaven` in Jenkins' Global Tool Configuration. The pipeline uses the Jenkins `sh` step, so its agent must provide a Unix-compatible shell and JDK 21.

The pipeline's `Deploy` stage uses the same file-based Maven repository described above; it is not a deployment to a remote artifact service.

## Project Structure

```text
.
|-- Jenkinsfile
|-- pom.xml
|-- src
|   |-- main/java/com/example/App.java
|   `-- test/java/com/example
|       |-- AppTest.java
|       `-- AppIT.java
`-- MAVEN_LIFECYCLE.md
```

Maven writes compiled classes, test reports, and the packaged JAR to `target/`.
