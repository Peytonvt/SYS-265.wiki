# Tech Journal: Lab - Git and Linux SSH Script

**Your Name**

## Introduction
This journal entry documents the lab on Git and Linux SSH Script. The lab focuses on setting up Git for version control and configuring SSH for secure communication between systems.

## Part 1: Git
### Installation on docker01
Installed Git on docker01 as instructed.

### Cloning the Repository
Cloned the repository to docker01 and organized the directory structure.

### Adding, Committing, and Pushing
Added configuration files, committed changes, and pushed to GitHub.

### Cloning Repository on mgmt01
Installed Git on mgmt01 and cloned the repository. Created a directory and README.md file with arbitrary content.

### Correcting README.md
Used echo command to correct the hostname in README.md file.

### Pulling Changes
Pulled changes from mgmt01 to docker01 to sync repositories.

## Part 2: Hardening SSH
### Organizing Repository
Created directories and a shell script called secure-ssh.sh.

### Pushing Changes
Pushed changes to GitHub.

### Generating RSA Keypair
Created an RSA Keypair on web01 and copied the public key to the local repo.

### Testing Passwordless Login
Tested manual configuration for passwordless login from web01 to docker01.

### Modifying secure-ssh.sh Script
Modified secure-ssh.sh script to create a passwordless user using a passed parameter for username.

### Testing Script and Login
Tested the modified script on docker01 and demonstrated passwordless SSH login from web01.

### Links to Files and Journal
- [secure-ssh.sh file on GitHub](link_to_secure-ssh.sh_file)
- [Link to Tech Journal](link_to_tech_journal)

## Conclusion
This lab provided hands-on experience with Git for version control and SSH for secure communication. Understanding these tools is crucial for managing configurations and ensuring system security in IT environments.

## Future Considerations
In future configurations, advanced Git workflows such as branching and merging can be explored, along with additional SSH hardening techniques for enhanced security.
