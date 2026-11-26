# Kubernetes CloudOps Lab & Troubleshooting Runbooks

Laboratório enxuto de Cloud Operations para praticar objetos Kubernetes, coleta de evidências e triagem de falhas comuns. Os cenários são isolados no namespace `ops-lab`; aplique-os somente em um cluster de laboratório.

## O que este projeto cobre

- `Namespace`, `Pod`, `Deployment` e `Service` do tipo `ClusterIP`.
- Diagnóstico de `CrashLoopBackOff`, `Pending` e `OOMKilled`.
- Comandos `kubectl`, Linux e rede reunidos em um runbook operacional.
- Requests e limits em workloads de exemplo.

## Estrutura

```text
manifests/  Recursos Kubernetes e cenários controlados
runbooks/   Procedimentos de triagem e comandos de operação
```

## Executar no cluster local

Pré-requisitos: Docker e Minikube ou Kind instalados e cluster ativo, além de `kubectl` configurado.

```bash
kubectl apply -f manifests/namespace.yaml
kubectl apply -f manifests/app-saudavel.yaml
kubectl get all -n ops-lab

# Aplicar os cenários individualmente para observar cada comportamento
kubectl apply -f manifests/erro-crashloop.yaml
kubectl apply -f manifests/erro-oomkilled.yaml
kubectl apply -f manifests/erro-pending.yaml
kubectl get pods -n ops-lab -w
```

Consulte [o runbook de troubleshooting](runbooks/troubleshooting-k8s.md) para diagnóstico, evidências, comandos Linux/rede e limpeza. O estado exato e os eventos variam conforme versão e capacidade do cluster; registre a saída real do seu ambiente antes de afirmar um resultado.

## Limpeza

```bash
kubectl delete -f manifests/erro-crashloop.yaml --ignore-not-found
kubectl delete -f manifests/erro-oomkilled.yaml --ignore-not-found
kubectl delete -f manifests/erro-pending.yaml --ignore-not-found
kubectl delete -f manifests/app-saudavel.yaml --ignore-not-found
kubectl delete -f manifests/namespace.yaml --ignore-not-found
```

Os manifests de falha são intencionais e podem consumir recursos ou gerar reinicializações. Use um cluster descartável/local e aplique um cenário por vez.
