---
title: Pods et modèles de pod
description: Aborde le formatage des sections Pod et des modèles de pod (PodTemplate) dans les manifestes de chart.
sidebar_position: 6
default_lang_commit: 243c2d6ac95078256a4b2b56013aae454e67202a
---

Cette partie du guide des bonnes pratiques aborde le formatage des sections Pod et
des modèles de pod (PodTemplate) dans les manifestes de chart.

Les ressources suivantes utilisent des modèles de pod (liste non exhaustive) :

- Deployment
- ReplicationController
- ReplicaSet
- DaemonSet
- StatefulSet

## Images {#images}

Une image de conteneur doit utiliser un tag fixe ou le SHA de l'image. Elle ne doit
pas utiliser les tags `latest`, `head`, `canary` ni d'autres tags conçus pour être
« flottants ».

Les images _peuvent_ être définies dans le fichier `values.yaml` pour faciliter le
remplacement des images.

```yaml
image: {{ .Values.redisImage | quote }}
```

Une image et un tag _peuvent_ être définis dans `values.yaml` sous la forme de deux
champs distincts :

```yaml
image: "{{ .Values.redisImage }}:{{ .Values.redisTag }}"
```

## ImagePullPolicy {#imagepullpolicy}

`helm create` définit par défaut `imagePullPolicy` sur `IfNotPresent` en ajoutant
ce qui suit dans votre `deployment.yaml` :

```yaml
imagePullPolicy: {{ .Values.image.pullPolicy }}
```

Et dans `values.yaml` :

```yaml
image:
  pullPolicy: IfNotPresent
```

De même, Kubernetes définit par défaut `imagePullPolicy` sur `IfNotPresent` s'il
n'est pas défini du tout. Si vous souhaitez une valeur autre que `IfNotPresent`,
remplacez simplement la valeur dans `values.yaml` par celle que vous souhaitez.

## Les modèles de pod doivent déclarer des sélecteurs {#podtemplates-should-declare-selectors}

Toutes les sections de modèle de pod (PodTemplate) doivent spécifier un
sélecteur. Par exemple :

```yaml
selector:
  matchLabels:
      app.kubernetes.io/name: MyName
template:
  metadata:
    labels:
      app.kubernetes.io/name: MyName
```

C'est une bonne pratique, car elle rend explicite la relation entre l'ensemble et
le pod.

Mais cela est encore plus important pour les ensembles comme les déploiements.
Sans sélecteur, _l'ensemble complet_ des labels est utilisé pour sélectionner les
pods correspondants, et cela cessera de fonctionner si vous utilisez des labels
qui changent, comme la version ou la date de publication.
