# Kubernetes Monitoring 구축  

## Helm 클라이언트 설치

시작에 앞서 Helm 클라이언트를 설치한다.
  
> curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash

## Prometheus Operator용 네임스페이스 생성

kubectl로 네임스페이스를 생성한다.

> kubectl create ns monitor

- 저장소 추가
> helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

- 차트 목록 업데이트
> helm repo update

## Prometheus Operator 설치

- prometheus-grafana.yaml 파일을 생성
> vi prometheus-grafana.yaml

> yaml 내용  
grafana:  
  service:  
    type: LoadBalancer

- 사용자화 파일을 이용해서 prometheus를 설치한다.
> helm install prom prometheus-community/kube-prometheus-stack -f prometheus-grafana.yaml -n monitor

- 파드 및 관련 리소스가 제대로 생성되었는지 확인

> kubectl get all -n monitor

![](https://user-images.githubusercontent.com/86943510/139805750-0bfbd610-54d5-4321-8f71-ed7fd3f11631.png)


# Grafana 대시보드 확인
- 쿠버네티스 클러스터의 노드 IP와 monitor-grafana 서비스의 포트로 접속
http://192.168.100.11:31642/ (생성된 사람마다 숫자가 다르니 kubectl get all -n monitor 에서 필히 확인) 로 들어가면 그라파나 접속 창이 뜨고, 거기에 관리자 계정: admin 패스워드: prom-operator 를 입력해 들어가면 그라파나 페이지가 뜬다.
- 그라파나 페이지에서 네모 4개가 정사각형으로 붙어있는 탭을 누르면 대시보드 탭이 뜨는데 그곳에서 manage를 선택, Kubernetes / Compute Resources / Cluster 로 간다.

## Grafana 대시보드 추가
- https://grafana.com/grafana/dashboards 접속하여 원하는 대시보드의 ID 확인 -> 13770 (다른 대시보드가 필요하다면 다른 것을 사용해도 좋다.)
- Grafana -> create -> import -> 13770 입력 후 load -> data source - prometheus 선택한 뒤 import하면 완료된다.

![](https://user-images.githubusercontent.com/86943510/139808022-fcb4d6fd-7007-4cdf-ad43-f37792e1a3a6.png)

대시보드에 각종 정보들이 뜨는 것을 확인할 수 있다.