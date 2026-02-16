# Artifact Repository Manager with Nexus - Solutions Guide

This guide provides detailed step-by-step solutions for the Nexus exercises. Each solution includes configuration steps, commands, and explanations to help you successfully complete the exercises.

---

<details>
<summary>Exercise 1: Install Nexus on a Server</summary>
<br />

**Solution:**

If you need to install Nexus on a server, you can use the following guides for reference:

**Manual installation:** Follow the steps in [Module 6 - Artifact Repository Manager with Nexus](https://github.com/ana-os-mo/nexus-repository-manager).
**Docker-based installation:** Follow the guide in [Deploy Nexus as a Docker Container](https://github.com/ana-os-mo/containers-with-docker?tab=readme-ov-file#deploy-nexus-as-a-docker-container) to run Nexus using the official Docker image.

**What you'll accomplish:**

- Set up Nexus Repository Manager on a cloud server
- Configure basic settings and access
- Verify the installation is working correctly

</details>

---

<details>
<summary>Exercise 2: Create an NPM Hosted Repository</summary>
<br />

**Solution:**

**Step 1: Create a new Blob store**

Navigate to the Blob Stores section in Nexus and create a new blob store specifically for your npm repository.

![blob_store](solution_assets/Exercise2_1.png)

**Step 2: Create the npm hosted repository**

Create a new **npm (hosted)** repository that uses the blob store you just created.

![npm_hosted](solution_assets/Exercise2_2.png)

**Key points:**

- Blob stores provide the underlying storage for repositories
- Using separate blob stores for different repositories helps with organization and management
- Hosted repositories store artifacts that you publish, as opposed to proxy repositories that cache remote artifacts

</details>

---

<details>
<summary>Exercise 3: Create User for Project Team 1</summary>
<br />

**Solution:**

**Step 1: Create a role with appropriate privileges**

Create a new role with the following applied privileges:
- `nx-repository-admin-npm-repo1-*` - Allows administration of the npm repository
- `nx-repository-view-npm-*-*` - Allows viewing npm repositories

![role_1_creation](solution_assets/Exercise3_1.png)

**Step 2: Create a user and assign the role**

Create a new user account and grant the role you just created to this user.

![user_1_creation](solution_assets/Exercise3_2.png)

**Why this matters:**
- Proper access control ensures teams can only access their designated repositories
- Following the principle of least privilege improves security
- Role-based access control makes user management easier as your team grows

</details>

---

<details>
<summary>Exercise 4: Build and Publish an NPM Package</summary>
<br />

**Solution:**

**Step 1: Get the Node.js application**

Clone the repository: [Node.js Application Repository](https://gitlab.com/twn-devops-bootcamp/latest/04-build-tools/node-app)

```bash
git clone https://gitlab.com/twn-devops-bootcamp/latest/04-build-tools/node-app
cd node-app
```

**Step 2: Build the package**

Run the npm pack command to create a tarball:

```bash
npm pack
```

**Step 3: Authenticate with your Nexus repository**

```bash
npm login --registry=http://{nexus-ip}:8081/repository/{repo-name}/
```

Replace:

- `{nexus-ip}` with your Nexus server IP address
- `{repo-name}` with your npm repository name

**Step 4: Publish the package**

```bash
npm publish --registry=http://{nexus-ip}:8081/repository/{repo-name}/ {package-name}.tgz
```

Replace `{package-name}` with the name of your package tarball.

**Verification:**

- Check the Nexus UI to confirm your package appears in the repository
- Note the version number for future reference

</details>

---

<details>
<summary>Exercise 5: Create a Maven Hosted Repository</summary>
<br />

**Solution:**

Create a new **maven2 (hosted)** repository that uses the blob store created in Exercise 2.

![maven_2_repo](solution_assets/Exercise5_1.png)

</details>

---

<details>
<summary>Exercise 6: Create User for Project Team 2</summary>
<br />

**Solution:**

**Step 1: Create a role with Maven privileges**

Create a new role with the following applied privileges:

- `nx-repository-admin-maven2-maven-central-*` - Administration access to Maven repositories
- `nx-repository-view-maven2-*-*` - View access to Maven repositories

**Step 2: Create a user and assign the role**

Create a new user account and grant the Maven role to this user.

![user_2_creation](solution_assets/Exercise6_1.png)

**Best practices:**

- Use descriptive usernames that identify the team (e.g., `team2-deployer`)
- Store credentials securely
- Document which users have access to which repositories

</details>

---

<details>
<summary>Exercise 7: Build and Publish a JAR File</summary>
<br />

**Solution:**

**Step 1: Get the Java application**

Clone the repository: [Java Application Repository](https://gitlab.com/twn-devops-bootcamp/latest/04-build-tools/java-app)

```bash
git clone https://gitlab.com/twn-devops-bootcamp/latest/04-build-tools/java-app
cd java-app
```

**Step 2: Configure your build.gradle file**

Update your **build.gradle** file with the following configuration. Make sure to set the version to a non-SNAPSHOT release (e.g., `1.0.0`)

```gradle
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.5.5'
    id 'io.spring.dependency-management' version '1.1.0'
}

group 'com.example'
version '1.0.0'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

apply plugin: 'maven-publish'

publishing {
    publications {
        mavenJava(MavenPublication) {
            artifact("build/libs/java-app-$version" + ".jar") {
                extension 'jar'
            }
        }
    }
    repositories {
        maven {
            name = "nexus"
            url = "http://{nexus-ip}:8081/repository/{repo-name}/"
            allowInsecureProtocol = true
            credentials {
                username project.repoUser
                password project.repoPassword
            }
        }
    }
}

repositories {
    mavenCentral()
    maven { url 'https://repo.spring.io/milestone' }
    maven { url 'https://repo.spring.io/snapshot' }
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation group: 'net.logstash.logback', name: 'logstash-logback-encoder', version: '9.0'
    testImplementation group: 'junit', name: 'junit', version: '4.13.2'
    implementation "javax.annotation:javax.annotation-api:1.3.2"
}
```

**Step 3: Create a gradle.properties file**

In your project root, create a `gradle.properties` file with your Nexus credentials:

```properties
repoUser=your-nexus-username
repoPassword=your-nexus-password
```

⚠️ **Important:** Never commit this file to version control. Add it to your `.gitignore`.

**Step 4: Build and publish**

```bash
gradle build
gradle publish
```

**Verification:**

- Check the Nexus UI to see your JAR file in the Maven repository
- Verify the correct version was published

</details>

---

<details>
<summary>Exercise 8: Download from Nexus and Run the Application</summary>
<br />

**Solution:**

**Step 1: Create a deployment user**

In the Nexus UI, create a new user and grant **both** roles created in previous exercises (for npm and Maven repositories).

![user_3_creation](solution_assets/Exercise8_1.png)

This user will be used for automated deployments and needs access to both repositories.

**Step 2: Query the Nexus REST API**

On your DigitalOcean droplet, use the Nexus REST API to fetch artifact information:

```bash
curl -u {user}:{password} -X GET 'http://{nexus-ip}:8081/service/rest/v1/components?repository={repo-name}&sort=version'
```

Replace:

- `{user}` and `{password}` with your deployment user credentials
- `{nexus-ip}` with your Nexus server IP
- `{repo-name}` with your Maven repository name

This command returns JSON with artifact details including download URLs.

**Step 3: Download the artifact**

Use `wget` with the download URL from the previous command:

```bash
wget --http-user={user} --http-password={password} {download-url} -O java-app-1.0.jar
```

![wget_response](solution_assets/Exercise8_2.png)

**Step 4: Run the application**

```bash
java -jar java-app-1.0.jar
```

**What you've learned:**

- How to use the Nexus REST API to query artifacts
- How to authenticate and download artifacts programmatically
- How to deploy applications from Nexus to a server

</details>

---

<details>
<summary>Exercise 9: Automate the Deployment Process</summary>
<br />

**Solution:**

**Step 1: Create the deployment script**

On your DigitalOcean droplet, create a file named `deploy-app.sh`:

```bash
touch deploy-app.sh
chmod +x deploy-app.sh
```

**Step 2: Add the automation logic**

Edit the script and add the following content:

```bash
#!/bin/bash

# Script to automatically fetch and run the latest Java application from Nexus

# Configuration variables
NEXUS_USER="{user}"
NEXUS_PASSWORD="{password}"
NEXUS_IP="{nexus-ip}"
REPO_NAME="{repo-name}"

echo "Fetching artifact information from Nexus..."

# Save the artifact details in a JSON file
curl -u $NEXUS_USER:$NEXUS_PASSWORD \
  -X GET "http://$NEXUS_IP:8081/service/rest/v1/components?repository=$REPO_NAME&sort=version" \
  | jq "." > artifact.json

echo "Extracting download URL..."

# Grab the download URL from the saved artifact details using 'jq' json processor tool
artifactDownloadUrl=$(jq -r '.items[].assets[].downloadUrl | select(endswith(".jar"))' artifact.json)

if [ -z "$artifactDownloadUrl" ]; then
    echo "Error: Could not find JAR download URL"
    exit 1
fi

echo "Downloading artifact from: $artifactDownloadUrl"

# Fetch the artifact with the extracted download URL using 'wget' tool
wget --http-user=$NEXUS_USER --http-password=$NEXUS_PASSWORD "$artifactDownloadUrl" -O java-app.jar

echo "Starting the Java application..."

# Run the Java application
java -jar java-app.jar
```

**Step 3: Customize the configuration**

Replace the placeholder values:

- `{user}` - Your Nexus deployment user
- `{password}` - The user's password
- `{nexus-ip}` - Your Nexus server IP address
- `{repo-name}` - Your Maven repository name

**Step 4: Run the script**

```bash
./deploy-app.sh
```

![shell_script](solution_assets/Exercise9_1.png)

**Script breakdown:**

1. **Fetch artifact metadata** - Queries Nexus REST API for the latest version
2. **Extract download URL** - Uses `jq` to parse JSON and find the JAR download link
3. **Download artifact** - Uses `wget` with authentication to fetch the JAR file
4. **Run application** - Executes the downloaded JAR file

**Prerequisites:**

- `jq` must be installed on the server (`sudo apt install jq`)
- Java runtime must be installed
- Network access to Nexus server

</details>

---

## Summary

You've now successfully completed all exercises! You have:

✅ Installed and configured Nexus Repository Manager
✅ Created separate repositories for npm and Maven artifacts
✅ Set up role-based access control for different teams
✅ Published artifacts to Nexus from both Node.js and Java applications
✅ Downloaded and deployed artifacts from Nexus to a server
✅ Automated the deployment process with a shell script

These skills form the foundation of artifact management in modern DevOps workflows.
