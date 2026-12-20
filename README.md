# kubernetes-lab

Laboratório de Kubernetes com dois caminhos para subir um cluster local: **kind**, em contêineres, e **Vagrant/VirtualBox**, em máquinas virtuais.

## Cluster com kind

Um control-plane e dois workers. O control-plane leva o rótulo `ingress-ready=true` e publica as portas 80, 443 e 8080 no host, pronto para receber um Ingress Controller.

Pré-requisitos: Docker, [kind](https://kind.sigs.k8s.io/) e `kubectl`.

```bash
kind create cluster --name lab --config cluster-kind/config.yaml
kubectl get nodes
```

Para remover:

```bash
kind delete cluster --name lab
```

## VMs com Vagrant

Três máquinas Ubuntu 22.04 numa rede privada, base para montar um cluster à mão com `kubeadm`:

| VM | IP | CPU | Memória |
|---|---|---|---|
| `master-1` | 172.89.0.11 | 2 | 2 GB |
| `worker-1` | 172.89.0.21 | 1 | 2 GB |
| `worker-2` | 172.89.0.22 | 1 | 2 GB |

Pré-requisitos: Vagrant, VirtualBox e um par de chaves em `~/.ssh/id_rsa` — a chave pública é copiada para as VMs.

```bash
vagrant up
vagrant ssh master-1
```

O `Vagrantfile` só cria as máquinas; a instalação do Kubernetes nelas é feita manualmente.

## Licença

[MIT](LICENSE)
