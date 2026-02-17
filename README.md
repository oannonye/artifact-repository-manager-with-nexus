## Nexus Repository Manager Setup on Digital Ocean (Ubuntu)

This guide documents the complete process of provisioning a Digital Ocean Ubuntu server, installing Nexus Repository Manager, and uploading Java artifacts using both Gradle and Maven.

## Step 1 – Create Ubuntu Droplet

1. Log in to DigitalOcean.
2. Create a new Ubuntu Droplet.
   - Recommended: 4 vCPU / 8GB RAM
   - Check Nexus official infrastructure recommendations before provisioning.
3. Add your SSH key during setup (recommended).
4. Configure firewall to allow only SSH (Port 22).

## Step 2 – Connect to Server

```bash
ssh root@<Droplet-public-ip>
```
## Step 3 – Update Server and Install Java
```bash
apt update
apt install openjdk-17-jre-headless -y
java -version
```
## Step 4 – Install Nexus

> Do NOT install Nexus inside `/root` or any user home directory.  
> Best practice is to install inside `/opt`.
```bash
cd /opt
wget https://download.sonatype.com/nexus/3/nexus-3.89.1-02-linux-x86_64.tar.gz
tar -zxvf nexus-3.89.1-02-linux-x86_64.tar.gz
```

## Step 5 – Create Nexus Service User

```bash
adduser nexus
``` 

Follow the prompts to complete user creation.

----------

## Step 6 – Assign Directory Ownership 

```bash
chown -R nexus:nexus nexus-3.89.1-02 
chown -R nexus:nexus sonatype-work/ 
``` 

----------

## Step 7 – Configure Nexus to Run as Nexus User
Call up the nexus.rc file with the command below
```bash
vim nexus-3.89.1-02/bin/nexus.rc` 
```
Uncomment and configure as follows:

run_as_user="nexus"

----------

## Step 8 – Start Nexus

Switch to nexus user and then start the service with these commands:

```bash
su - nexus 
/opt/nexus-3.89.1-02/bin/nexus start
```

----------

## Step 9 – Verify Nexus is Running

```bash
ps aux | grep java
netstat -lnpt
```

----------

## Step 10 – Access Nexus

Ensure firewall allows inbound traffic on port 8081.

If properly configured, nexus will be accessible via the a combination of the public ip of the Droplet and port 8081:

```bash 
http://<Droplet-public-ip>:8081` 
```
The password for default admin user created at deployment can be found at the location below, assuming Nexus was installed at /opt 
```bash
/opt/sonatype-work/nexus3/admin.password
```

----------

# Publishing Artifacts to Nexus

To upload a JAR file to Nexus, both Gradle and Maven must be configured with:

-   Repository URL
    
-   Authentication credentials
    

----------

# Gradle Configuration

## Step 1 – Create Nexus User and Role

Inside Nexus:

-   Go to Settings → Users → Create Local User
    
-   Go to Settings → Roles → Create Role
    
-   Assign repository upload permissions
    
-   Attach the role to the new user
    

----------

## Step 2 – Update build.gradle
Clone this repo - [https://gitlab.com/twn-devops-bootcamp/latest/06-nexus/java-app](https://gitlab.com/twn-devops-bootcamp/latest/06-nexus/java-app)

```bash 
apply plugin: 'maven-publish'
```

```bash
publishing {
    publications {
        maven(MavenPublication) {
            artifact("build/libs/my-app-$version" + ".jar") {
                extension = 'jar'
            }
        }
    }

    repositories {
        maven {
            name = 'nexus'
            url = "http://<Droplet-ip>:8081/repository/maven-snapshots/"
            allowInsecureProtocol = true

            credentials {
                username = project.repoUser
                password = project.repoPassword
            }
        }
    }
}` 
```
If Gradle shows a Groovy DSL deprecation warning, ensure all properties use `=` assignment syntax.

----------

## Step 3 – Create gradle.properties file

In the newly created file assign the following variables:
```bash
repoUser=your_nexus_username 
repoPassword=your_nexus_user_password` 
```
----------

## Step 4 – Build Project
Run the following command on the terminal
```bash 
gradle build` 
```
----------

## Step 5 – Publish Artifact
Change directory to the root of the application before running the following command
```bash 
gradle publish` 
```
----------

# Maven Configuration
Clone the Maven-java app from this repo - [https://gitlab.com/twn-devops-bootcamp/latest/06-nexus/java-maven-app](https://gitlab.com/twn-devops-bootcamp/latest/06-nexus/java-maven-app)

## Step 1 – Add Deploy Plugin to pom.xml

```bash
<plugin> 
	<groupId>org.apache.maven.plugins</groupId> 
	<artifactId>maven-deploy-plugin</artifactId> 
	<version>3.1.4</version> 
</plugin>` 
```
----------

## Step 2 – Configure Distribution Management
```bash
<distributionManagement> 
	<snapshotRepository> 
		<id>nexus-snapshots</id> 
		<url>http://<Droplet-public-ip>:8081/repository/maven-snapshots/</url>	   								
	</snapshotRepository> 
</distributionManagement>` 
```
----------

## Step 3 – Configure Maven Credentials

Create file:

`~/.m2/settings.xml` 

Add:
```bash
<settings> 
	<servers> 
		<server> 
			<id>nexus-snapshots</id> 
			<username>your-nexus-username</username> 
			<password>your-nexus-password</password> 
		</server> 
	</servers> 
</settings>` 
```
----------

## Step 4 – Build and Deploy
Make sure you are in the root directory of the app, then run these commands to build and deploy
```bash
mvn package
mvn deploy` 
```
----------

# Security Best Practices

-   Restrict firewall to necessary ports only
    
-   Run Nexus as non-root user
    
-   Apply least privilege access control
    
-   Store credentials securely
       

----------

# Conclusion

This project demonstrates:

-   Infrastructure provisioning on DigitalOcean
    
-   Linux system configuration
    
-   Nexus Repository setup
    
-   Artifact publishing with Gradle
    
-   Artifact deployment with Maven
    
-   Secure repository management practices
    

