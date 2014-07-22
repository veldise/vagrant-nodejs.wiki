> 아래 내용은 ```vagrant up``` 으로 VM을 생성한 후  
> vagrant를 쓰지 않고 VM을 사용하고 싶을 때 사용하는 설정/구성들입니다.  

* 아래 내용은 다음 환경에서 수행되었습니다.
  * host: Windows 7
  * guest: CentOS 6.3
  * VirtualBox v4.3.12

## 공유폴더 자동 마운트하기
다음과 같은 순서로 진행된다.
1. 공유폴더 설정
2. 공유폴더 마운트 스크립트 등록

### 공유폴더 설정
* VirtualBox에서 공유 폴더는 ```장치 > 공유 폴더 설정...``` 이나 ```설정 > 공유 폴더``` 에서 설정할 수 있다.
[[images/vm_shared_dir.png]]
* 위 그림과 같이 되도록 공유할 폴더를 추가한다.

### 공유폴더 마운트 스크립트 등록
* 공유폴더를 마운트하는 명령은 다음과 같다.
```mount -t vboxsf workspace /workspace```

* 이를 VM boot 시에 자동으로 수행하는 방법은 두가지가 있다.
  1. ```.bashrc``` 파일에 등록
  2. ```chkconfig```로 시작 스크립트 등록

### ```.bashrc``` 파일에 등록하는 방법
모든 홈 폴더(ex)```/home/vagrant```)에는 ```.bashrc``` 파일이 있다.  
이 파일은 사용자 로그인과 같은 동작으로 shell이 시작될 때 수행된다.  
이 파일에 마운트 명령어를 집어넣으면 로그인할 때마다 마운트가 된다.  

1. vi 명령어로 해당 파일을 연다.
```vi ~/.bashrc```
2. 맨 마지막 줄에 다음과 같이 마운트 명령어를 기입한다.
```sudo mount -t vboxsf workspace /workspace```
3. source 명령을 사용하거나 재접속하면 적용된다. 
```source ~/.bashrc```

### ```chkconfig```로 시작 스크립트 등록하는 방법
```chkconfig```명령어로 쉘 스크립트 파일을 부팅시에 실행하도록 지정할 수 있다.  
하는 방법은 다음과 같다.  

#### 1) root 로 접속  
부팅시 수행될 스크립트를 지정하는 것이니 당연히 root/sudoer 권한이 필요하다.  

#### 2) 런 레벨 파악  
다음과 같은 명령어로 런 레벨을 확인할 수 있다.  
```
$> runlevel
N 3
```
혹은 다음과 같은 파일을 열어보면 확인할 수 있다.  
```
$> cat /etc/inittab
id:3:initdefault:
```
현재 내 VM에서는 런 레벨이 3인 것을 확인할 수 있다.  

#### 3) 쉘 스크립트 작성  
다음 위치로 이동한다.  
```$> cd /etc/rc.d/init.d/```

이 폴더 아래에 부팅시 실행할 스크립트를 작성한다.  
```$> vi vbshared```

(파일 내용)  
```sh
#!/bin/sh
# chkconfig: - 50 50
# description: 공유폴더 자동 마운트

mount -t vboxsf /workspace /workspace
```
이때 반드시 주석으로 chkconfig 구문을 넣어줘야 한다.  
(안 넣으면 service a does not support chkconfig 에러가 난다.)  

작성한 후에는 권한을 실행가능으로 변경한다.  
```$> chmod +x vbshared```

#### 4) chkconfig에 서비스 등록  
이제 다음과 같은 명령어를 내리면 chkconfig 목록에 추가할 수 있다.  
```$> chkconfig --add vbshared```

그리고 --list 옵션으로 확인해보면 다음과 같이 나온다.  
```
$> chkconfig --list | grep vbshared
vbshared        0:off   1:off   2:off   3:off   4:off   5:off   6:off
```
각 숫자는 런 레벨을 뜻한다. 현재는 모든 런 레벨에서 부팅시 실행이 off 되어있다.  
런 레벨 3일때 실행하도록 변경하자.  
```
$> chkconfig --level 3 vbshared on
$> chkconfig --list | grep vbshared
vbshared        0:off   1:off   2:off   3:on    4:off   5:off   6:off
```

#### 5) 재부팅 후 확인  
이제 VM을 재부팅 하면 mount 명령이 잘 실행되어 공유폴더가 구성된 것을 확인할 수 있다.  

