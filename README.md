# Helm Chart Central — Infrapilot

Este repositório contém o template Helm centralizado utilizado para deploys padronizados de aplicações no Kubernetes, especialmente para o ecossistema Infrapilot.

## Visão Geral

Este chart foi desenvolvido para facilitar e padronizar o deploy de aplicações, serviços e middlewares, integrando com ArgoCD e suportando múltiplos ambientes (dev, hom, qa, prod). Ele cobre recursos essenciais como Deployments, Services, Ingress, ConfigMaps, Secrets, CronJobs, Jobs, PVCs, PVs, StatefulSets, HPA, além de middlewares como Traefik.

## Estrutura do Repositório

```
charts/
  Chart.yaml           # Metadados do chart
  values.yaml          # Valores padrão e exemplos
  argocd/
    application.yaml   # Exemplo de Application ArgoCD
    applicationset.yaml# Exemplo de ApplicationSet ArgoCD
  templates/
    _helpers.tpl       # Funções e labels comuns
    deployment.yaml    # Template de Deployment
    service.yaml       # Template de Service
    ingress.yaml       # Template de Ingress
    ...                # Outros recursos Kubernetes
    middlewares/
      traefik-basic-auth.yaml # Exemplo de Middleware Traefik
```

## Como Usar

1. **Clone o repositório:**
   ```sh
   git clone <repo-url>
   cd charts
   ```
2. **Edite o `values.yaml`** conforme sua aplicação e ambiente.
3. **Instale ou atualize o chart:**
   ```sh
   helm upgrade --install <nome-release> . -n <namespace> -f values.yaml
   ```

## Parâmetros Principais (`values.yaml`)

- `global.ambiente`: Ambiente de destino (`dev`, `hom`, `qa`, `prod`)
- `global.namespace`: Namespace Kubernetes
- `fullnameOverride`: Nome completo do recurso
- `deployment.enable`: Ativa o deployment
- `deployment.replicas`: Número de réplicas
- `deployment.containers`: Configuração dos containers (imagem, portas, recursos, envs)
- `services`: Definição de múltiplos serviços
- `ingress`: Configuração de ingress (hosts, paths, TLS)
- `middlewares`: Middlewares Traefik (ex: basic-auth)

> Consulte o arquivo `values.yaml` para todos os parâmetros e exemplos detalhados.

## Integração com ArgoCD

Exemplo de Application:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: iplt{001-999}-nome-app-{dev,hom,qa,prod}
  namespace: argocd
spec:
  project: devops
  source:
    repoURL: <repo-url>
    targetRevision: HEAD
    path: charts/{dev,hom,qa,prod}
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: <namespace>
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Exemplo de ApplicationSet:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: iplt{001-999}-nome-app
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - name: iplt{001-999}-nome-app
            path: charts/{dev,hom,qa,prod}
            namespace: <namespace>
            projeto: nome-projeto
            produto: nome-produto
            ambiente: {dev,hom,qa,prod}
  template:
    metadata:
      name: '{{name}}-{{ambiente}}'
      labels:
        projeto: '{{projeto}}'
        produto: '{{produto}}'
        ambiente: '{{ambiente}}'
    spec:
      project: nome-project
      source:
        repoURL: <repo-url>
        targetRevision: HEAD
        path: '{{path}}'
        helm:
          valueFiles:
            - values.yaml
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{namespace}}'
      syncPolicy:
        automated:
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
```

## Templates Disponíveis
- **Deployment**: Deploy de aplicações
- **Service**: Exposição de serviços
- **Ingress**: Regras de entrada HTTP/HTTPS
- **ConfigMap/Secret**: Configurações e segredos
- **CronJob/Job**: Tarefas agendadas e pontuais
- **PVC/PV**: Volumes persistentes
- **StatefulSet**: Aplicações com estado
- **HPA**: Autoescalonamento
- **Middlewares Traefik**: Exemplo de basic-auth

## Convenções de Nomenclatura
- `iplt{001-999}-nome-app-{dev,hom,qa,prod}` para releases e recursos
- Labels e anotações padronizadas para rastreabilidade

## Manutenção
- **Equipe DevOps Inovvati**
- Email: infraestrutura@inovvati.com.br
- [Intranet Inovvati](https://dns.inovvati.corp)

## Fontes e Referências
- [Documentação Helm](https://helm.sh/docs/)
- [ArgoCD](https://argo-cd.readthedocs.io/)
- [Kubernetes](https://kubernetes.io/)

---

> Este chart é mantido para uso interno da Infrapilot/Inovvati.
