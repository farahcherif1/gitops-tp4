# TP4 : GitOps, ArgoCD et Observabilité

Déploiement continu en mode **GitOps** avec **ArgoCD** et supervision avec **Prometheus & Grafana**.
Le dépôt Git est l'unique source de vérité (SSOT) : tout ce qui tourne dans le cluster, y compris la stack de monitoring, est décrit ici et réconcilié par ArgoCD.

## 1. Architecture globale

```
                       GitHub : farahcherif1/gitops-tp4
                                     |
                                     v
                          +---------------------+
                          |      root-app       |  bootstrap/root-app.yaml
                          |   path: argocd/     |  (pattern App-of-Apps)
                          +----------+----------+
         +---------------------------+----------------------------+
         v                           v                            v
 +---------------+        +--------------------+        +-------------------+
 |   web-app     |        |  monitoring-stack  |        | monitoring-config |
 | overlays/dev  |        |  Helm chart        |        | path: monitoring/ |
 | ns: web       |        |  kube-prometheus-  |        | ns: monitoring    |
 +-------+-------+        |  stack 94.2.2      |        +---------+---------+
         |                | ns: monitoring     |                  |
         v                +---------+----------+                  v
 Deployment "web"                   v                   ServiceMonitor x3 (ArgoCD)
 - nginx (:80)            Prometheus, Alertmanager,     PodMonitor (web-nginx)
 - nginx-exporter         Grafana, kube-state-metrics   PrometheusRule (3 alertes)
   (:9113 /metrics)
         ^                           |                              |
         +------------ scrape -------+<-----------------------------+
                                     v
                        Dashboard Grafana unifié
```

| Application ArgoCD | Source | Destination | Rôle |
|---|---|---|---|
| `root-app` | `argocd/` | ns `argocd` | App-of-Apps : crée les 3 autres Applications |
| `web-app` | `overlays/dev` (Kustomize) | ns `web` | Application NGINX + exporter |
| `monitoring-stack` | Chart Helm `kube-prometheus-stack` 94.2.2 | ns `monitoring` | Prometheus, Alertmanager, Grafana |
| `monitoring-config` | `monitoring/` | ns `monitoring` | ServiceMonitors, PodMonitor, règles d'alerte |

Toutes les Applications utilisent `automated` avec `prune: true` et `selfHeal: true`.

## 2. Structure du dépôt

```
.
├── argocd/                      # Définitions des Applications ArgoCD
│   ├── application.yaml         #   web-app
│   ├── monitoring-stack.yaml    #   kube-prometheus-stack (Helm)
│   └── monitoring-config.yaml   #   ressources de monitoring
├── bootstrap/
│   └── root-app.yaml            # Point d'entrée (seul fichier appliqué à la main)
├── base/                        # Manifestes Kustomize communs
│   ├── deployment.yaml          #   nginx + nginx-prometheus-exporter
│   ├── service.yaml
│   ├── nginx.conf               #   :80 (site) et :8080 (stub_status)
│   └── kustomization.yaml       #   configMapGenerator nginx-conf
├── overlays/
│   ├── dev/                     # replicas: 2, tag d'image
│   └── prod/                    # (à compléter)
└── monitoring/
    ├── kustomization.yaml
    ├── servicemonitors/         # argocd-metrics, argocd-server-metrics,
    │                            # argocd-repo-server-metrics, web-podmonitor
    └── alerts/gitops-alerts.yaml
```

## 3. Partie A : GitOps et Continuous Deployment

- **Kustomize** : `base/` contient les manifestes communs, `overlays/dev` surcharge le nombre de réplicas (`replicas: 2`) et le tag de l'image.
- **Pull-based** : ArgoCD interroge Git régulièrement et applique les changements, aucun accès externe direct au cluster.
- **Self-healing** : `selfHeal: true` annule toute modification manuelle (ex. `kubectl delete deployment web`).
- **Sync Status vs Health Status** : `Synced` signifie que le cluster correspond à Git ; `Healthy` / `Progressing` / `Degraded` reflète l'état réel des pods. Une image inexistante donne `Synced` + `Degraded` (`ErrImagePull`).
- **Rollback** : onglet *History and Rollback* d'ArgoCD. Un rollback manuel désactive l'Auto-Sync tant que Git n'est pas corrigé ; la correction durable passe par un `git revert`.
- `progressDeadlineSeconds: 30` sur le Deployment permet de détecter rapidement un déploiement bloqué.

