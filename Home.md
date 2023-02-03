Welcome to the Anchore-engine-tool-install- wiki!
Anchore engine tool install 

step 1: Prerequisites

1. Docker install:

apt-get install docker 

2. Docker-compose install:

apt install docker-compose

3. Jenkins install using below commands :

apt-get install openjdk-8-jdk

wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
apt-get update
apt-get install jenkins
systemctl restart jenkins
Step 2:— Setup the working directories and download the configuration files.
mkdir anchore
cd anchore
mkdir config
mkdir db
After then download docker-compose.yaml file using below command
curl -O https://engine.anchore.io/docs/quickstart/docker-compose.yaml


curl https://raw.githubusercontent.com/anchore/anchore-engine/master/scripts/docker-compose/config.yaml -o /anchore/config/config.yaml
Step 3: — Install and start the Anchore Engine


docker-compose up -d


 verify Anchore Engine is running with the command:
docker-compose exec api anchore-cli system status


Step 4: — Install AnchoreCLI
apt-get update
apt-get install python3-pip
pip install --upgrade setuptools
Step 5: Install the Anchor CLI using python-pip
pip install anchorecli
(optional)This command will download and install the files for the AnchoreCLI. After installation, we now need to source our .profile file to using the command(optional)
source ~/.profile
Step 6: To verify if the installation is successful and version of the Anchorecli, use the command
anchore-cli --version
Step 7 :To check anchore-CLI system status, use the command
anchore-cli --url http://localhost:8228/v1 --u admin --p foobar system status
Step 8: To pass the URL, run
ANCHORE_CLI_URL=http://localhost:8228/v1
ANCHORE_CLI_USER=admin
ANCHORE_CLI_PASS=foobar


Step 9 :The above sets the parameters only for the current shell. To set the current shell and other processes that start from it, we use the export command
export ANCHORE_CLI_URL
export ANCHORE_CLI_USER
export ANCHORE_CLI_PASS


Step 10 : — Adding and analyzing images
anchore-cli image add <image name>
For example:
anchore-cli image add openjdk:8-jre-alpine


Step 11:  To see the list, run the command
anchore-cli image list 
For example:
root@kind-kubernets:/home/ubuntu# anchore-cli image list
Full Tag                        Image Digest                                                                   Analysis Status
docker.io/openjdk:10-jdk        sha256:923d074ef1f4f0dceef68d9bad8be19c918d9ca8180a26b037e00576f24c2cb4        analyzed
docker.io/openjdk:11-jdk        sha256:d0493f7e52398c5753b95dfacd95dd0da67a6924903deac1e2c8aa8266055fda        analyzed
docker.io/openjdk:8-jdk         sha256:677668e1de865f81f9c18afa6a627033759cc9668b20d8399e437458f5a1d362        analyzing




Step 12: — Retrieve and view analysis results


anchore-cli image vuln <image name> all
For example:
anchore-cli image vuln openjdk:8-jre-alpine all
To see the policy evaluation results for the unstable image
anchore-cli evaluate check <openjdk:8-jre-alpine>


Referenced Document:
https://geekflare.com/anchore-container-security-scanner/














































