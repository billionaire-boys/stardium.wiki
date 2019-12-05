## 목적
PR 리뷰는 코드의 품질도 있지만, 빌드가 되는지 확인하는 것도 중요하다.  
많은 PR을 일일이 pull 받아 로컬환경에서 빌드해 보는 것은 어려운 일이다.  
PR 요청자가 꼼꼼히 확인하고 PR하는것이 원칙이지만, 우리는 사람이므로 언제든 실수가 있을 수 있다.  
PR 요청자의 실수가 팀의 실수로 번지는 것은 좋지 않다. 또 PR 요청자에게 과도한 책임을 지우는 것은 우리 팀 문화에 맞지 않다.  
팀에서 PR내용의 빌드를 확인할 수 있는 시스템을 준비한다.  

## 개요
1. Github actions를 정의
2. Branch Setting
3. PR 체크 확인

## Github actions
`.git/workflows/` 디렉토리 밑에 yml 파일을 생성하면 actions가 등록된다.  
```yml
# build-check.yml
name: Build Check
on: [pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v1
    - name: Set up JDK 11
      uses: actions/setup-java@v1
      with:
        java-version: 11
    - name: Build with Gradle
      run: ./gradlew build
```
여기까지 구성하면 PR시 빌드를 수행하지만, 빌드가 성공했는지 실패했는지 확인하려면 직접 확인해야 한다.

## Branch Setting
브랜치 보호 설정으로, 모든 PR에 대해 특정 작업을 수행하게 할 수 있다.  
프로젝트 레포에서 Setting -> Branch 탭  
![add rule](https://user-images.githubusercontent.com/40727649/70203831-9f4b4c00-1761-11ea-85f5-6b838df24c0b.png)

구성한 github actions를 등록한다.
![check](https://user-images.githubusercontent.com/40727649/70203884-cdc92700-1761-11ea-93a9-4da950f4d1a1.png)

## PR 체크
빌드가 실패하는 PR은 다음과 같이 표시된다.
![fail](https://user-images.githubusercontent.com/40727649/70204029-4e882300-1762-11ea-8638-7190998748c6.png)