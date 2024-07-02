## Welcome to the Migration of the On-prem Ci/Cd Pipeline Project to AWS wiki!

![Migration](https://github.com/Skorekaj/Migration_OnPrem_Ci-Cd_Pipeline_Project_to_AWS/blob/main/Screenshot%202024-07-02%20at%2009.00.06.png?raw=true)

### Description:
In this project i'm migrating the on-premise [prior OnPrem Ci/CD project](https://github.com/Skorekaj/CICD-Pipieline_Jenkins_SonarQube_Docker_NginX_OnPrem/wiki) to AWS, due to decommissioning of the on-prem infrastructure.<br>


### How it works:
Using Terraform and IaC, i create a the configuration files for creating the AWS environment. 
From the Terraform IaC, i get the information for the newly created EC2 resources by saving output from the IaC run to a file.
I create a python program that extracts the EC2 information from the file created.
Lastly i create a BASH script that wraps the hole thing into one migration command that kicks of the Terraform scripts, extracts the relevant AWS/EC2 information from the Terraform IaC using the python program and then Migrates the content of the On-prem Docker images to AWS in one automated step.

### Details:
Further details and collateral can be found in the [code section](https://github.com/Skorekaj/Migration_OnPrem_Ci-Cd_Pipeline_Project_to_AWS)
<br>
1. Install Terraform on a 3rd party Linux SBC
2. Configure AWS CLI
3. Create a directory for the Terraform configuration files main.tf, etc. [Files](https://github.com/Skorekaj/Migration_OnPrem_Ci-Cd_Pipeline_Project_to_AWS)
4. Kick of the migration with the run.sh bash script. This will start the Terraform IaC and create the AWS resources and spit out an output file. The script will wait until the AWS recourses are on line and then proceed by running the python program.
5. The python program extracts the IP information for the EC2 instances and in turn kicks off a migration script for each of the resources being migrated.
6. Once finished all that is left is to change the webhook from github to point to the new Ec2 Jenkins instance.
