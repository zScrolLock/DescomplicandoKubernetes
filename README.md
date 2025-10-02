> Jeito bem legal de instalar o Docker
```bash
curl -fsSL https://get.docker.com | bash

```

> Instalar o KIND como ferramenta de Simulação do Cluster K8S Local
```bash
[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.30.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
kind version
```

> Criar arquivo de Configuração YAML para o KIND (Multi Nodes)

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
```

> Pegar os Nodes Criados
> ${RESOURCE} > [namespaces, pods, nodes, service, deployment, replicaset etc...]
```bash
    kubectl get ${RESOURCE}
    kubectl get pods -n kube-system         // -n (alias para Namespace)
    kubectl get pods -n kube-system -o wide // Informações mais detalhadas
    kubectl get pods -A                     // Todos os PODS do Cluster
```

- Definição de Alias e Completion para ajudar e encurtar os commands
```
    source <(kubectl completion bash)
    printf "source '$HOME/.kube/completion.bash.inc'" >> ~/.bash_profile
    source ~/.bash_profile
        
```

> (Dry Run)
```bash
    // -o (Output)
    // dry-run (Fake Command, o Command não será de fato executado)
    kubectl run image-name --image nginx --port 80 --dry-run=client -o yaml > pods.yaml
```