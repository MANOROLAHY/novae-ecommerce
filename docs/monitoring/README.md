# NOVAÉ — Documentation du monitoring Kubernetes

## 1. Présentation

Le projet NOVAÉ utilise une infrastructure de monitoring basée sur Prometheus, Alertmanager et Grafana.

L'objectif est de surveiller l'état du cluster Kubernetes, détecter les anomalies et transmettre les alertes importantes sur Telegram.

Le monitoring est déployé dans le namespace Kubernetes `monitoring`.

## 2. Architecture technique

Les composants principaux sont :

| Composant | Fonction |
|---|---|
| Prometheus | Collecte et stockage des métriques |
| Alertmanager | Gestion, regroupement et routage des alertes |
| Grafana | Visualisation des métriques et tableaux de bord |
| Node Exporter | Collecte des métriques système des nœuds |
| Kube State Metrics | Exposition de l'état des ressources Kubernetes |
| Telegram | Réception des notifications |

### Flux des alertes

1. Prometheus collecte les métriques du cluster.
2. Les règles Prometheus évaluent les conditions d'alerte.
3. Les alertes correspondant au projet NOVAÉ sont transmises à Alertmanager.
4. Alertmanager les route vers le bot Telegram.
5. Les notifications de déclenchement et de résolution sont transmises.

Grafana dispose également de son propre système d'alerting et de notification.

## 3. Environnement Kubernetes

- Cluster : `kind-lab`
- Namespace : `monitoring`
- Prometheus : port local `9090`
- Alertmanager : port local `9093`
- Grafana : port local `13000`
- StorageClass : `standard`

Les ports locaux sont accessibles lorsque les port-forwards correspondants sont actifs.

## 4. Configuration des fichiers

### Prometheus et Alertmanager

Fichier :

`monitoring/prometheus/prometheus-values.yaml`

Il contient notamment :

- Activation d'Alertmanager.
- Configuration du routage Telegram.
- Montage du Secret Kubernetes contenant le token du bot.
- Configuration des ressources et de la persistance.
- Définition des règles d'alertes Prometheus.

### Grafana

Fichier :

`monitoring/grafana/grafana-values.yaml`

Il contient :

- La configuration des ressources.
- La persistance sur PVC.
- Le service Kubernetes.
- La référence au Secret `grafana-admin`.
- La datasource Prometheus.

### Règles d'alertes

Les cinq règles actuellement configurées sont :

| Alerte | Condition | Sévérité |
|---|---|---|
| KubernetesNodeHighCPU | CPU supérieur à 85 % pendant 5 minutes | warning |
| KubernetesNodeHighMemory | Mémoire supérieure à 85 % pendant 5 minutes | warning |
| KubernetesPodNotReady | Pod non prêt pendant 5 minutes | warning |
| KubernetesNodeUnavailable | Nœud non Ready pendant 2 minutes | critical |
| KubernetesPodRestarting | Au moins 3 redémarrages en 15 minutes | warning |

Les règles sont actuellement définies dans `serverFiles.alerting_rules.yml` du fichier Helm Prometheus.

## 5. Sécurité des Secrets

Les identifiants ne doivent jamais être enregistrés directement dans les fichiers de configuration versionnés.

### Token Telegram

- Secret Kubernetes : `novae-telegram-token`
- Namespace : `monitoring`
- Clé : `telegram-bot-token`
- Fichier monté dans Alertmanager : `/etc/alertmanager/secrets/telegram-bot-token`

Alertmanager utilise `bot_token_file` pour lire le token depuis le volume Secret.

### Identifiants Grafana

- Secret Kubernetes : `grafana-admin`
- Namespace : `monitoring`
- Clés : `admin-user` et `admin-password`

Ne jamais versionner les données des Secrets Kubernetes, leurs tokens ou les mots de passe.

## 6. Commandes de diagnostic

### Vérifier les Pods

```bash
kubectl get pods -n monitoring -o wide
```

### Vérifier les services

```bash
kubectl get services -n monitoring
```

### Vérifier les PVC

```bash
kubectl get pvc -n monitoring
```

### Vérifier les règles Prometheus

```bash
curl -s http://localhost:9090/api/v1/rules
```

### Vérifier les Alertmanagers connectés

```bash
curl -s http://localhost:9090/api/v1/alertmanagers
```

### Vérifier l'état d'Alertmanager

```bash
curl -s http://localhost:9093/api/v2/status
```

### Vérifier les alertes actives

```bash
curl -s http://localhost:9093/api/v2/alerts
```

## 7. Accès aux interfaces

Les port-forwards peuvent être lancés dans des terminaux séparés.

### Prometheus

```bash
kubectl port-forward -n monitoring svc/prometheus-server 9090:80
```

Interface : `http://localhost:9090`

### Alertmanager

```bash
kubectl port-forward -n monitoring svc/prometheus-alertmanager 9093:9093
```

Interface : `http://localhost:9093`

### Grafana

```bash
kubectl port-forward -n monitoring svc/grafana 13000:80
```

Interface : `http://localhost:13000`

## 8. Sauvegarde locale

Une copie des configurations a été créée dans :

`~/sauvegardes/novae-monitoring-20261128/`

Elle contient les fichiers de configuration Prometheus, Alertmanager et Grafana.

Cette sauvegarde ne contient pas les données des Secrets Kubernetes ni les données persistantes des PVC.

## 9. Restauration

Avant toute restauration, vérifier le contexte Kubernetes :

```bash
kubectl config current-context
```

Le contexte attendu est :

`kind-lab`

Pour réappliquer la configuration Helm Prometheus après vérification des valeurs :

```bash
helm upgrade prometheus prometheus-community/prometheus \
  --version 30.0.0 \
  --namespace monitoring \
  -f monitoring/prometheus/prometheus-values.yaml
```

Pour Grafana, vérifier d'abord le nom exact de la release et du chart :

```bash
helm list -n monitoring
```

Ne pas réinstaller ou réinitialiser les PVC sans avoir évalué les conséquences sur les données persistantes.

Les Secrets Kubernetes doivent être restaurés séparément à partir d'une source sécurisée.

## 10. Bonnes pratiques

- Ne jamais enregistrer de token ou mot de passe dans Git.
- Ne jamais exécuter `git add .` sans examiner les fichiers concernés.
- Conserver les sauvegardes hors du dépôt Git.
- Vérifier les PVC avant toute opération de restauration.
- Tester les notifications Telegram après une modification du routage.
- Contrôler régulièrement les règles Prometheus.
- Documenter chaque évolution de l'infrastructure.
