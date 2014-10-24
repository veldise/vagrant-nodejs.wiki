### 개요
* vagrant를 이용한 개발 환경 구축

### 작업 환경
* Windows 7
* Windows 8.0
* Windows 8.1
* Oracle VM : ver 4.3.18
* Vagrant : ver 1.6.3
* guest : CentOS 6.4

---

### 환경설정
* VM과 연동할 공유폴더를 생성
	- ex)C:\workspace
* 생성한 공유 폴더안에 환경설정을 위한 vagrant File을 다운 받습니다.
	* https://github.com/veldise/vagrant-nodejs
* 다운받은 압축 파일을 공유폴더내에서 압축을 해제합니다.
    - Vagrnatfile
    - README.md
    - taz 폴더

### 확인사항
* Oracle VM 과 Vagrant가 미 설치 경우
    * Oracle VM : ver 4.3.18 설치
    * Vagrant : ver 1.6.3 설치
* Oracle VM 과 Vagrant가 설치 경우
    * 사용중인 Oracle VM 과 Vagrant 버전을 확인합니다.
    * 버전이 다르다면 버전에 맞게 업데이트 또는 재설치 해주시기 바랍니다.
	* Vagrantfile 의 vm.box를 확인해주시기 바랍니다.
		* config.vm.box = "CentOS-6.4-x86_64"

---

### Oracle VM 밒 Vagrant 설치
* Oracle VM VirtualBox 다운 로드 및 설치
	- https://www.virtualbox.org/
* Vagrant 다운로드 및 설치
	- http://downloads.vagrantup.com/

### 가상머신 생성
* 새로운 공유 폴더 생성 경우
	- cmd(명령어 프롬프트) 실행
	- 설정한 공유 폴더로 이동
	- 명령어 : vagrant up 실행
* 사용중인 공유 폴더 유지하는 경우
    * vm.box 정보가 동일해야 합니다.
        - cmd(명령어 프롬프트) 실행
        - 사용중인 공유폴더롤 이동
        - 명령어 : vagrant provision 실행

---

### 서버 실행 및 확인
* 생성한 vm을 실행 후 로그인 합니다.
	- ssh 로그인
		+ ID/PW : root/vagrant
		+ ID/PW : vagrant/vagrant
* Python을 확인합니다.
``` python -v```

* Node.js를 확인합니다.
``` node -v```

* Protobuf를 확인합니다.
``` protoc --version ```

* mongo를 확인합니다.
```  mongo --version```

#### VM 환경 설정
* root 로그인한 경우 sudo 명령어는 필요 없습니다.
* 공유 폴더 설정
	- sudo mount -t vboxsf workspace /home/vagrant/workspace
	- 폴더 공유되었는지 확인 합니다.
	- vim을 실행 합니다. vi sudo /etc/rc.d/rc.local
		+ touch /var/lock/subsys/local 아래 mount 명령어를 추가합니다.
		+ mount -t vboxsf workspace /home/vagrant/workspace
	- vm 재실행 하여 공유폴더 mount가 자동으로 되는지 확인힙니다.
* ssh-key 생성
	1. ssh-keygen -t rsa
	2. cd ~/.ssh이동하여 ssh key 생성 되었는지 확인합니다.
	3. key가 정상적으로 생성 되었다면 vi 또는 cat을 사용하여 id_rsa.pub의 키를 복사합니다.
		- vi id_rsa.pub or cat id_rsa.pub
* git 설정
	1. 복사한 id_rsa.pub를 git hub에 등록합니다.
		1.settings -> SSH Keys -> Add SSH key
		2.Title에 아이디(멜주소)입력 -> Key에 복사한 키를 입력하고 Add key클릭
	2.git config를 설정
		1.home에서 vi .gitconfig 파일은 open합니다.
		2.[user]라는 부분이 있는지 없는 경우 아래와 같이 추가합니다.
			```[user]
            		name = [이름]
                    email = [github 사용 email]
            ```
            
---

### 설치 주의사항
#### port forwarding 중 vagrant up 실패
1. vagrant up 시 port forward error 가 난다면 이미 잡혀있는 경우입니다.
2. VagrantFile의 # port forwar부분을 주석처리 해주세요.
	- config.vm.network "forwarded_port", guest: 8080, host: 8080
    - config.vm.network "forwarded_port", guest: 3030, host: 3030
3. vagrant up 실행

#### vagrant 재설치 후 vagrant up 실패
1. vagrant 재설치시 내부적으로 PATH 못찾아 나는 오류입니다.
2. vagrant를 repair 해주시기 바랍니다.
3. 재부팅 해주시고
4. vagrant up 실행

#### VM 환경 설정 주의사항
1. Problem: Can’t mount shared folder. Mount command return protocol error.
2. Oracle VM에 해당 박스에 공유 폴더 설정이 맞게 되었는지 확인해주시기 바랍니다.
3. 잘못 설정 되어있다면 재실행후 VM을 재실행 해주시기 바랍니다.
4. 공유폴더 mount 되었는지 확인합니다.