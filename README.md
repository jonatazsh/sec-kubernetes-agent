# sec-kubernetes-agent

Agente de segurança em tempo de execução desenvolvido em Rust, implantado como DaemonSet em um cluster Kubernetes (Minikube).

O agente monitora processos, filesystem e rede, identificando eventos suspeitos por pod/container em tempo real. As regras de detecção são configuráveis via ConfigMap sem necessidade de rebuild da imagem.

---

## Arquitetura

```
┌─────────────────────────────────────────────────────────────────┐
│                    Minikube — namespace: kube-agente             │
│                                                                  │
│  ┌───────────────┐   ┌───────────────┐                          │
│  │ target-server │   │  test-runner  │  ← pods monitorados      │
│  │ (porta 8080)  │   │  (ferramentas │                          │
│  └───────────────┘   │   de teste)   │                          │
│                      └───────────────┘                          │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  kube-agente  (DaemonSet — 1 pod por node)               │   │
│  │                                                          │   │
│  │  ┌─────────────────────────────────────────────────┐    │   │
│  │  │  collectors          enricher      rules         │    │   │
│  │  │  ┌─────────────┐    ┌──────────┐  ┌──────────┐  │    │   │
│  │  │  │ProcCollector│───▶│Container │  │RulesEngine│  │    │   │
│  │  │  │/proc 500ms  │    │Resolver  │  │rules.toml │  │    │   │
│  │  │  ├─────────────┤    │/cgroup → │  │(ConfigMap)│  │    │   │
│  │  │  │FsCollector  │───▶│container │  │hot-reload │  │    │   │
│  │  │  │inotify /etc │    │_id →     │  │30s        │  │    │   │
│  │  │  ├─────────────┤    │API k8s → │  └──────────┘  │    │   │
│  │  │  │NetCollector │───▶│pod_name  │                 │    │   │
│  │  │  │/net/tcp 10s │    └──────────┘                 │    │   │
│  │  │  └─────────────┘                                 │    │   │
│  │  └─────────────────────────────────────────────────┘    │   │
│  │                                                          │   │
│  │  reporters:                                              │   │
│  │  stdout (kubectl logs) + arquivo (/alerts/alerts.jsonl)  │   │
│  └──────────────────────────────────────┬───────────────────┘   │
│                                         │ hostPath volume        │
│                           ┌─────────────▼─────────────────────┐ │
│                           │  dashboard  (Deployment)           │ │
│                           │  Python SSE → navegador            │ │
│                           │  http://localhost:30500            │ │
│                           └───────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## Estrutura do projeto

```
kube-agente/
├── start-lab.sh
├── stop-lab.sh
├── destroy-lab.sh
│
├── agent/
│   ├── Cargo.toml
│   ├── Dockerfile
│   └── src/
│       ├── main.rs
│       ├── collectors/
│       │   ├── proc.rs         # Varre /host/proc a cada 500ms
│       │   ├── fs.rs           # inotify em /proc/<pid>/root/etc de cada container
│       │   └── net.rs          # Lê /proc/<pid>/net/tcp por namespace de rede
│       ├── detectors/
│       │   └── rules.rs        # RulesEngine: carrega rules.toml, hot-reload a cada 30s
│       ├── enricher/
│       │   └── container.rs    # PID → cgroup → container_id → API k8s → pod_name
│       └── reporters/
│           ├── alert.rs        # Struct Alert com PodContext
│           ├── stdout.rs       # kubectl logs
│           └── file.rs         # /alerts/alerts.jsonl (dashboard)
│
├── target-server/              # Pod simulando servidor de aplicação
│   ├── Dockerfile
│   └── target-pod.yaml
│
├── test-runner/                # Pod de testes com ferramentas de ataque
│   ├── Dockerfile              # nmap, nc, socat, curl, wget, python3
│   └── test-runner-pod.yaml
│
└── monitor/
    ├── agent-rbac.yaml              # ServiceAccount + ClusterRole
    ├── agent-rules-configmap.yaml   # Regras de detecção (editável em runtime)
    ├── agent-daemonset.yaml         # DaemonSet com volumes do host e ConfigMap
    └── dashboard-deployment.yaml    # Deployment + NodePort :30500
```

---

## Pré-requisitos

- `minikube` >= 1.32
- `kubectl`
- `docker`
- `rust` >= 1.77 (apenas para desenvolvimento local)

---

## Como usar

```bash
chmod +x start-lab.sh stop-lab.sh destroy-lab.sh

# Subir todo o ambiente
./start-lab.sh

# Acessar o dashboard
minikube service kube-agente-dashboard-svc -n kube-agente
# ou:
http://$(minikube ip -p kube-agente):30500

# Logs brutos do agente
kubectl logs -l app=kube-agente -n kube-agente -f

# Shell de teste
kubectl exec -it test-runner -n kube-agente -- bash

# Parar sem destruir o cluster
./stop-lab.sh

# Destruir tudo
./destroy-lab.sh
```

---

## Testes

```bash
kubectl exec -it test-runner -n kube-agente -- bash
```

| Teste | Comando | Regra esperada |
|-------|---------|----------------|
| Scanner de rede | `nmap -sn 10.0.0.1` | `suspicious_process` |
| Netcat | `nc -zv 8.8.8.8 443` | `suspicious_process` |
| Escrita em /etc | `echo "x" >> /etc/teste.txt` | `write_below_etc` |
| Shell reversa | `bash -c 'echo x > /dev/tcp/8.8.8.8/4444'` | `suspicious_cmdline` |
| Porta suspeita | `nc -zv 8.8.8.8 4444` | `suspicious_outbound_port` |

---

## Configurando regras sem rebuild

As regras ficam no ConfigMap `kube-agente-rules` e são recarregadas automaticamente pelo agente a cada 30 segundos — sem necessidade de rebuild da imagem ou restart do pod.

```bash
# Editar regras em tempo real
kubectl edit configmap kube-agente-rules -n kube-agente
```

Exemplo — adicionar `masscan` e uma nova porta suspeita:

```toml
suspicious_processes = ["nmap", "masscan", "meu-novo-processo"]
suspicious_remote_ports = [4444, 1337, 31337, 9001, 6666]
```

Após salvar, o agente recarrega as regras automaticamente. Não é necessário restartar o pod.

---

## Formato do alerta (JSON)

```json
{
  "source": "proc",
  "severity": "WARNING",
  "rule": "suspicious_process",
  "message": "[kube-agente/test-runner] Processo suspeito detectado: 'nmap'",
  "pod": {
    "pod_name":       "test-runner",
    "pod_namespace":  "kube-agente",
    "container_name": "test-runner",
    "container_id":   "containerd://abc123def456...",
    "node_name":      "kube-agente"
  },
  "details": {
    "pid":     1234,
    "comm":    "nmap",
    "exe":     "/usr/bin/nmap",
    "cmdline": "nmap -sn 10.0.0.1"
  },
  "timestamp": "2025-04-18T14:32:01.042Z"
}
```

---

## Roadmap

- [x] Collectors: processo, filesystem, rede
- [x] Detecção por nome de processo, cmdline e porta
- [x] Enriquecimento com contexto de pod/container/namespace via cgroup + API k8s
- [x] Regras configuráveis via ConfigMap com hot-reload (30s)
- [x] Reporter stdout (kubectl logs)
- [x] Reporter arquivo (dashboard)
- [x] Dashboard web com SSE em tempo real
- [ ] Migrar chamada à API k8s de `curl` para `kube-rs`
- [ ] Integração com eBPF via `aya-rs`
- [ ] Publicação da imagem no Docker Hub / GHCR
# sec-kubernetes-agent
