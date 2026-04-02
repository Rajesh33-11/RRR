Verify Git
git --version

Verify Java
java --version

Install Java (JDK)
Maven requires Java.
apt install openjdk-17-jdk -y


Verify Java
java --version


Verify Maven
mvn --version

Install Maven
Apt install maven -y



Verify Maven
mvn --version

Verify Docker
docker --version



Install Docker
Apt install docker.io -y

Verify Docker
docker --version

Verify AWS CLI
aws --version

Install AWS CLI
AWS CLI is required to push images to ECR.
apt update && apt install unzip -y
Curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

Verify AWS CLI
aws --version

Configure AWS CLI
Configure AWS credentials.

aws configure



Git → Maven → Docker → ECR

Clone the Git Repository
git clone https://github.com/azuredevops7/maven-project.git

cd maven-project/


Build the Project Using Maven
mvn clean package

After successful build, check output.
Ls -> cd target -> ls target


Create Dockerfile
Vim Dockerfile

FROM tomcat:9.0.111-jdk8

RUN rm -rf /usr/local/tomcat/webapps/*

COPY target/NETFLIX-1.3.2.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080

CMD ["catalina.sh", "run"]

Build Docker Image
docker build -t maven-web-app .


Verify image
docker images




Create AWS ECR Repository
Services → ECR → Create Repository



Login to AWS ECR
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin 579039992723.dkr.ecr.ap-south-1.amazonaws.com


Tag Image
docker tag maven-web-app:latest 579039992723.dkr.ecr.ap-south-1.amazonaws.com/maven-web-app:latest
Push Image
docker push 579039992723.dkr.ecr.ap-south-1.amazonaws.com/maven-web-app:latest



