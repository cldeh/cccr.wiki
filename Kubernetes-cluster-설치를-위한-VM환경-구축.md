# Oracle VM VirtualBox 설치하기
### https://www.virtualbox.org/wiki/Downloads 에서 현재 사용 중인 운영체제에 맞게 다운로드 후 설치. 설치 시 설정은 설치위치만 원하는 곳을 선택하고 나머지는 전부 그대로 진행.

VirtualBox의 설치가 완료되었으면 환경설정에 들어가 네트워크 탭으로 이동.

네트워크 설정에서 새 NAT 네트워크 추가를 하거나 기존에 있는 NatNetwork를 그대로 사용해도 상관없다. 아예 칸이 텅 비어있을 경우는 그냥 바로 새 NAT 네트워크 추가를 한다. 네트워크 이름을 설정하고, 네트워크 CIDR 주소는 10.0.1.0/24, 네트워크 옵션은 'DHCP 지원' 을 체크한다.

### https://releases.ubuntu.com/20.04/ 우분투 OS 설치를 위해 이미지파일을 다운 받는다. 이 때, 자신의 컴퓨터 사양에 맞는 이미지파일이 무엇인지 제대로 확인해야 한다. 이미지파일은 2종류가 있는데 Desktop 이미지와 Server 이미지가 있다. 여기서는 Server 이미지를 다운받도록 하자.

VirtualBox와 우분투 이미지파일의 준비가 끝났으면 노드를 생성해보자.


## 마스터노드(또는 컨트롤노드) 만들기
VirtualBox에서 새로만들기를 눌러 VM을 생성한다.

이름 칸에 Kube-Control을 적는다. 다른 이름을 쓰고싶다면 그렇게 해도 좋다.

VM을 만들 드라이버는 용량이 여유로운 드라이버를 선택하도록 하고, 운영체제는 Linux, Ubuntu를 선택한다.

메모리는 VM을 돌리는 컴퓨터의 메모리를 고려해서 넉넉하게 잡도록 한다. 보통 4GB 정도 잡으면 원활한 환경을 만들 수 있으나 베이스 컴퓨터의 성능이 모자랄 경우 VM이 멈추는 경우가 자주 발생하므로 1~2GB 정도로 잡아도 좋다. 예전에 Vagrant로 할 때 3GB로 잡았는데 가끔 멈추는 경우가 있었다.

이후 '지금 새 가상 하드디스크 만들기'에 체크가 되어있으면 만들기 버튼을 누른다.
하드디스크의 크기는 고정크기, 용량은 20GB 정도로 잡도록 하자. 위에 메모리와 마찬가지로 남은 여유공간을 고려하여 조정이 가능하다.

VM 생성이 완료되면 상세 설정을 해줘야한다.

VM을 선택하고 우클릭이나 옆의 설정버튼을 눌러서 창을 열면 나오는 일반 탭에서 고급으로 들어가 클립보드 공유를 양방향으로 바꿔주고, 네트워크 탭의 adaptor1의 네트워크 어댑터 사용하기 체크박스를 체크해준다. 그리고 다음에 연결됨 을 'NAT'를 'NAT 네트워크'로 바꾸고 위에서 설정한 NAT 네트워크의 이름이 맞는지 확인한다. adaptor2로 넘어가 네트워크 어댑터 사용하기를 마찬가지로 체크해주고, 다음에 연결됨에는 Host-only Adapter를 선택해준다.


## Ubuntu 설치 및 네트워크 설정

설정을 마친 VM을 실행하면 시동 디스크를 선택하라는 창이 나온다. 그 창에서 위에서 다운로드한 Ubuntu ISO이미지 파일을 넣으면 Install이 시작된다.

언어와 키보드 레이아웃은 되도록 영어를 선택하도록 하고, Location 선택에서는 other > Asia > Korea, Republic of 를 찾아서 고른다. 키보드도 영어를 고른다.

NAT Network로 설정해둔 enp0s3를 선택.

호스트 이름과 컴퓨터의 이름 등을 넣는데 개인 컴퓨터가 아니라 노드를 만드는 것이므로 다른 노드와 이름이 겹치지 않도록(이름이 겹칠 시 하나만 찾아지고 나머지를 못 찾는 경우가 있다) 이름을 설정하도록 하고, 각각 비밀번호를 설정해준다.

SSH Setup에서는 OpenSSH server를 선택한다. 이후, 설치를 계속 진행하면 약간의 대기시간 이후 재부팅이 되며, Hostname과 password를 입력하면 터미널에 접속이 되고 설치가 완료되었음을 확인할 수 있다.

Address: 10.0.1.4
subnetmask: 255.255.255.0
Gateway: 10.0.1.1
DNS: 8.8.8.8

설정된 네트워크가 제대로 적용되었는지 확인하기 위해서 터미널을 열어 IP를 확인 후, 정상적으로 적용되었다면 VM을 종료한다.

## VM 복제하기
VirtualBox의 꺼진 상태의 VM을 클릭하고 복제를 눌러 원하는 숫자만큼 노드 갯수를 복제한다. (tip. 클러스터를 구축하는데 오류나 각종 문제로 설치가 안 될 경우를 대비해 백지 상태의 Node를 스냅샷을 찍어두는 것도 좋다.)

복제를 할 때 이름을 Kube-node1 로 바꾼다(임의대로 자신만의 이름을 넣어도 상관없다. 복제의 원본과 중복되지 않도록 생성)

설치 경로는 컨트롤 VM을 저장한 위치에 저장하도록 하고, MAC 주소 정책은 '모든 네트워크 어댑터의 새 MAC 주소 생성'으로, 나머지 체크박스는 전부 해제한 다음, 복제 방식은 완전한 복제로 하여 복제버튼을 누르면 복제가 된다. 노드를 추가하고 싶다면 이름만 바꾸어 똑같은 방식으로 추가 생성하면 되지만, VM을 저장한 드라이버의 용량과 메모리를 고려하여 갯수를 추가한다.

이후 각각 노드를 열어서 내부에서도 호스트이름 등의 각종 이름을 변경해준다.

# Node에 Kubernetes cluster 구축하기

## Docker 설치하기

Kubernetes를 설치하기 위해서는 먼저 Docker를 설치해야 한다.

https://docs.docker.com/engine/install/ubuntu/

페이지를 참조하여 Docker의 설치를 진행한다.

> sudo apt-get update

> sudo apt-get -y install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

apt package index를 업데이트 하고 repository를 이용하기 위해 패키지를 설치.

>  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

Docker의 Official GPG Key를 등록해준다.

> echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

stable repository를 등록해준다. 위 명령어에서 arch=amd64 부분은 만약 arm에서 설치하게 된다면 amd가 아닌 arm으로 바꿔서 입력해야 한다.

> sudo apt-get update

> sudo apt-get install docker-ce docker-ce-cli containerd.io

위 명령어를 입력하면 최신 버전이 설치된다.

> sudo docker run hello-world

Docker 설치가 완료되었는지 확인하기 위해 Hello-world 이미지를 실행시켜본다.

##  kubeadm, kubelet, kubectl 설치하기

https://kubernetes.io/releases/version-skew-policy/