## 4. Partie B : Observabilité

### 4.1 Déploiement de la stack

`argocd/monitoring-stack.yaml` déploie `kube-prometheus-stack` (version épinglée) avec les choix suivants :

| Paramètre | Valeur | Raison |
|---|---|---|
| `serviceMonitorSelectorNilUsesHelmValues`, `podMonitorSelectorNilUsesHelmValues`, `ruleSelectorNilUsesHelmValues` | `false` | Prometheus découvre tous les ServiceMonitors, PodMonitors et règles, sans dépendre des labels de la release Helm |
| `retention` | `6h` | Cluster de TP aux ressources limitées |
| Limites mémoire | Prometheus 1Gi, Alertmanager 128Mi, Grafana 384Mi | Maîtriser l'empreinte |
| `nodeExporter`, `kubeEtcd`, `kubeScheduler`, `kubeControllerManager`, `kubeProxy` | désactivés | Non exposés ou inutiles ici, évite des targets en erreur |
| `grafana.sidecar.dashboards` | activé, label `grafana_dashboard` | Chargement du dashboard depuis une ConfigMap |
| `ServerSideApply=true` | activé | Les CRDs du chart sont trop volumineuses pour l'apply classique |

`monitoring-stack` (CRDs et opérateur) est séparé de `monitoring-config` (nos CRs) pour éviter d'appliquer un ServiceMonitor avant que sa CRD n'existe. `monitoring-config` ajoute `SkipDryRunOnMissingResource=true` et une politique de `retry` avec backoff.

### 4.2 Collecte des métriques

**Control plane ArgoCD** (3 ServiceMonitors dans `monitoring/servicemonitors/`, qui ciblent le namespace `argocd`) :

| ServiceMonitor | Service ciblé | Contenu |
|---|---|---|
| `argocd-metrics` | `argocd-metrics` | Application controller (état et sync des apps) |
| `argocd-server-metrics` | `argocd-server-metrics` | API server |
| `argocd-repo-server-metrics` | `argocd-repo-server` | Appels Git |

Métriques clés : `argocd_app_info` (labels `sync_status`, `health_status`), `argocd_app_sync_total`, `argocd_git_request_total`.

**Cluster et application** :
- `kube-state-metrics` et cAdvisor pour l'état des Deployments, le CPU, la mémoire et les redémarrages.
- Sidecar `nginx-prometheus-exporter` qui lit `http://127.0.0.1:8080/stub_status` (second `server` NGINX sur le port 8080, non exposé par le Service) et publie `/metrics` sur le port `9113`.
- `PodMonitor` `web-nginx` (namespace `web`, label `app: web`, port `metrics`).

### 4.3 Dashboard Grafana

Fichier : `monitoring/dashboards/` (export JSON du dashboard). Cinq sections :

```
 [ the GitOps pipeline ]  Sync status | Health status | Apps table
                          Sync history | Git requests | web-app state over time
 [ pods ]                 Desired vs Available vs Unavailable
 [ resources and errors ] CPU/pod | Mémoire/pod | Restarts (10 min) | Image/crash errors
 [ the application ]      NGINX up | Request rate | Active connections
 [ alerts ]               Alerts firing now | Alert states over time
```

### 4.4 Requêtes PromQL

