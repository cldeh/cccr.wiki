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

https://kubernetes.io/releases/version-skew-policy/

