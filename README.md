# Artifact Repository Manager with Nexus - Practice Exercises

## Scenario

Your company has multiple teams working on different projects, each with several small applications. This includes the Node.js application you built previously, a Java-Gradle helper application, and various other projects.

After discussions with other teams, you've identified a common need: a centralized location to store and manage application artifacts. This would allow each team to publish their build artifacts and access them when needed, streamlining the development and deployment process.

Your task is to set up Nexus as the company's artifact repository manager and create dedicated repositories for two different project teams.

## EXERCISE 1: Install Nexus on a Server

**Objective:** Set up a Nexus Repository Manager instance.

If you've already completed the Nexus installation demo from the module, you can use that existing instance. Otherwise, follow the installation instructions from the module demo video to get Nexus up and running.

## EXERCISE 2: Create an NPM Hosted Repository

**Objective:** Set up a repository for Node.js artifacts for Project Team 1.

Create a new npm hosted repository in Nexus with its own dedicated blob store. This repository will be used to store Node.js application packages.

## EXERCISE 3: Create User for Project Team 1

**Objective:** Configure access control for the npm repository.

Create a Nexus user account specifically for Project Team 1 with appropriate permissions to access and publish to the npm repository you created in Exercise 2.

## EXERCISE 4: Build and Publish an NPM Package

**Objective:** Test the npm repository configuration by publishing a package.

Verify that the Project Team 1 user has the correct permissions by building and publishing a Node.js tar package to the npm repository.

**Application to use:** The Node.js application from the Cloud & IaaS Basics exercises.

**Commands for publishing:**

```bash
# Authenticate with your npm repository
npm login --registry={npm-repo-url-in-nexus}

# Publish your package
npm publish --registry={npm-repo-url-in-nexus}
```

## EXERCISE 5: Create a Maven Hosted Repository

**Objective:** Set up a repository for Java artifacts for Project Team 2.

Create a new Maven hosted repository in Nexus. This repository will be used to store Java application artifacts (JAR files).

## EXERCISE 6: Create User for Project Team 2

**Objective:** Configure access control for the Maven repository.

Create a Nexus user account specifically for Project Team 2 with appropriate permissions to access and publish to the Maven repository you created in Exercise 5.

## EXERCISE 7: Build and Publish a JAR File

**Objective:** Test the Maven repository configuration and upload the first artifact.

Verify that the Project Team 2 user has the correct permissions configured by building and publishing a JAR file to the Maven repository.

**Application to use:** The java-app application from the Build Tools module.

## EXERCISE 8: Download from Nexus and Run the Application

**Objective:** Deploy an application from Nexus to a server.

**Steps:**

1. Create a new Nexus user that has read access to both the npm and Maven repositories
2. On a DigitalOcean droplet, use the Nexus REST API to fetch the download URL for the latest Node.js application artifact
3. Download the artifact using the URL you obtained
4. Run the application on the server

This exercise simulates a real-world deployment scenario where applications are pulled from the artifact repository and deployed to production servers.

## EXERCISE 9: Automate the Deployment Process

**Objective:** Create a deployment automation script.

**Steps:**

1. Write a bash script that automatically:
   - Fetches the latest version of your application from the npm repository
   - Extracts the tar package
   - Runs the application on the server

2. Execute the script on your DigitalOcean droplet to test the automation

This automation script will save time in future deployments and ensure consistency in the deployment process.