| Panneau | Requête |
|---|---|
| Sync status | `count(argocd_app_info{sync_status="Synced"})` |
| Health status | `count(argocd_app_info{health_status="Healthy"})` |
| Apps table | `argocd_app_info` |
| Sync history | `sum(increase(argocd_app_sync_total[5m])) by (name)` |
| Git requests | `sum(rate(argocd_git_request_total[5m])) by (request_type)` |
| Pods Desired | `kube_deployment_spec_replicas{namespace="web",deployment="web"}` |
| Pods Available | `kube_deployment_status_replicas_available{namespace="web",deployment="web"}` |
| Pods Unavailable | `kube_deployment_status_replicas_unavailable{namespace="web",deployment="web"}` |
| CPU par pod | `sum(rate(container_cpu_usage_seconds_total{namespace="web",container!=""}[5m])) by (pod)` |
| Mémoire par pod | `sum(container_memory_working_set_bytes{namespace="web",container!=""}) by (pod)` |
| Redémarrages | `sum(increase(kube_pod_container_status_restarts_total{namespace="web"}[10m])) by (pod)` |
| Erreurs image / crash | `sum(kube_pod_container_status_waiting_reason{namespace="web",reason=~"ErrImagePull\|ImagePullBackOff\|CrashLoopBackOff"})` |
| NGINX up | `nginx_up` |
| Request rate | `rate(nginx_http_requests_total[5m])` |
| Connexions actives | `nginx_connections_active` |
| Alerts firing now | `count(ALERTS{alertstate="firing"})` |
| Alert states over time | `ALERTS` |

### 4.5 Alerting

Règles dans `monitoring/alerts/gitops-alerts.yaml` (`PrometheusRule`) :

| Alerte | Expression | `for` | Sévérité |
|---|---|---|---|
| `ArgoAppDegraded` | `argocd_app_info{health_status="Degraded"} == 1` | 2m | critical |
| `ArgoAppOutOfSync` | `argocd_app_info{sync_status="OutOfSync"} == 1` | 2m | warning |
| `WebImagePullError` | `kube_pod_container_status_waiting_reason{namespace="web",reason=~"ErrImagePull\|ImagePullBackOff"} == 1` | 1m | critical |

Le champ `for` évite les faux positifs lors d'un `OutOfSync` transitoire pendant une synchronisation normale.

## 5. Déploiement

Prérequis : un cluster Kubernetes, ArgoCD installé dans le namespace `argocd`, et `kubectl` configuré.

```bash
# 1. Amorcer tout le système (App-of-Apps)
kubectl apply -f bootstrap/root-app.yaml

# 2. Suivre la synchronisation
kubectl get applications -n argocd

# 3. Accéder à l'UI ArgoCD
kubectl port-forward svc/argocd-server -n argocd 8080:443

# 4. Accéder à Grafana
kubectl port-forward svc/kube-prometheus-stack-grafana -n monitoring 3000:80

# 5. Accéder à Prometheus
kubectl port-forward svc/kube-prometheus-stack-prometheus -n monitoring 9090:9090
```

## 6. Scénarios de démonstration

| # | Scénario | Action | Résultat attendu |
|---|---|---|---|
| 1 | Déploiement continu | Modifier `replicas` ou le tag dans `overlays/dev`, `git push` | ArgoCD synchronise sans intervention |
| 2 | Drift et self-healing | `kubectl delete deployment web -n web` | Dérive détectée puis ressource recréée |
| 3 | Sync vs Health | Mettre un tag d'image inexistant dans Git | `Synced` mais `Degraded` (`ErrImagePull`) |
| 4 | Historique et rollback | *History and Rollback* dans l'UI | Retour à la révision stable ; l'Auto-Sync est suspendu |
| 5 | Corrélation métriques et alertes | Réinjecter l'image invalide ou monter les réplicas | Courbes Grafana en mouvement, alerte `Pending` puis `Firing`, retour à `Normal` après correction GitOps |

## 7. Recul critique et améliorations

| Constat | Amélioration |
|---|---|
| Mot de passe Grafana en clair dans `monitoring-stack.yaml` | Utiliser Sealed Secrets, External Secrets ou `grafana.admin.existingSecret` |
| `targetRevision: feature/observability` | Fusionner sur `main` et cibler `main` ou des tags |
| `overlays/prod` vide | Compléter l'overlay (réplicas, ressources, tags) et créer son Application |
| Aucun receiver Alertmanager | Configurer Slack, email ou webhook pour notifier les alertes |
| Pas de `requests`/`limits` ni de probes sur les conteneurs NGINX | Ajouter des limites de ressources et des probes liveness/readiness |
| Rétention Prometheus de 6h | Augmenter ou utiliser un stockage distant (Thanos, Mimir) en production |