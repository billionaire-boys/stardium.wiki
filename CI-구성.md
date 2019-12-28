# 목표
- 배포를 자동화하여 빌드에 신경쓰지 않고 개발에 집중한다.
- 빌드 실패나 테스트 실패를 감지하여 알려준다.
- 최소한의 코드 퀄리티 기준을 준수한다.

# 스택
- AWS EC2 (t2.medium)
- Jenkins
- Github Webhooks
- Shell script

# EC2
인스턴스 이름 : `EC2-STARDIUM`

키 페어 : `key-stardium.pem`

OS : Ubuntu 18.04
## 구성
```bash
sudo wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add - &&
sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list' &&
apt-get update &&
apt-get install -y openjdk-11-jdk-headless mysql-server jenkins
```

# jenkins
계정 : **오프라인으로 공유**
## Overview
젠킨스는 사용자가 해야 할 작업을 대신 해준다. 배포를 위한 팀원들의 수작업을 대신 해줄 수 있다. 작업(job)과 빌드유발(trigger)를 정의하면 jenkins가 이벤트 발생 시 작업을 실행한다.  

젠킨스는 다음과 같이 구성했다.  
trigger : `github webhooks`로 프로젝트 레포에 푸시할 때.  
job : 프로젝트 디렉토리의 `deploy.sh`를 실행하는 것으로 구성했다.

## Step
### 젠킨스 환경변수 설정
젠킨스의 기본 포트는 8080이다. 우리는 어플리케이션이 8080을 사용하게 할 것이므로 포트를 바꿔야 한다. 8000포트로 변경한다. 이를 위한 EC2 네트워크 인터페이스도 변경되어 있다. 포트는 `/etc/sysconfig/jenkins` 파일에서 변경할 수 있다. 변수 이름은 JENKINS_PORT.
```bash
sudo vim /etc/sysconfig/jenkins`
```
### 권한 설정
젠킨스는 유저와 다른 계정으로 명령을 수행한다. EC2 우분투에 ssh로 접속하면 `ubuntu`유저로 로그인된다. 젠킨스는 `jenkins` 계정으로 명령을 수행한다.  
`jenkins` 유저가 sudo 명령을 실행하려면 권한이 필요하다. jenkins 유저에게 sudo 권한을 주는 것이 바람직하진 않다. 그러나 빠르고 간단하게 CI 환경을 구성할 수 있고, 문제 소지가 있는 명령을 수행하지 않으므로 sudo 권한을 부여한다.  

방법1.
`/etc/sudoers` 설정 변경
```bash
sudo vim /etc/sudoers
```
```
# User privilege specification
root    ALL=(ALL:ALL) ALL
jenkins ALL=(ALL:ALL) NOPASSWD: ALL
```

방법2.
유저 그룹에 jenkins를 추가한다.
```
usermod -a -G ubuntu jenkins
```
> usermod -a -G GROUP_NAME USER_NAME


### 프로젝트 디렉토리
프로젝트 경로는 `/home/ubuntu/stardium`이다. 
```bash
cd /home/ubuntu
git clone -b dev https://github.com/billionaire-boys/stardium && cd stardium
```

### jenkins shell
젠킨스가 실행해야 할 작업은 깃헙으로부터 소스를 당겨오고, `deploy.sh`를 실행하는 것이다.
```
APP_DIR = /home/ubuntu/stardium
cd $APP_DIR
git pull
$APP_DIR/deploy.sh
```

## GitHub webhooks
[공식문서](https://developer.github.com/webhooks/)

## deploy.sh
```
APP_PID=`sudo lsof -i :8080 | awk 'NR == 2 {print $2}'`
echo running pid of stardium:
echo $APP_PID
kill $APP_PID

cd /home/ubuntu/stardium
git pull

./gradlew clean build
java -jar -Dserver.port=8080 build/libs/stardium-0.0.1-SNAPSHOT.jar &
```