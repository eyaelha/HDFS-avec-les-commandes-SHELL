Aya ELHAFIANI 
# Rapport de l'Exercice de Synthèse 21 : Maîtrise de HDFS

**Module :** Big Data - Atelier Hadoop HDFS
**Objectif :** Vérifier la maîtrise des commandes essentielles de HDFS (création d'arborescence, manipulation de fichiers, analyse des blocs et gestion de la réplication).

---

## 1. Exécution des tâches (Pas à pas)

*Pré-requis : Toutes ces commandes sont exécutées à l'intérieur du conteneur NameNode (`docker compose exec namenode bash`).*

### Étape 1 & 2 : Création de l'arborescence HDFS

Création du dossier principal et des sous-dossiers `raw`, `archive` et `export`.

```bash
hdfs dfs -mkdir -p /exercice/raw /exercice/archive /exercice/export
```

Vérification de la structure créée :

```bash
hdfs dfs -ls -R /exercice
```

**Sortie attendue :**

```
drwxr-xr-x   - root supergroup          0 2026-07-02 10:12 /exercice/archive
drwxr-xr-x   - root supergroup          0 2026-07-02 10:12 /exercice/export
drwxr-xr-x   - root supergroup          0 2026-07-02 10:12 /exercice/raw
```

---

### Étape 3 : Dépôt d'un fichier local dans HDFS

On prépare d'abord un fichier local (ici un exemple de log applicatif), puis on l'envoie dans le dossier `raw/`.

```bash
echo "2026-07-02 10:00:01 INFO  Démarrage du service" > local_app.log
echo "2026-07-02 10:00:05 ERROR Connexion refusée"     >> local_app.log

hdfs dfs -put local_app.log /exercice/raw/
```

Vérification du dépôt :

```bash
hdfs dfs -ls /exercice/raw
```

**Sortie attendue :**

```
-rw-r--r--   3 root supergroup        102 2026-07-02 10:14 /exercice/raw/local_app.log
```

> Le `3` en début de ligne correspond au **facteur de réplication par défaut** du fichier (3 copies du bloc réparties sur les DataNodes).

---

### Étape 4 : Lecture du contenu d'un fichier HDFS

```bash
hdfs dfs -cat /exercice/raw/local_app.log
```

**Sortie attendue :**

```
2026-07-02 10:00:01 INFO  Démarrage du service
2026-07-02 10:00:05 ERROR Connexion refusée
```

On peut aussi n'afficher qu'un extrait avec `-tail` (utile pour les gros fichiers) :

```bash
hdfs dfs -tail /exercice/raw/local_app.log
```

---

### Étape 5 : Copie et déplacement à l'intérieur de HDFS

Copie du fichier vers le dossier `archive/` (le fichier original reste dans `raw/`) :

```bash
hdfs dfs -cp /exercice/raw/local_app.log /exercice/archive/local_app.log
```

Déplacement (renommage) d'une copie vers `export/` :

```bash
hdfs dfs -mv /exercice/archive/local_app.log /exercice/export/app_export.log
```

Vérification globale :

```bash
hdfs dfs -ls -R /exercice
```

**Sortie attendue :**

```
drwxr-xr-x   - root supergroup          0 2026-07-02 10:14 /exercice/archive
drwxr-xr-x   - root supergroup          0 2026-07-02 10:20 /exercice/export
-rw-r--r--   3 root supergroup        102 2026-07-02 10:20 /exercice/export/app_export.log
drwxr-xr-x   - root supergroup          0 2026-07-02 10:12 /exercice/raw
-rw-r--r--   3 root supergroup        102 2026-07-02 10:14 /exercice/raw/local_app.log
```

---

### Étape 6 : Analyse des blocs avec `fsck`

La commande `fsck` (file system check) permet d'inspecter la santé du fichier et la répartition physique de ses blocs sur les DataNodes.

```bash
hdfs fsck /exercice/raw/local_app.log -files -blocks -locations
```

**Sortie attendue (extrait) :**

```
/exercice/raw/local_app.log 102 bytes, replicated: replication=3, 1 block(s):  OK
0. BP-123456789-10.0.0.2-1719999999999:blk_1073741825_1001 len=102
   Live_repl=3  [DatanodeInfoWithStorage[10.0.0.3:9866,DS-xxx,DISK],
                 DatanodeInfoWithStorage[10.0.0.4:9866,DS-yyy,DISK],
                 DatanodeInfoWithStorage[10.0.0.5:9866,DS-zzz,DISK]]

Status: HEALTHY
 Total size:    102 B
 Total blocks (validated):  1
 Minimally replicated blocks:   1 (100.0 %)
 Over-replicated blocks:    0 (0.0 %)
 Under-replicated blocks:   0 (0.0 %)
 Mis-replicated blocks:     0 (0.0 %)
 Default replication factor:    3
 Average block replication: 3.0
```

Ce rapport confirme :
- le fichier tient sur **1 seul bloc** (car sa taille est bien inférieure aux 128 Mo d'un bloc HDFS standard) ;
- ce bloc est répliqué **3 fois**, chaque copie étant hébergée sur un DataNode distinct ;
- l'état global du système de fichiers est `HEALTHY` (aucun bloc sous-répliqué ou corrompu).

---

### Étape 7 : Modification du facteur de réplication

On réduit volontairement la réplication du fichier `raw/local_app.log` à 2, pour observer l'effet sur les blocs.

```bash
hdfs dfs -setrep -w 2 /exercice/raw/local_app.log
```

L'option `-w` (wait) attend la fin effective de la mise à jour avant de rendre la main.

**Sortie attendue :**

```
Replication 2 set: /exercice/raw/local_app.log
Waiting for /exercice/raw/local_app.log ... done
```

Nouvelle vérification avec `fsck` :

```bash
hdfs fsck /exercice/raw/local_app.log -files -blocks -locations
```

**Sortie attendue (extrait) :**

```
/exercice/raw/local_app.log 102 bytes, replicated: replication=2, 1 block(s):  OK
0. BP-123456789-10.0.0.2-1719999999999:blk_1073741825_1001 len=102
   Live_repl=2  [DatanodeInfoWithStorage[10.0.0.3:9866,DS-xxx,DISK],
                 DatanodeInfoWithStorage[10.0.0.4:9866,DS-yyy,DISK]]
```

On constate que le bloc n'est désormais hébergé que sur **2 DataNodes** au lieu de 3 : le NameNode a ordonné la suppression d'une des copies excédentaires.

---

### Étape 8 : Vérification de l'espace disque utilisé

```bash
hdfs dfs -du -h /exercice
```

**Sortie attendue :**

```
102  204  /exercice/archive
102  204  /exercice/export
102  204  /exercice/raw
```

> La première colonne indique la taille logique du fichier, la seconde la taille réelle occupée sur le cluster (taille × facteur de réplication).

Vue d'ensemble de l'utilisation du cluster :

```bash
hdfs dfsadmin -report
```

**Sortie attendue (extrait) :**

```
Configured Capacity: 250 GB
Present Capacity: 248 GB
DFS Remaining: 247 GB
DFS Used: 1 MB
DFS Used%: 0.00%
Live datanodes (5):

Name: 10.0.0.3:9866
Configured Capacity: 50 GB
DFS Used: 300 KB
...
```

---

### Étape 9 : Nettoyage (suppression)

Suppression du fichier exporté, puis de l'arborescence complète, en passant par la corbeille HDFS (`Trash`) :

```bash
hdfs dfs -rm /exercice/export/app_export.log
hdfs dfs -rm -r /exercice
```

**Sortie attendue :**

```
26/07/02 10:35:02 INFO fs.TrashPolicyDefault: Namenode trash configuration: Deletion interval = 0 minutes, Emptier interval = 0 minutes.
Deleted /exercice/export/app_export.log
Deleted /exercice
```

---

## 2. Questions de compréhension

### Q1. Pourquoi un petit fichier comme `local_app.log` n'occupe-t-il qu'un seul bloc ?

HDFS découpe les fichiers en blocs d'une taille fixe (128 Mo par défaut). Un fichier plus petit que cette taille n'occupe qu'un seul bloc physique — HDFS n'alloue jamais plus d'espace que nécessaire, seul le dernier bloc d'un fichier peut être partiellement rempli.

### Q2. Quelle est la différence entre la taille logique et la taille réelle occupée sur le cluster ?

La taille logique est la taille du fichier telle que vue par l'utilisateur. La taille réelle occupée correspond à cette taille multipliée par le facteur de réplication, puisque chaque bloc est dupliqué sur plusieurs DataNodes pour garantir la tolérance aux pannes.

### Q3. Que se passe-t-il concrètement quand on exécute `setrep` ?

Le NameNode met à jour les métadonnées du fichier avec le nouveau facteur de réplication souhaité, puis programme de manière asynchrone la création ou la suppression de copies de blocs sur les DataNodes jusqu'à atteindre ce nombre. L'option `-w` force la commande à attendre que cette convergence soit terminée.

### Q4. À quoi sert la commande `fsck` dans un contexte de production ?

Elle permet de vérifier l'intégrité du système de fichiers : détecter les blocs corrompus, sous-répliqués, manquants ou orphelins. C'est un outil de diagnostic essentiel pour surveiller la santé d'un cluster HDFS en exploitation.

---

## 3. Conclusion

Cet exercice a permis de manipuler les commandes fondamentales de HDFS, de la création d'une arborescence à la gestion fine de la réplication des blocs. L'utilisation combinée de `hdfs dfs` pour les opérations courantes (création, copie, déplacement, suppression) et de `hdfs fsck` / `hdfs dfsadmin` pour l'inspection technique du cluster illustre bien la séparation entre la vue « système de fichiers » exposée à l'utilisateur et la réalité physique du stockage distribué sur plusieurs DataNodes. La manipulation du facteur de réplication a notamment mis en évidence le compromis entre résilience aux pannes et consommation d'espace disque, un des choix d'architecture centraux de HDFS.