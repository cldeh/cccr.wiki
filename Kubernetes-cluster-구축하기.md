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



## kubeadm, kubelet, kubectl 설치하기

https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

설치 전에 VM환경이 설치하기에 맞는 환경인지 검토한다.

- 호환되는 Linux 호스트. Kubernetes 프로젝트는 Debian 및 Red Hat 기반 Linux 배포판과 패키지 관리자가 없는 배포판에 대한 일반 지침을 제공.

- 컴퓨터당 2GB 이상의 RAM(이보다 적으면 앱을 위한 공간이 거의 남지 않음)

- 2 CPU 이상.

- 클러스터의 모든 시스템 간의 전체 네트워크 연결(공용 또는 사설 네트워크 가능).

- 모든 노드에 대한 고유한 호스트 이름, MAC 주소 및 product_uuid.

참조 (https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#verify-mac-address)

- 특정 포트가 컴퓨터에서 열려 있어야 한다.

참조 (https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#check-required-ports)

- 스왑 비활성화 유무 확인. 제대로 kubelet을 작동하기 위해서는 반드시 스왑을 사용하지 않도록 설정.

위 내용들 중 가장 중요한 것은 마지막의 swap 비활성화에 대한 것이다. Swap 기능은 본래 가용된 메모리보다 더 큰 메모리 할당을 가능하도록 하기 위함인데, 쿠버네티스의 철학은 주어진 인스턴스의 자원을 100% 가깝게 사용하는 것이 목표이기 때문에 이에 부합되지 않는다. 따라서 성능을 제대로 사용하기 위해서 Swap 기능을 비활성화 해야 한다.


### Swap disabled

> swapoff -a  
sed -i '/swap/s/^/#/' /etc/fstab  

### Letting iptables see bridged traffic

> cat <<EOF > /etc/sysctl.d/k8s.conf  
net.bridge.bridge-nf-call-ip6tables = 1  
net.bridge.bridge-nf-call-iptables = 1  
EOF  

### Disable firewall

> systemctl stop firewalld  
systemctl disable firewalld  

### Set SELinux in permissive mode

> setenforce 0  
sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

### Update the apt package index and install packages needed to use the Kubernetes apt repository

> sudo apt-get update  
sudo apt-get install -y apt-transport-https ca-certificates curl

### Download the Google Cloud public signing key

> sudo curl -fsSLo /usr/share/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg

- Vagrant를 사용해서 만들었을 때는 컨트롤노드만 처음부터 하고, 나머지는 여기부터 해도 되었지만, 노드를 따로따로 하나하나 만들었다면 모두 처음부터 해주어야 설치가 정상적으로 이루어졌다.

### Add the Kubernetes apt repository

> echo "deb [signed-by=/usr/share/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

### Update apt package index, install kubelet, kubeadm and kubectl, and pin their version

> sudo apt-get update  
sudo apt-get install -y kubelet kubeadm kubectl  (설치 명령어)  
sudo apt-mark hold kubelet kubeadm kubectl  (버전 고정)

- 설치할 때 kubelet, kubeadm, kubectl 옆에 =를 붙이고 원하는 버전을 쓰면 해당 버전으로 설치된다.

- 최신 버전 확인
> apt info kubelet kubeadm kubectl
- 설치 가능한 버전 확인
> apt-cache madison kubeadm
- 설치한 버전 확인
> kubelet --version  
kubeadm version  
kubectl version

