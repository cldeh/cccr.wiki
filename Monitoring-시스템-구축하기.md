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


