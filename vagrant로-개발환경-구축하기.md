## 개요
* vagrant를 이용한 개발 환경 구축
* 아래 작업들은 다음과 같은 환경에서 수행되었습니다.
    * Windows 7
    * Windows 8.0
    * Windows 8.1
    * VirtualBox : ver 4.3.18
    * Vagrant : ver 1.6.3
    * guest O/S : CentOS 6.4

## 목차/순서
1. [VirtualBox, Vagrant 설치](#1-virtualbox-vagrant-%EC%84%A4%EC%B9%98)
2. [폴더 생성, 파일 다운로드](#2-%ED%8F%B4%EB%8D%94-%EC%83%9D%EC%84%B1-%ED%8C%8C%EC%9D%BC-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C)
3. [가상머신 생성](#3-%EA%B0%80%EC%83%81%EB%A8%B8%EC%8B%A0-%EC%83%9D%EC%84%B1)
4. [서버 실행 및 확인](#4-%EC%84%9C%EB%B2%84-%EC%8B%A4%ED%96%89-%EB%B0%8F-%EC%84%A4%EC%B9%98-%ED%99%95%EC%9D%B8)
5. [VM 환경 설정](#5-vm-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95)
6. [git 설정](#6-git-%EC%84%A4%EC%A0%95)


---

## 1. VirtualBox, Vagrant 설치
* Oracle VM VirtualBox 다운로드 및 설치
    - https://www.virtualbox.org/
* Vagrant 다운로드 및 설치
    - http://downloads.vagrantup.com/

## 2. 폴더 생성, 파일 다운로드
* VM과 연동할 공유폴더를 생성합니다.
    - ex) D:\workspace
* 생성한 폴더 안에 vagrant 수행을 위한 파일들을 다운받습니다.
    * https://github.com/veldise/vagrant-nodejs/archive/master.zip
* 다운받은 파일을 생성한 폴더에 압축 해제합니다.
* ※ vagrant up 직전의 폴더 상태
```
    /workspace/
        └/vagrant-nodejs
            └/package
            └Vagrantfile
```
---


## 3. 가상머신 생성
* 명령어 프롬프트(cmd)를 실행합니다.
    + ```Windows + R```, ```cmd``` 입력 후 실행
* Vagrantfile 위치로 이동합니다. (앞서 다운받은 파일을 압축 해제한 폴더 위치)
    + ```cd d:\workspace```
* vagrant up을 수행합니다,
    + ```vagrant up```
* 수행이 끝나면 VM을 다음 명령어로 종료합니다.
    + ```vagrant halt```

---

## 4. 서버 실행 및 설치 확인
* VirtualBox에서 생성된 VM을 확인하고 실행합니다.
* 이후 PuTTy등의 프로그램으로 접속합니다.
    - 계정 정보
        + ID / PW : root / vagrant
        + ID / PW : vagrant / vagrant
* 프로그램들이 잘 설치되었는지 확인합니다.
```bash
python -V            # Python
node -v              # Node.js
protoc --version     # Protocol Buffer
mongo --version      # MongoDB
```

## 5. VM 환경 설정
### 공유 폴더 설정
* ※ 아래 내용은 root 권한으로 수행해야 합니다.
* mount 명령어로 공유폴더를 연결합니다.
    + ```mount -t vboxsf workspace /workspace```
* vim을 실행 합니다.
    + ```vi /etc/rc.d/rc.local```
* 아래 내용을 추가합니다.
    + ```mount -t vboxsf workspace /workspace```
* 차후 VM을 재실행하여 공유폴더가 자동으로 공유되는지 확인힙니다.

## 6. git 설정
### ssh key 생성
1. ssh key를 생성합니다.
    - ```ssh-keygen -t rsa```
2. ~/.ssh/id_rsa.pub 파일의 내용을 복사합니다.
    - ```cat id_rsa.pub```
3. 복사한 내용을 Github에 등록합니다.
    1. settings -> SSH Keys -> Add SSH key
    2. Title 입력 -> Key에 복사한 키를 입력 -> Add key

### git 계정 설정
* 아래와 같이 이름과 이메일을 설정합니다.
```bash
git config --global user.name "이름"
git config --global user.email "이메일"
```

---

### 설치 주의사항
#### port forwarding 중 vagrant up 실패
1. vagrant up 시 port forward error 가 난다면 이미 잡혀있는 경우입니다.
2. Vagrantfile의 port forward 부분을 아래와 같이 주석처리 해주세요.
```ruby
# config.vm.network "forwarded_port", guest: 8080, host: 8080
# config.vm.network "forwarded_port", guest: 3030, host: 3030
```

#### vagrant 재설치 후 vagrant up 실패
1. vagrant 재설치시 내부적으로 PATH를 찾지 못해 발생하는 오류입니다.
2. vagrant를 제어판 > 프로그램 추가/제거 에서 repair 해주시기 바랍니다.

#### VM 환경 설정 주의사항
1. Problem: Can’t mount shared folder. Mount command return protocol error.
2. VirtualBox VM에서 공유 폴더 설정이 맞게 되었는지 확인해주시기 바랍니다.
3. 잘못 설정되어 있다면 다시 설정 후 VM을 재실행 해주시기 바랍니다.

#### could not detect VirtualBox 에러 발생시
```
Vagrant could not detect VirtualBox! Make sure VirtualBox is properly installed.

Vagrant uses the `VBoxManage` binary that ships with VirtualBox, and requires
this to be available on the PATH. If VirtualBox is installed, please find the
`VBoxManage` binary and add it to the PATH environmental variable.
```
다음 내용을 참조하세요. (추후 문서 수정)  
http://stackoverflow.com/questions/25963870/windows-8-1-vagrant-could-not-detect-virtualbox-make-sure-virtualbox-is-proper
