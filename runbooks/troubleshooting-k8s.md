# Runbook: Triagem e Diagnóstico de Incidentes em Kubernetes

Procedimento de primeira triagem para identificar causa provável, coletar evidências e escolher uma mitigação segura. Execute os exemplos no namespace `ops-lab` de um cluster de laboratório. Registre saídas reais; mensagens e estados podem variar entre clusters.

## 1. Fluxo padrão de triagem

1. Verifique contexto e saúde geral: `kubectl config current-context` e `kubectl get nodes -o wide`.
2. Liste pods, nós e IPs: `kubectl get pods -n ops-lab -o wide`.
3. Inspecione estado, eventos e condições: `kubectl describe pod <pod> -n ops-lab`.
4. Colete logs atuais; se houve reinício, consulte a execução anterior: `kubectl logs <pod> -n ops-lab --previous`.
5. Compare configuração declarada e recursos: `kubectl get pod <pod> -n ops-lab -o yaml` e, quando disponível, `kubectl top pod -n ops-lab`.
6. Registre horário, namespace, pod, evento/mensagem, impacto, hipótese, ação e resultado. Não inclua valores de Secrets ou credenciais em evidências.

Comandos úteis para acompanhar: `kubectl get events -n ops-lab --sort-by=.lastTimestamp`, `kubectl get deploy,svc,endpoints -n ops-lab`.

## 2. Cenários diagnosticados

### A. `CrashLoopBackOff` — `pod-crashloop`

**Sintoma:** o processo termina repetidamente; o kubelet reinicia o container e aplica backoff.

**Coleta:**

```bash
kubectl get pod pod-crashloop -n ops-lab -o wide
kubectl describe pod pod-crashloop -n ops-lab
kubectl logs pod-crashloop -n ops-lab
kubectl logs pod-crashloop -n ops-lab --previous
```

**Esperado neste laboratório:** o log inclui `ERRO FATAL: Falha ao carregar configuracao`; após reinício, `describe` pode mostrar `Waiting: CrashLoopBackOff` e estado anterior terminado com código 1. O primeiro `get` pode mostrar `Error` antes de os reinícios acumularem.

**Causa provável:** o comando do exemplo imprime erro e encerra com código 1. Em serviço real, verifique entrypoint, configuração, variáveis e dependências. **Ação:** valide ConfigMaps/Secrets sem expor conteúdo, corrija a causa e acompanhe rollout/restarts. Não trate aumento de réplicas como correção para processo que falha na inicialização.

### B. `OOMKilled` — `pod-oomkilled`

**Sintoma:** o processo excede o limite de memória do container e é encerrado; código 137 é comum.

**Coleta:**

```bash
kubectl describe pod pod-oomkilled -n ops-lab
kubectl get pod pod-oomkilled -n ops-lab -o jsonpath='{.status.containerStatuses[*].lastState.terminated.reason}{"\n"}'
kubectl logs pod-oomkilled -n ops-lab --previous
kubectl top pod pod-oomkilled -n ops-lab
```

**Esperado neste laboratório:** o processo stress tenta alocar 100M sob limite de 32Mi, então o último estado tende a reportar `OOMKilled`. Imagem/arquitetura e ambiente podem afetar a reprodução; `kubectl top` requer Metrics Server e pode não estar instalado.

**Causa provável:** consumo acima de `resources.limits.memory`. **Ação:** compare uso e limite, investigue crescimento anormal/leak e ajuste requests/limits com base em métricas e capacidade do nó. Aumentar limite sem verificar capacidade pode deslocar o incidente.

### C. `Pending` — `pod-pending`

**Sintoma:** pod ainda não foi agendado para um nó.

**Coleta:**

```bash
kubectl get pod pod-pending -n ops-lab -o wide
kubectl describe pod pod-pending -n ops-lab
kubectl get events -n ops-lab --sort-by=.lastTimestamp
kubectl get nodes
```

**Esperado neste laboratório:** request de 64 CPUs e 128Gi é intencionalmente muito maior que a capacidade usual de um nó local. O scheduler deve registrar falta de recursos, mas texto e contagem de nós variam; não copie uma mensagem de evento como evidência se ela não apareceu no seu cluster.

**Causa provável:** requests não cabem na capacidade alocável, ou há restrições de scheduling. **Ação:** confira requests, capacidade/alocação dos nós, taints, tolerations, affinity e quotas antes de alterar recursos ou escalar nós.

## 3. Aplicação saudável e Service

```bash
kubectl get deployments,pods -n ops-lab
kubectl get svc,endpoints -n ops-lab
kubectl describe svc web-app-service -n ops-lab
kubectl port-forward svc/web-app-service 8080:80 -n ops-lab
```

Em outro terminal, teste com `curl -I http://127.0.0.1:8080`. Se os endpoints estiverem vazios, confira se os labels do Service correspondem aos labels dos pods e se os pods estão Ready.

## 4. Comandos Linux e rede para primeira triagem

Execute no host/contêiner apropriado; ferramentas disponíveis variam por imagem e distribuição.

| Objetivo | Comando | O que observar |
|---|---|---|
| Processos e consumo | `ps aux`, `top`, `free -h` | Processo em falha, pressão de memória |
| Espaço e filesystem | `df -h`, `du -sh <diretorio>` | Volume cheio e diretórios grandes |
| Interfaces/rotas | `ip addr`, `ip route` | Endereço e rota padrão |
| DNS | `getent hosts <nome>` | Resolução do nome |
| Conectividade TCP | `curl -v http://<host>:<porta>/`, `nc -vz <host> <porta>` | Resolução, conexão e timeout |
| Sockets | `ss -tulpn` | Portas em escuta |
| Resposta HTTP | `curl -I http://<host>:<porta>/` | Código e cabeçalhos HTTP |

Dentro de um container mínimo, `curl`, `nc`, `ip` ou `ss` podem não existir. Prefira um pod de diagnóstico aprovado no ambiente em vez de instalar ferramentas diretamente em workloads de produção.

## 5. Registro e encerramento

Anote evidências reais com horário, impacto, hipótese e resultado da mitigação. Confirme recuperação com `kubectl get pods,svc,endpoints -n ops-lab` e logs/eventos. Após o exercício, remova os manifests de falha e os recursos do laboratório conforme o README.
