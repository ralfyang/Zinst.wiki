# Zinst 메뉴얼
## 개요
* zinst는 분산된 서버군의 효율적인 관리와 제어를 위해 개발 되었습니다. 예를 들어 특정 리눅스 장비 하나를 관리용도의 메니저 서버로 구성 한 다음, 해당 서버에서 다른 서버로 ssh를 통해 접속이 가능하다면, 한번의 명령어를 바탕으로 복수개의 서버를 관리 할 수 있습니다.
 * 예) 192.168.1.101 서버부터 192.168.1.199 까지 하드웨어 스펙을 확인하는 command 
``` 
$ zinst ssh '/data/bin/hwconfig -c' -h 192.168.1.1[01-99]
```

* Zinst는 리눅스 시스템 운영에 필수적으로 사용되는 명령어를 기반으로, 작업을 간단하게 처리 할 수 있도록 제작 되었습니다.
 * 예) Load-balancer에 해당 서버를 등록하기 위해 Virtual IP를 loopback으로 등록하는 작업
```
$ zinst set vipctl.vips=192.168.2.10
$ zinst start vipctl

$ ifconfig 
lo:test1  Link encap:Local Loopback  
          inet addr:192.168.10.100  Mask:255.255.255.255
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
```
* 위 예제와 같은 결과를 얻기 위해 직접 리눅스 명령어를 사용하게 된다면 많은 과정을 거치게 됩니다. 또한 해당 설정 내역에 관련하여 동적으로 관리가 힘들 수도 있습니다.
* 위 내용과 같이 해당 리눅스 시스템에 구성되어있는 zinst set 값은 아래와 같이 확인이 가능 합니다.
```
$ zinst set
vipctl.name=DEFAULT
vipctl.onboot=yes
vipctl.DIR=/data/src/html
vipctl.Check_file=l4-check.html
hwconfig.nameserver1=8.8.8.8
hwconfig.nameserver2=168.126.63.1
vipctl.vips=192.168.2.10
server_default_setting.name1=8.8.8.8
server_default_setting.name2=211.44.62.40
.
.
.
```
* 동일 VIP를 사용하는 다수의 시스템(192.168.2.101~192.168.2.110)의 loopback을 동시에 관리 하기 위해 아래와 같이 활용이 가능 합니다.
```
$ zinst set vipctl.vips=192.168.2.10 -h 192.168.1.1[01-10]
$ zinst start vipctl -h 192.168.1.1[01-10]
```
* 이처럼, zinst는 특정 리눅스 장비의 개별 관리에서 부터 복수개 이상의 서버군을 관리하는 목적으로 만들어졌습니다.
* ip범위 또는 host명의 범위(예 web101.test.com ~ web110.test.com)를 정규표현식 형태로 입력받아 수많은 서버 장비를 관리 할 수 있습니다.
* 마찬가지로 다양한 서버군에 대해 file의 복사, Daemon의 stop/start/restart 등을 수행 할 수 있으며, Crontab의 확인/수정, 특정 작업을 위해 제작한 스크립트를 패키지화 하여 설치/제거/설정변경 등을 수행 할 수 있습니다.
* 일련의 모든 작업은 history에 기록이 되어 작업 tracking이 가능합니다.




## 시작하기
### Download & install
* zinst는 두가지 형태로 설치가 가능합니다.
* 쉬운 구성 설치를 위해 github.io를 repository화 하여 사용이 가능합니다.
```
curl -sL bit.do/online-install | sh
```
* 위와 같이 설치 진행 시, sudo package가 필요하여 yum을 통해 자동 설치 진행 됩니다.
 * RedHat계열의 OS의 경우, yum을 통한 sudo 설치가 가능하나, Ubuntu 또는 Darwin의 경우는 그에 맞게 설치 command를 수정 하여 진행 해야 합니다.
 * 참고로, zinst 자체는 bash가 설치 된 모든 Linux, Unix 등에서 사용이 가능하나, 작업을 위한 일부 명령어(curl, bc, awk, sed, echo, printf, tar)는 OS 및 해당 명령어의 Version에 따라 다르게 출력 될 수 있습니다.

* github.io를 통해 설치 가능한 package를 적용하는 경우가 아닌, 자체적인 Package repository를 구축하고자 할 경우 아래와 같이 github의 source를 clone하여 사용 할 수 있습니다.
```
$ git clone https://github.com/goody80/Ralf_Dev.git
$ cd Ralf_Dev/1_zinst_starters_package/
$ install.sh
```
* 자체 repository를 구축 시, Apache web server가 설치됩니다.

### zinst help
* zinst는 별도의 `man-page`가 없습니다. 이는 zinst 명령어의 확산성을 위한 사상에서 시작합니다.
* A라는 서버에 zinst 명령을 통해 B라는 서버로 작업을 수행 시, `zinst` file은 자동으로 B 서버에 복제가 되어 업무를 수행합니다.


### self-config

## 원격 시스템군 관리하기
### ssh with zinst
### scp with zinst

## 패키지 설치 및 관리하기
### find
### install
### list
### remove

## 패키지 제작하기
### zicf(Zinst index configuration file)의 이해
### pkg_gen
### rpm2zinst

## 설치된 패키지 구성 관리하기
### sync
### restore

## 시스템 구성 관리하기
### set for configuration
### crontab

## 시스템 운영하기
### start/stop/restart
### on/off
### history

## 깊이 들어가보기
### getset
### track
### self-update

## Zinst 내부구조
### 디렉토리
### Nas를 활용한 dist 디렉토리 구성방안
### 주요 Cron job
 * package_tracker

## 활용 예제
### ex1) Dockerized system
### ex2) Backup solution [client / server]
### ex3) vip loopback control
### ex4) kernel update
### ex5) hosts file manager
### ex6) web server 구축하기
### ex7) tomcat server 구축하기
### ex8) Sudoers/OpenLDAP을 이용한 계정 정책 및 관리 시스템 구축하기
### ex9) 무중단 배포 시스템 구축하기
### ex10) iptables_port_forwarding 패키지를 이용한 간단한 port forwarding






