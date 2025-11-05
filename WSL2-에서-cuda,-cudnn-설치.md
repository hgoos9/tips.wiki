# WSL2 에서 cuda, cudnn 설치
 

* 참고 :

 [Window10 | WSL2 & Ubuntu 설치 과정, WSL2 NVIDIA Driver 설치, WSL2 CUDA 설치, WSL2 cudnn 설치](https://iambeginnerdeveloper.tistory.com/199) 

[1. NVIDIA GPU Accelerated Computing on WSL 2 — CUDA on WSL 12.3 documentation](https://docs.nvidia.com/cuda/wsl-user-guide/index.html) 

 

## wsl2  설치
 윈도우  powershell을 관리자 모드로 실행시키고,  'wsl --install -d Ubuntu20.04' 를 실행하여, wsl2  ubuntu 20.04 설치 

### 설치

```
PS C:\Users\Lenovo> wsl --install -d Ubuntu-20.04
```

### 설치 확인

```

PS C:\Users\Lenovo> wsl --list
Linux용 Windows 하위 시스템 배포:
Ubuntu-20.04(기본값)

```

### 참고 : 삭제
```

PS C:\Users\Lenovo> wsl --deregister Ubuntu-20.04
 
```

### 참고 : WSL2 ubuntu 20.04 ssh접속을 위해 openssh-server 재설치.
apt update 하고 openssh-server remove 하고 다시 install해야 WSL2 ubuntu로 ssh 접속 가능해짐.

 

### 참고 : WSL2 ubuntu 20.04 고정 IP 설정.

```
(base) bluedot@DESKTOP-NV2IODN:~$ cat /etc/netplan/00-installer-config.yaml
network:
  ethernets:
    eth0:
      addresses: [172.30.208.2/20]
      gateway4: 172.30.208.1
      nameservers:
        addresses: [168.126.63.1,8.8.8.8]
  version: 2
(base) bluedot@DESKTOP-NV2IODN:~$
 ```

### 참고 : WSL2  외부에서 접속 가능하게 설정.
[Connecting to WSL2 server via local network](https://stackoverflow.com/questions/61002681/connecting-to-wsl2-server-via-local-network) 

* host window에서 powershell 관리자 권한 으로 아래와 같이 실행.

* 외부에서 22번(ssh)으로 접속하면, wsl2로 port-forwarding 해줌.


```
# 22번 방화벽 open
netsh advfirewall firewall add rule name="Allowing SSH connections" dir=in action=allow protocol=TCP localport=22

# 내부 wsl로 ssh port-forwarding
netsh interface portproxy add v4tov4 listenport=22 listenaddress=0.0.0.0 connectport=22 connectaddress=172.30.208.2

# port-forwarding 확인
netsh interface portproxy show all

# port-forwarding 삭제
netsh interface portproxy del v4tov4 listenport=22 listenaddress=0.0.0.0
```

### 참고 : host윈도우 리부팅시 WSL2 자동실행하게 하는 방법.

* 작업스케줄러에 22번 port forwarding 설정 추가.
  * 작업스케줄러에서 보안옵션에 '사용자의 로그온 여부에 관계없이 실행'/'가장 높은 수준의 권한으로 실행'에 체크, 트리거에 '시작할때' 로 선택.
  * 동작에서는 '프로그램/스크립트'에 'C:\Windows\System32\cmd.exe'를, '인수 추가'에 '/c "C:\Scripts\wsl-ssh-portproxy.cmd"'를 넣었음.
  * wsl-ssh-portproxy.cmd 파일에는 위의 port-forward 명령어가 들어 있음.

* 작업스케줄러에 wsl 실행 설정 추가.

  * wsl자동실행을 위해서는 작업스케줄러에서 보안옵션에 '사용자가 로그온할때만 실행'과 트리거에 '로그온할때' 로 해야함. 다른 시작조건에서는 wsl이 작동되지 않았음.
  * 동작에서는 '프로그램/스크립트'에 'C:\Windows\System32\wsl.exe'를, '인수 추가'에 '-d Ubuntu-22.04 -u hgoos'를 넣었음.  

* 그래서, 컴퓨터 리부팅시 wsl자동 시작하게 하려면, 리부팅시 자동로그인 되게 해야함.
  * netplwiz 에서 '사용자 이름과 암호를 입력해야 이 컴퓨터를 사용할수 있음' 체크 제거하여, 리부팅시 자동으로 로그온되고, 로그온되었으니 자동으로 wsl 실행됨.


## nvidia 드라이버 설치
 

[GPU in Windows Subsystem for Linux (WSL)](https://developer.nvidia.com/cuda/wsl)  에서 ‘Get CUDA Drive’ 버튼을 눌러서, 윈도우용  nvidia 드라이버 다운 받아서 설치.

윈도우 드라이버를 설치 하면, wsl2(ubuntu) 에서 nvidia-smi 로 정보가 나와야 한다.(host 와 wsl2가 nvidia 드라이버는 공유하는듯)


```
(base) bluedot@DESKTOP-NV2IODN:~$ nvidia-smi
Mon Jul  3 19:24:16 2023
+---------------------------------------------------------------------------------------+
| NVIDIA-SMI 535.54.06              Driver Version: 536.40       CUDA Version: 12.2     |
|-----------------------------------------+----------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |         Memory-Usage | GPU-Util  Compute M. |
|                                         |                      |               MIG M. |
|=========================================+======================+======================|
|   0  NVIDIA GeForce RTX 4070 ...    On  | 00000000:01:00.0  On |                  N/A |
| N/A   43C    P5               5W /  80W |    749MiB /  8188MiB |      2%      Default |
|                                         |                      |                  N/A |
+-----------------------------------------+----------------------+----------------------+

+---------------------------------------------------------------------------------------+
| Processes:                                                                            |
|  GPU   GI   CI        PID   Type   Process name                            GPU Memory |
|        ID   ID                                                             Usage      |
|=======================================================================================|
|  No running processes found                                                           |
+---------------------------------------------------------------------------------------+
(base) bluedot@DESKTOP-NV2IODN:~$
(base) bluedot@DESKTOP-NV2IODN:~$
 ```

## cuda toolkit 설치
[CUDA Toolkit 11.1.0](https://developer.nvidia.com/cuda-11.1.0-download-archive?target_os=Linux&target_arch=x86_64&target_distro=WSLUbuntu&target_version=20&target_type=deblocal) 

nvidia driver 버전과 상관없이 cuda toolkit 버전은 11.1로 설치.


```
wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-wsl-ubuntu.pin

sudo mv cuda-wsl-ubuntu.pin /etc/apt/preferences.d/cuda-repository-pin-600

wget https://developer.download.nvidia.com/compute/cuda/11.1.0/local_installers/cuda-repo-wsl-ubuntu-11-1-local_11.1.0-1_amd64.deb

sudo dpkg -i cuda-repo-wsl-ubuntu-11-1-local_11.1.0-1_amd64.deb

sudo apt-key add /var/cuda-repo-wsl-ubuntu-11-1-local/7fa2af80.pub

sudo apt-get update

sudo apt-get -y install cuda-11-1
```

## cudnn  설치 및 그외 package 설치
[NVIDIA cuDNN Archive](https://developer.nvidia.com/rdp/cudnn-archive)  에서 cudnn-11.1-linux-x64-v8.0.4.30.tgz 을 다운로드.

다음과 같이 conda, cudnn 설정 하고, pip로 필요한 package 설치 한다.

```


#!/bin/sh
​
# set conda env
wget install https://repo.anaconda.com/archive/Anaconda3-2023.03-1-Linux-x86_64.sh
sh Anaconda3-2023.03-1-Linux-x86_64.sh
source ~/.bashrc
# python 설치 python 3.8 이상
## anaconda는 따로 설치할 필요 없는듯.
​
# step 2

## add bashrc 
vim ~/.bashrc
export PATH=/usr/local/cuda-11.1/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda-11.1/lib64:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=/usr/local/cuda-11.1/extras/CUPTI/lib64:$LD_LIBRARY_PATH
source ~/.bashrc
​
tar -xvf cudnn-11.1-linux-x64-v8.0.4.30.tgz
sudo cp cuda/include/* /usr/local/cuda-11.1/include/
sudo cp -P cuda/lib64/* /usr/local/cuda-11.1/lib64/
sudo chmod a+r /usr/local/cuda-11.1/lib64/libcudnn*
​
# install tensorrt 
#pip install torch==1.12.0+cu111 torchvision==0.13.0+cu111 --extra-index-url https://download.pytorch.org/whl/cu111
pip install torch==1.12.0 torchvision==0.13.0 --extra-index-url https://download.pytorch.org/whl/cu111
pip3 install tensorrt==8.5.2.2
pip3 install cupy-cuda111
pip3 install tqdm==4.62.0
pip3 install numpy==1.21.6
pip3 install opencv-python==4.7.0.68
``` 

pip3 install tensorrt==8.5.2.2 가 설치 실패하는 경우, 다음과 같이 했더니 설치가 된듯.

[ERROR: Could not find a version that satisfies the requirement nvidia-tensorflow (from versions: 0.0.1.dev4, 0.0.1.dev5) ERROR: No matching distribution found for nvidia-tensorflow · Issue #38 · NVIDIA/tensorflow](https://github.com/NVIDIA/tensorflow/issues/38) 

```

python -m pip install --upgrade pip

pip install nvidia-tensorflow

pip install nvidia-pyindex

pip3 install tensorrt==8.5.2.2

```