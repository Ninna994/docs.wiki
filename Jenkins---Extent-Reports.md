# Jenkins

## Installation

* Download Jenkins .war [Link](https://www.jenkins.io/download/)
* cmd-command ```bash java -jar jenkins.war --httpPort=8085```
* save generated password
* access Jenkins using localhost:8085 and providing temp password
* Manage Jenkins > Global Tool Configuration > setup JAVA_HOME and MAVEN_HOME - uncheck install automatically
* Paste project in .jenkins file under Users folder
* Directory - ${JENKINS_HOME}/Maven
* Build > Invoke top-level Maven targets
   * Goals -> commands -> test -PRegression

## Schedule

```bash MINUTE (0-59), HOUR (0-23), DAY (1-31), MONTH (1-12), DAY OF THE WEEK (0-6) ```

# Extent Reports
