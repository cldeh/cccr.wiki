# Node에 Kubernetes cluster 구축하기

## Docker 설치하기

Kubernetes를 설치하기 위해서는 먼저 Docker를 설치해야 한다.

https://docs.docker.com/engine/install/ubuntu/

페이지를 참조하여 Docker의 설치를 진행한다.

> sudo apt-get update

> sudo apt-get install -y \  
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

- kubeadm : kubernetes cluster를 구축하기 위해 사용하는 툴.  
- kubelet : cluster의 모든 머신에서 실행되며 Pod 및 컨테이너 시작 등의 작업을 수행하는 구성 요소.  
- kubectl : cluster와 통신하는 커맨드라인 인터페이스 유틸.  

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

위 내용들 중 가장 중요한 것은 마지막의 스왑 비활성화에 대한 것이다. 스왑 기능은 본래 가용된 메모리보다 더 큰 메모리 할당을 가능하도록 하기 위함인데, 쿠버네티스의 철학은 주어진 인스턴스의 자원을 100% 가깝게 사용하는 것이 목표이기 때문이라 이에 부합되지 않는다. 따라서 성능을 제대로 사용하기 위해서 스왑 기능을 비활성화 해야 한다.


### Swap disabled

> swapoff -a  
sed -i '/swap/s/^/#/' /etc/fstab  

### Letting iptables see bridged traffic

> cat <<EOF > /etc/sysctl.d/k8s.conf\  
net.bridge.bridge-nf-call-ip6tables = 1\  
net.bridge.bridge-nf-call-iptables = 1\  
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

## Master 컴포넌트 구성 및 네트워크 환경구성

> sudo kubeadm config images pull  
> sudo kubeadm init --control-plane-endpoint ( ) --pod-network-cidr 192.168.0.0/16 --apiserver-advertise-address ( )
- ip를 확인하고 명령어의 괄호를 지우고 그 자리에 ip를 써 넣도록 한다.

### kubeadm init 명령실행시 master에 kubernetes 컴포넌트들이 생성된다. 출력 결과에서 위의 내용중 mkdir, cp, chown 명령을 kubernetes 관리자 계정(컨트롤노드)에서 실행한다.

> mkdir -p $HOME/.kube  
> sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config  
> sudo chown $(id -u):$(id -g) $HOME/.kube/config

### kubeadm init 명령 실행 결과 나오는 kubeadm join <토큰> 은 worker node가 master에 연결될 때 필요하므로 별도로 저장해두거나 메모해두도록 한다

- 토큰은 kubeadm join 으로 시작되는 부분부터 찾으면 쉽게 찾을 수 있다. 또, 토큰은 생성 후, 24시간이 지나면 만료가 되므로 같은 명령어를 실행하여 새 토큰을 생성해야 한다.

- kubeadm init 이 오류가 날 경우

> mkdir /etc/docker  
> cat <<EOF | sudo tee /etc/docker/daemon.json  
{  
  "exec-opts": ["native.cgroupdriver=systemd"],  
  "log-driver": "json-file",  
  "log-opts": {  
    "max-size": "100m"    
   },  
  "storage-driver": "overlay2"  
}  
EOF

위 명령어를 입력하고 kubeadm을 리셋하고 재부팅한 후 다시 init을 실행한다.
> kubeadm reset  
sudo reboot


### Installing a Pod network add-on

- 세팅할 클러스터에서 Pod가 서로 통신할 수 있도록 Pod 네트워크 애드온을 설치해야한다.

 kubeadm을 통해 만들어진 클러스터는 CNI(Container Network Interface) 기반의 애드온을 요구하는데, 기본적으로 kubernetes에서 제공되는 kubenet이라는 네트워크 플러그인은 kubeadm을 통해 만들어진 클러스터에 맞지 않는다.

 때문에 CNI기반의 Pod network add-on 중 하나인 Calico를 설치하도록 한다. 다른 CNI 기반의 Pod network add-on가 있다면 그것을 사용해도 된다.

https://docs.projectcalico.org/getting-started/kubernetes/self-managed-onprem/onpremises

> curl https://docs.projectcalico.org/manifests/calico.yaml -O  
kubectl apply -f calico.yaml

## Worker Node 구성

컨트롤 노드(마스터)의 kubeadm init 명령 실행시 출력된 토큰을 가지고 복제된 노드들을 연결

> sudo kubeadm join 명령어 뒤에 토큰을 붙여넣기한다.  

> kubectl get nodes
- 위 명령어를 입력하면 노드의 NAME, STATUS, ROLES, AGE, VERSION가 보여질 것이다. 각 순서대로 노드의 이름, 현재 노드의 상태, 노드의 역할, 노드가 생성된 후 경과시간, 노드의 버전을 나타낸다.  
 kubectl 명령어를 입력하고 앞서 연결한 노드들이 제대로 연결되어있다면, STATUS에 Ready가 나온다면 구축이 완료된 것이다. 혹여 NotReady 가 나올 경우 잠시 기다려보고 시간이 꽤 지났음에도 Ready로 바뀌지 않는다면 재연결을 시도해보도록 하자.

### kubeadm cluster upgrade

control node에서 실행할 경우
- 버전 확인
> sudo apt-cache madison kubeadm | grep 1.18

- kubeadm upgrade
> sudo apt install -y --allow-change-held-packages kubeadm=1.18.19-00  
sudo kubeadm version  
sudo kubeadm upgrade plan  
sudo kubeadm upgrade apply v1.18.19  

- kubelet, kubectl upgrade
> sudo apt install -y --allow-change-held-packages kubectl=1.18.19-00 kubelet=1.18.19-00  
sudo systemctl daemon-reload  
sudo systemctl restart kubelet  

worker node에서 실행할 경우

- kubeadm upgrade
> sudo apt install -y --allow-change-held-packages kubeadm=1.18.19-00  
sudo kubeadm version  
sudo kubeadm upgrade node  

2)kubelet, kubectl upgrade
> sudo apt install -y --allow-change-held-packages kubectl=1.18.19-00 kubelet=1.18.19-00  
sudo systemctl daemon-reload  
sudo systemctl restart kubelet  

### Worker Node 삭제 및 추가

worker node 제거

- 삭제할 worker node에서
> sudo -i  
kubeadm reset  
iptables -F && iptables -t nat -F && iptables -t mangle -F && iptables -X  
ipvsadm -C  

- control node로 이동
> kubectl get nodes

삭제 대상인 node가 NotReady가 되어 있으면 다음 명령어를 입력하여 삭제하면 된다.

> kubectl delete nodes '삭제할 노드의 이름'

worker node 추가

- 추가하고자 하는 worker node에서

token 값 확인
> kubeadm token list  

해쉬 값 확인
> openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | openssl dgst -sha256 -hex | sed 's/^.* //'  

token 만료로 token이 없을 때
> kubeadm token create  

token join
kubeadm join <Kubernetes API Server:PORT> --token <Token 값> --discovery-token-ca-cert-hash sha256:**<Hash 값>**

- control node에서 확인
> kubectl get nodes

추가하려는 노드가 NAME 목록에 있고 STATUS에 Ready가 떴다면 추가된 것.
