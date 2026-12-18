<img src="https://github.com/bhuvan-raj/Jenkins-Zero-to-Hero/blob/main/assets/maven.jpg" alt="Banner" />

<div align="center">

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Maven](https://img.shields.io/badge/Apache%20Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

# Building with Maven in Jenkins

> **Pull from GitHub. Compile. Test. Package. Archive. All automated.**

</div>

---

## 📋 Table of Contents

- [Lab Objective](#-lab-objective)
- [Prerequisites](#-prerequisites)
- [Step 1 — Configure Maven in Jenkins](#step-1--configure-maven-in-jenkins)
- [Step 2 — Create a Freestyle Project](#step-2--create-a-freestyle-project)
- [Step 3 — Configure Source Code Management](#step-3--configure-source-code-management-scm)
- [Step 4 — Add the Maven Build Step](#step-4--add-the-maven-build-step)
- [Step 5 — Archive Build Artifacts](#step-5--archive-build-artifacts)
- [Step 6 — Build and Validate](#step-6--build-and-validate)
- [Troubleshooting](#-troubleshooting)
- [Lab Summary](#-lab-summary)

---

## 🎯 Lab Objective

In this lab, you will configure a **Jenkins Freestyle project** that:

- Pulls a Maven project from a GitHub repository
- Executes a Maven build using the `clean package` goal
- Archives the generated JAR/WAR artifact
- Displays full build output through the Jenkins console

By the end, you will have a fully working automated Java build pipeline in Jenkins.

---

## ✅ Prerequisites

Before starting, ensure the following are in place on your Jenkins machine:

| Requirement | Details |
|-------------|---------|
| Jenkins | Running and accessible via browser |
| Java | Installed on the Jenkins server (`java -version`) |
| Git | Installed on the Jenkins server (`git --version`) |
| Maven | Installed locally **or** configured via Jenkins Global Tool Configuration |
| GitHub Repository | A valid Maven project with a `pom.xml` at the root |

---

## Step 1 — Configure Maven in Jenkins

Before Jenkins can run Maven builds, it needs to know where Maven is. You can have Jenkins install it automatically.

1. From the Jenkins Dashboard, go to **Manage Jenkins → Global Tool Configuration**
2. Scroll down to the **Maven** section
3. Click **Add Maven** and fill in:

| Field | Value |
|-------|-------|
| Name | `Maven-3.9` |
| Install automatically | ✅ Checked |

4. Click **Save**

Maven is now available as a build tool for all jobs on this Jenkins instance.

---

## Step 2 — Create a Freestyle Project

1. From the Jenkins Dashboard, click **New Item**
2. Enter a job name — e.g., `maven-build-job`
3. Select **Freestyle project**
4. Click **OK**

---

## Step 3 — Configure Source Code Management (SCM)

Inside the project configuration page, connect Jenkins to your GitHub repository:

1. Scroll to the **Source Code Management** section
2. Select **Git**
3. Enter your repository URL:

```
https://github.com/<your-username>/<your-repository>.git
```

4. For **private repositories**, click **Add Credentials** and provide your GitHub username and personal access token
5. Under **Branches to build**, set the branch:

```
*/main
```

> 💡 Change `main` to `master` or your feature branch name if needed.

Jenkins will now clone this repository every time the job runs.

---

## Step 4 — Add the Maven Build Step

Now tell Jenkins what to do with the code once it's pulled:

1. Scroll to the **Build** section
2. Click **Add build step → Invoke top-level Maven targets**
3. Configure:

| Field | Value |
|-------|-------|
| Maven Version | `Maven-3.9` (the one configured in Step 1) |
| Goals | `clean package` |

**What these Maven goals do:**

- `clean` — removes any previously generated build files from the `target/` directory
- `package` — compiles the source code, runs tests, and packages the output into a JAR or WAR file

---

## Step 5 — Archive Build Artifacts

After a successful build, archive the output so it's accessible directly from the Jenkins job page:

1. Scroll to **Post-build Actions**
2. Click **Add post-build action → Archive the artifacts**
3. In the **Files to archive** field, enter:

```
target/*.jar
```

For WAR-based projects (e.g., Spring MVC web apps):

```
target/*.war
```

Jenkins will now store and display the artifact after every successful build, making it available for download.

---

## Step 6 — Build and Validate

### Trigger the Build

1. Click **Save**
2. Click **Build Now**

Jenkins will queue the job and begin execution immediately.

---

### Check the Console Output

1. Click on the build number (e.g., **#1**) in the **Build History** panel
2. Click **Console Output**

A successful build will show Maven downloading dependencies, compiling, testing, and packaging the app. The output should end with:

```
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  12.345 s
[INFO] Finished at: 2026-03-01T10:00:00Z
```

---

### Verify the Archived Artifact

1. Navigate back to the build page (e.g., **Build #1**)
2. Scroll to the **Artifacts** section
3. You should see something like:

```
your-app-1.0.0.jar
```

Click the file to download and verify it locally if needed.

---

## 🛠️ Troubleshooting

### Git not found on the agent

**Error:**
```
git: command not found
```

**Fix — Install Git on the Jenkins server:**
```bash
# Amazon Linux / RHEL / CentOS
sudo dnf install git -y

# Ubuntu / Debian
sudo apt install git -y
```

---

### Maven installation not found

**Error:**
```
No such Maven installation found: Maven-3.9
```

**Fix:** Go back to **Manage Jenkins → Global Tool Configuration** and verify the Maven installation name matches exactly what is set in the job (`Maven-3.9`). Re-save both.

---

### Build fails — pom.xml not found

**Error:**
```
[ERROR] The goal you specified requires a project to execute but there is no POM in this directory.
```

**Fix:** Ensure the GitHub repository contains a valid Maven project structure with `pom.xml` at the root:

```
your-repo/
├── src/
│   ├── main/java/
│   └── test/java/
└── pom.xml        ← Must be here
```

---

### Build fails — compilation errors

**Fix:** Check the **Console Output** for the specific Java compile error. Fix the source code in your repository and re-trigger the build. Jenkins will pull the latest code and retry.

---

## 📌 Lab Summary

| Step | What Was Done |
|------|---------------|
| ⚙️ Configure Maven | Added Maven 3.9 via Global Tool Configuration |
| 📁 Create Job | Created a Freestyle project called `maven-build-job` |
| 🔗 Connect GitHub | Configured Git SCM with repo URL and branch |
| 🏗️ Add Build Step | Added `clean package` Maven goal |
| 📦 Archive Artifacts | Set `target/*.jar` as the archived artifact |
| ▶️ Run & Verify | Triggered build, verified `BUILD SUCCESS` and artifact download |

---

<div align="center">

*Part of the [Jenkins Zero to Hero](../README.md) course*

</div>

# Jenkins Freestyle Project – Build, Test and Deploy Maven Artifact to GitHub Packages

## 1. Lab Objective

Implement an automated CI/CD workflow using Jenkins Freestyle Project and Apache Maven to build, test, package, and publish a Java application to GitHub Packages.

In this lab, we will:

- Clone the Java application from GitHub.
- Compile the application using Maven.
- Execute unit tests using JUnit.
- Generate a JAR artifact.
- Publish the artifact to GitHub Packages.
- Configure secure authentication using Jenkins Credentials.
- Publish test reports in Jenkins.
- Archive build artifacts in Jenkins.

---

## 2. Architecture

```mermaid
flowchart TD
    A[GitHub Source Code Repository] --> B[Jenkins Freestyle Project]
    B --> C[Maven Compile]
    C --> D[JUnit Testing]
    D --> E{Tests Passed?}
    E -->|Yes| F[Package JAR Artifact]
    E -->|No| G[Build Failed]
    F --> H[Maven Deploy]
    H --> I[GitHub Packages]
    F --> J[Jenkins Artifact Archive]
    D --> K[Jenkins Test Reports]
```

---

## 3. Prerequisites

- Jenkins installed and running
- Java JDK 17
- Apache Maven 3.x
- Git installed
- GitHub account
- GitHub repository
- GitHub Personal Access Token

Verify the installations:

```bash
java -version
mvn -version
git --version
```

---

## 4. Create a GitHub Repository

Login to GitHub and create a new repository.

Repository configuration:

| Parameter | Value |
|---|---|
| Repository Name | maven-package-project |
| Visibility | Public |
| Default Branch | main |

Repository URL:

```text
https://github.com/Irfaanpk/maven-package-project.git
```

> Replace the GitHub username and repository name with your own values wherever required.

---

## 5. Create the Maven Application

### 5.1 Project Structure

```text
maven-package-project/
├── pom.xml
└── src/
    ├── main/
    │   └── java/
    │       └── com/
    │           └── example/
    │               └── App.java
    └── test/
        └── java/
            └── com/
                └── example/
                    └── AppTest.java
```

### 5.2 Create App.java

File:

```text
src/main/java/com/example/App.java
```

```java
package com.example;

public class App {

    public static int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        System.out.println("Hello from Jenkins Maven!");
        System.out.println(add(10, 20));
    }
}
```

This Java application contains a simple addition method that will be tested using JUnit.

### 5.3 Create AppTest.java

File:

```text
src/test/java/com/example/AppTest.java
```

```java
package com.example;

import org.junit.Test;
import static org.junit.Assert.assertEquals;

public class AppTest {

    @Test
    public void testAddition() {
        assertEquals(30, App.add(10, 20));
    }
}
```

The test verifies whether the addition method returns the expected result.

If the expected result does not match the actual result, Maven will fail the build.

### 5.4 Create pom.xml

File:

```text
pom.xml
```

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>maven-package-project</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>

        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.13.2</version>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <build>
        <plugins>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.13.0</version>
            </plugin>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.2</version>
            </plugin>

        </plugins>
    </build>

    <distributionManagement>

        <repository>
            <id>github</id>
            <name>GitHub Packages</name>
            <url>https://maven.pkg.github.com/irfaanpk/maven-package-project</url>
        </repository>

    </distributionManagement>

</project>
```

### 5.5 Understanding pom.xml

| Configuration | Purpose |
|---|---|
| groupId | Identifies the organization or project group |
| artifactId | Defines the artifact name |
| version | Defines the artifact version |
| packaging | Specifies the artifact type |
| properties | Defines reusable Maven properties |
| dependencies | Defines required application libraries |
| build | Configures Maven build plugins |
| distributionManagement | Defines the remote artifact repository |
| repository ID | Maps the repository to authentication credentials |

The `distributionManagement` section tells Maven where to publish the generated artifact.

---

## 6. Push the Application to GitHub

Execute the following commands from the project directory:

```bash
git init

git add .

git commit -m "Initial Maven application"

git branch -M main

git remote add origin https://github.com/Irfaanpk/maven-package-project.git

git push -u origin main
```

Verify that all project files are available in the GitHub repository.

---

## 7. Create GitHub Personal Access Token

GitHub Packages requires authentication to publish Maven artifacts.

Navigate to:

```text
GitHub → Settings → Developer settings
→ Personal access tokens → Tokens (classic)
```

Direct URL:

https://github.com/settings/tokens

Click:

```text
Generate new token (classic)
```

Configure the following:

| Parameter | Value |
|---|---|
| Note | Jenkins-Maven-Deploy |
| Expiration | 30 days |
| write:packages | Enabled |
| read:packages | Enabled |
| repo | Enable if required for private repository access |

Click **Generate token**.

Copy the generated token and store it securely.

> Never commit the Personal Access Token to GitHub or hardcode it inside pom.xml.

---

## 8. Configure Jenkins

### 8.1 Install Required Plugins

Navigate to:

```text
Manage Jenkins → Plugins → Available plugins
```

Install the following plugins if they are not already installed:

- Git Plugin
- Maven Integration Plugin
- Config File Provider Plugin
- Credentials Binding Plugin
- JUnit Plugin

Restart Jenkins if required.

### 8.2 Configure Maven

Navigate to:

```text
Manage Jenkins → Tools → Maven installations
```

Click **Add Maven**.

Configure:

| Parameter | Value |
|---|---|
| Name | Maven3 |
| Install automatically | Enabled |
| Version | Available Maven 3.x version |

Click **Save**.

### 8.3 Configure GitHub Credentials

Navigate to:

```text
Manage Jenkins → Credentials → System
→ Global credentials → Add Credentials
```

Configure:

| Parameter | Value |
|---|---|
| Kind | Username with password |
| Scope | Global |
| Username | Your GitHub username |
| Password | GitHub Personal Access Token |
| ID | github-packages |
| Description | GitHub Packages Authentication |

Click **Create**.

Jenkins will securely store the GitHub authentication credentials.

---

## 9. Configure Maven settings.xml

The Maven `settings.xml` file is used to configure authentication, proxies, mirrors, and other Maven-specific settings.

Navigate to:

```text
Manage Jenkins → Managed files → Add a new Config
```

Select:

```text
Maven settings.xml
```

Configure:

| Parameter | Value |
|---|---|
| ID | github-maven-settings |
| Name | GitHub Maven Settings |
| Comment | Authentication for GitHub Packages |

Add the following configuration:

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0">

    <servers>

        <server>
            <id>github</id>
            <username>${env.GITHUB_USERNAME}</username>
            <password>${env.GITHUB_TOKEN}</password>
        </server>

    </servers>

</settings>
```

Click **Submit**.

### Important

The server ID inside `settings.xml`:

```xml
<id>github</id>
```

Must match the repository ID inside `pom.xml`:

```xml
<id>github</id>
```

Maven uses this ID to identify which credentials should be used when publishing the artifact.

### Difference Between pom.xml and settings.xml

| pom.xml | settings.xml |
|---|---|
| Project-level configuration | Maven environment configuration |
| Defines dependencies | Defines authentication |
| Defines artifact version | Defines server credentials |
| Defines build plugins | Defines proxies and mirrors |
| Defines deployment destination | Provides deployment authentication |
| Stored in GitHub repository | Managed securely through Jenkins |

---

## 10. Create Jenkins Freestyle Project

Navigate to:

```text
Jenkins Dashboard → New Item
```

Enter the project name:

```text
maven-package-deployment
```

Select:

```text
Freestyle project
```

Click **OK**.

### 10.1 General Configuration

Enter the description:

```text
Build, test, package and publish a Java Maven application
to GitHub Packages using Jenkins Freestyle Project.
```

### 10.2 Configure Source Code Management

Under **Source Code Management**, select:

```text
Git
```

Configure:

| Parameter | Value |
|---|---|
| Repository URL | https://github.com/Irfaanpk/maven-package-project.git |
| Credentials | None for public repository |
| Branch Specifier | */main |

For a private repository, select credentials that have permission to clone the repository.

### 10.3 Configure Build Triggers (Optional)

For this lab, we will trigger the build manually.

For automated builds, you can configure:

```text
GitHub hook trigger for GITScm polling
```

This requires the GitHub integration plugin and a GitHub webhook that can reach the Jenkins server.

### 10.4 Configure Build Environment

Under **Build Environment**, enable:

```text
Use secret text(s) or file(s)
```

Click **Add** and select:

```text
Username and password (separated)
```

Configure:

| Parameter | Value |
|---|---|
| Username Variable | GITHUB_USERNAME |
| Password Variable | GITHUB_TOKEN |
| Credentials | github-packages |

Jenkins will inject the credentials as environment variables during the build.

These variables are referenced by the Maven settings.xml file.

### 10.5 Configure Maven Build Step

Navigate to:

```text
Build Steps → Add build step
→ Invoke top-level Maven targets
```

Configure:

| Parameter | Value |
|---|---|
| Maven Version | Maven3 |
| Goals | clean deploy |

Maven Goals:

```bash
clean deploy
```

Click **Advanced**.

Under **Settings file**, select the provided or managed settings.xml option.

Select:

```text
GitHub Maven Settings
```

Keep the remaining configurations as default.

---

## 11. Understanding Maven Build Lifecycle

The following command performs the complete build, test, package, and artifact publishing process:

```bash
mvn clean deploy
```

Maven automatically executes all preceding phases of the default lifecycle before executing the deploy phase.

```mermaid
flowchart TD
    A[Clean] --> B[Validate]
    B --> C[Compile]
    C --> D[Test]
    D --> E[Package]
    E --> F[Verify]
    F --> G[Install]
    G --> H[Deploy]
```

| Phase | Purpose |
|---|---|
| clean | Removes previous build files |
| validate | Validates project configuration |
| compile | Compiles application source code |
| test | Executes unit tests |
| package | Generates JAR or WAR artifact |
| verify | Executes configured verification checks |
| install | Stores artifact in local Maven repository |
| deploy | Publishes artifact to remote repository |

> The clean phase belongs to a separate Maven lifecycle. The remaining phases belong to the default Maven lifecycle.

There is no need to configure separate Maven build steps for compilation, testing, packaging, and deployment.

If a unit test fails, Maven stops the build and does not publish the artifact.

---

## 12. Configure Post-Build Actions

### 12.1 Publish JUnit Test Results

Navigate to:

```text
Post-build Actions → Add post-build action
→ Publish JUnit test result report
```

Under **Test report XMLs**, enter:

```text
target/surefire-reports/*.xml
```

This configuration allows Jenkins to display:

- Total number of tests
- Passed test cases
- Failed test cases
- Skipped test cases
- Test execution duration
- Historical test results

### 12.2 Archive Build Artifacts

Navigate to:

```text
Post-build Actions → Add post-build action
→ Archive the artifacts
```

Under **Files to archive**, enter:

```text
target/*.jar
```

Optionally enable:

```text
Fingerprint all archived artifacts
```

Artifact fingerprinting helps track the usage of artifacts across Jenkins builds and jobs.

Click **Save**.

---

## 13. Execute the Jenkins Build

Navigate to the Jenkins project dashboard.

Click:

```text
Build Now
```

Open the build number and select:

```text
Console Output
```

Expected output:

```text
[INFO] Scanning for projects...

[INFO] Building maven-package-project 1.0.0

[INFO] Compiling source files

[INFO] Running com.example.AppTest

Tests run: 1, Failures: 0, Errors: 0, Skipped: 0

[INFO] Building jar:
target/maven-package-project-1.0.0.jar

[INFO] Installing artifact to local Maven repository

[INFO] Uploading to github:
https://maven.pkg.github.com/irfaanpk/maven-package-project/

[INFO] BUILD SUCCESS

Finished: SUCCESS
```

The exact console output may vary depending on the Maven and plugin versions.

---

## 14. Verify the Build Artifacts

Navigate to:

```text
Jenkins Dashboard → maven-package-deployment
→ Successful Build → Build Artifacts
```

Expected artifact:

```text
maven-package-project-1.0.0.jar
```

The artifact can be downloaded directly from Jenkins.

### Verify Test Results

Navigate to:

```text
Successful Build → Test Result
```

Expected results:

| Parameter | Result |
|---|---|
| Total Tests | 1 |
| Passed | 1 |
| Failed | 0 |
| Skipped | 0 |

---

## 15. Verify GitHub Packages

Navigate to the GitHub repository:

https://github.com/Irfaanpk/maven-package-project

Open the **Packages** section.

Verify the published package.

| Parameter | Expected Value |
|---|---|
| Package Type | Apache Maven |
| Group ID | com.example |
| Artifact ID | maven-package-project |
| Version | 1.0.0 |
| Artifact | maven-package-project-1.0.0.jar |

The generated JAR artifact and Maven POM should be available in GitHub Packages after successful deployment.

---

## 16. Test Build Failure

To verify that Jenkins prevents artifact publishing when a test fails, modify the AppTest.java file.

```java
package com.example;

import org.junit.Test;
import static org.junit.Assert.assertEquals;

public class AppTest {

    @Test
    public void testAddition() {
        assertEquals(50, App.add(10, 20));
    }
}
```

Commit and push the changes:

```bash
git add .

git commit -m "Test Jenkins build failure"

git push origin main
```

Trigger the Jenkins build again.

Expected output:

```text
Tests run: 1, Failures: 1, Errors: 0, Skipped: 0

java.lang.AssertionError:
expected:<50> but was:<30>

[INFO] BUILD FAILURE

Finished: FAILURE
```

### Expected Behavior

- Application compilation succeeds.
- Unit testing fails.
- Maven stops the build.
- A new JAR artifact is not packaged or published.
- Jenkins displays the failed test report.
- The previously published GitHub package remains unchanged.

This demonstrates how automated testing prevents faulty application code from being published.

Restore the expected value to `30` after completing this test.

---

## 17. Publish a New Artifact Version

GitHub Packages may reject publishing an already existing release version.

To publish a new version, modify the version inside pom.xml.

Existing version:

```xml
<version>1.0.0</version>
```

New version:

```xml
<version>1.0.1</version>
```

Commit and push the changes:

```bash
git add .

git commit -m "Release version 1.0.1"

git push origin main
```

Trigger the Jenkins build.

Expected GitHub Packages versions:

```text
1.0.0
1.0.1
```

### Release Version vs Snapshot Version

| Release Version | Snapshot Version |
|---|---|
| 1.0.0 | 1.0.1-SNAPSHOT |
| Stable release | Development version |
| Normally immutable | Can be published repeatedly |
| Used for production releases | Used for development and testing |

Example snapshot configuration:

```xml
<version>1.0.1-SNAPSHOT</version>
```

---

## 18. Maven Important Commands

| Command | Purpose |
|---|---|
| mvn clean | Removes previous build files |
| mvn validate | Validates project configuration |
| mvn compile | Compiles source code |
| mvn test | Executes unit tests |
| mvn package | Generates JAR or WAR artifact |
| mvn verify | Executes verification checks |
| mvn install | Installs artifact into local Maven repository |
| mvn deploy | Publishes artifact to remote repository |
| mvn clean package | Cleans, compiles, tests, and packages |
| mvn clean deploy | Performs complete build and publishing workflow |
| mvn dependency:tree | Displays project dependency tree |
| mvn clean package -DskipTests | Packages application without executing tests |

> Avoid skipping tests in production CI/CD workflows unless there is a specific requirement.

---

## 19. Common Errors and Troubleshooting

| Error | Possible Reason | Solution |
|---|---|---|
| 401 Unauthorized | Invalid authentication credentials | Verify PAT and settings.xml |
| 403 Forbidden | Insufficient permissions | Verify token scopes and repository access |
| 409 Conflict | Artifact version already exists | Increment artifact version |
| Maven not found | Maven is not configured | Configure Maven in Jenkins Tools |
| Compilation failure | Java version or source code issue | Verify JDK and application code |
| Test failure | Unit test assertion failed | Fix application code or test |
| No test reports found | Incorrect report path | Verify target/surefire-reports |
| Repository not found | Incorrect GitHub repository URL | Verify repository name and owner |
| Invalid target release | Incorrect JDK version | Configure Java 17 |
| Authentication failure | Repository and server IDs do not match | Verify IDs in pom.xml and settings.xml |

---

## 20. Security Best Practices

- Store GitHub tokens in Jenkins Credentials.
- Never hardcode credentials in source code.
- Use minimum required token permissions.
- Configure token expiration.
- Rotate credentials periodically.
- Avoid publishing artifacts when tests fail.
- Use unique release versions.
- Restrict package publishing permissions.
- Use HTTPS for communication.
- Enable artifact fingerprinting when traceability is required.

---

## 21. Final Workflow

```mermaid
flowchart LR
    A[Developer] --> B[GitHub Repository]
    B --> C[Jenkins Freestyle Project]
    C --> D[Maven Build]
    D --> E[JUnit Test]
    E --> F[JAR Artifact]
    F --> G[GitHub Packages]
    F --> H[Jenkins Archive]
    E --> I[Test Reports]
```

---

## 22. Lab Outcome

After completing this lab, you will understand how to:

- Configure Jenkins Freestyle Projects.
- Integrate Jenkins with GitHub.
- Configure Maven in Jenkins.
- Build Java applications using Maven.
- Execute automated unit tests.
- Generate and archive JAR artifacts.
- Configure Maven settings.xml.
- Manage credentials securely in Jenkins.
- Publish Maven artifacts to GitHub Packages.
- Manage artifact versions.
- Prevent artifact publishing when tests fail.

> Maven deploy refers to publishing an artifact to a remote artifact repository. It does not mean deploying and running the application on a server such as EC2, Tomcat, or Kubernetes.

---

## 23. References

- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [Apache Maven Documentation](https://maven.apache.org/guides/)
- [Maven Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
- [GitHub Packages Documentation](https://docs.github.com/en/packages)
- [Working with the Apache Maven Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry)
- [Jenkins Credentials Binding Plugin](https://plugins.jenkins.io/credentials-binding/)
- [Jenkins Config File Provider Plugin](https://plugins.jenkins.io/config-file-provider/)
