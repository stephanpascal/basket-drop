# Benchmarks BFF : Node.js vs Java

> Date : 9–10 décembre 2026
> Outil : k6 (runner dans le cluster) + métriques CPU/RAM poussées par les pods testés
> 24 cas mesurés : 3 BFF, latences d'API de 500 ms à 2 s, réponses de 1 Ko et 1 Mo

---

## 0. Synthèse en 30 secondes

- **Node n'est pas plus lent que Java.** La version optimisée (Express pur + undici) tient **1,5 à 6 fois plus de requêtes par pod que Java**, selon la latence de l'API, avec **4 à 9 fois moins de RAM**.
- **Le BFF Node interne est freiné par deux couches** : son framework (~1,6 ms par requête) et sa lib HTTP (~2 ms par appel). **L'optimisation de la lib HTTP seule lui a déjà fait gagner +40 à 60 % de capacité** (cas 23).
- **Java Tomcat est limité par ses 200 threads** : sa capacité vaut **200 ÷ latence de l'API**. Elle s'effondre quand l'API ralentit (−70 % entre 500 ms et 2 s). Node, lui, n'est pas sensible à la latence.
- **Sur les grosses réponses (1 Mo), la façon de relayer décide de tout** : décoder le JSON effondre Node (< 30 req/s), alors que le **streaming** le remet devant Java (~150 req/s contre ~75, à 2 s).
- **Le disjoncteur est quasi gratuit (~0,2 ms)** : il faut le garder.

### 0.1 Chaque affirmation et ses preuves chiffrées

*Toutes les valeurs sont mesurées sur 1 pod. « CPU » désigne la consommation totale du pod au palier indiqué. Les numéros renvoient aux cas de la section 2.*

| Affirmation | Mesures factuelles | Cas |
|---|---|---|
| **Node optimisé tient plus que Java par pod, à 1 Ko** | API à 500 ms : Express + undici **~450–500 req/s** contre Java **~300–350 req/s**. API à 1 s : **~500–600** contre **~150–190**. API à 2 s : **~500–600** contre **~90–100**. | 9 / 6 ; 10 / 12 ; 16 / 13 |
| **Node consomme beaucoup moins de RAM que Java** | Express : **66–295 Mo**. Framework Node : **104–193 Mo**. Java : **593–682 Mo**. | 7, 9, 16 ; 1–5, 23 ; 6, 12, 13 |
| **Le framework interne coûte ~1,6 ms par requête** | Route vide à 200 req/s : framework **819 m** contre Express **496 m**, soit +323 m pour 200 req/s. Capacité de la route vide : **~400 req/s** contre **~1100 req/s**. | 1 / 7 |
| **L'ancienne lib HTTP interne coûtait ~2 ms par appel** | À 200 req/s : `/fake-no-cb` **1217 m** contre `/fake-nothing` **819 m**, soit +398 m pour 200 req/s. | 3 / 1 |
| **La lib HTTP optimisée apporte +40 à 60 % de capacité** | Avant / après, API à 500 ms : capacité saine **~150 → ~200–250 req/s** ; p95 au palier de 200 req/s **1123 ms → 601 ms** ; CPU au palier de 200 req/s **1260 m (saturé) → 1077 m**. | 2 / 23 |
| **Ce gain vient uniquement de la lib, pas du framework** | Route vide avant / après : CPU **819 → 764 m** à 200 req/s, **982 → 921 m** à 300 req/s (−5 à 7 %, dans la variabilité) ; capacité **~400 req/s** et rupture **500 req/s** inchangées. | 1 / 24 |
| **Undici est le client HTTP le plus économe** | Coût par appel : undici **~0,9 à 1,3 ms**, lib interne d'origine **~2,0 ms**, `fetch` natif **~2,5 ms** (998 m contre 496 m à 200 req/s). | 5−1, 9−7 ; 3−1 ; 8−7 |
| **Le disjoncteur coûte ~0,2 ms par requête** | Avec / sans disjoncteur (undici) : **1027 m / 988 m** à 200 req/s, **1248 m / 1208 m** à 300 req/s. | 4 / 5 |
| **Java Tomcat est limité par ses threads, pas par son CPU** | Capacité **~300–350 → ~150–190 → ~90–100 req/s** pour une API à 500 ms → 1 s → 2 s, soit exactement 200 ÷ latence. CPU à saturation : **2,75 → 0,96 → 0,6 cœur**. | 6, 12, 13 |
| **Node est insensible à la latence de l'API** | Express + undici : **~450–500 / ~500–600 / ~500–600 req/s** à 500 ms / 1 s / 2 s. Framework + undici, CPU à 200 req/s : **1027 / 1000 / 1078 m**. | 9, 10, 16 ; 4, 11, 15 |
| **Même le BFF Node d'origine bat Java avec des API lentes** | API à 2 s : framework + lib d'origine **~150 req/s** contre Java **~90–100 req/s**. | 14 / 13 |
| **À 1 Mo, décoder le JSON effondre Node** | Express avec `body.json()` + `res.json()` : **< 30 req/s**, **~39 ms** de CPU par requête, p95 à **4,9 s** dès ~30 req/s. | 17 |
| **À 1 Mo, le streaming remet Node devant Java** | API à 2 s : Express streaming **~150 req/s**, **~8 ms** par requête, **77–150 Mo** ; Java **~75 req/s**, **~26 ms**, **646–673 Mo**. | 22 / 19 |
| **Par cœur de CPU, Node en streaming est ~3 fois plus efficace que Java à 1 Mo** | Express streaming : ~147 req/s pour **1,19 cœur** (~125 req/s par cœur). Java : ~74 req/s pour **1,93 cœur** (~38 req/s par cœur). | 22 / 19 |
| **À la rupture, Node dégrade alors que Java peut perdre le pod** | Java à 500 ms et 1 Mo : CPU à **~3,2 cœurs**, puis **redémarrage du pod**. Node en streaming : 58–62 % d'erreurs à la rupture, **pod intact**. | 20 ; 21, 22 |
| **Un pod Node plafonne vers 1,2–1,3 cœur** | CPU à la rupture : **1161 m** (1), **1260–1301 m** (2, 3), **1248–1264 m** (4), **1265 m** (23), **1285–1324 m** (10, 16). | 1–4, 10, 16, 23 |

---

## 1. Contexte et conditions

**Objectif :** mesurer ce que coûte un BFF qui relaie une API lente, trouver d'où vient ce coût, et comparer Node et Java sur des bases factuelles. Les API du SI répondent généralement en plus d'une seconde : la série teste donc des latences de 500 ms, 1 s et 2 s, et des réponses de 1 Ko et 1 Mo.

**Conditions communes à tous les tests :**

| Paramètre | Valeur |
|---|---|
| Nombre de pods | 1 |
| CPU | request 100 m, sans limite |
| RAM | limite 384 Mo pour Node, 1152 Mo pour Java |
| API simulée (Go) | délai de **500 ms, 1 s ou 2 s**, réponse de **1 Ko ou 1000 Ko** |
| Réseau | appels de service à service dans le cluster, en HTTP, sans Ingress ni TLS |
| Paliers | de 100 en 100 req/s, 60 s chacun, avec montées de 10 s |
| Arrêt | automatique dès que le seuil d'erreurs (`http_req_failed`) est dépassé |
| Fiabilité | k6 n'a jamais saturé (`k6_sature = non`), métriques CPU/RAM poussées par le pod lui-même |

**Les trois BFF testés :**

| BFF | Description |
|---|---|
| **Node framework** (bff02) | BFF Node.js interne : Express + framework interne (`route()`, `BffRequest`, `sendResponse()`) |
| **Express pur** (bff03) | Node.js + Express seul, sans framework interne |
| **Java** (bff01) | Spring Boot, Tomcat en configuration par défaut (200 threads) |

**Les variantes de relais testées :**

| Variante | Ce qu'elle fait de la réponse de l'API |
|---|---|
| lib interne `@cats-cdr/bff-http` | client HTTP interne, réponse décodée en objet, puis réencodée par `sendResponse()` |
| undici, framework (`/fake-undici`) | `undici.request()`, réponse lue en texte (`body.text()`), puis envoyée par `sendResponse()` |
| undici, Express (`/fake-undici`) | `undici.request()`, réponse **décodée** (`body.json()`) puis **réencodée** (`res.json()`) |
| undici, Express (`/fake-undici-stream`) | `undici.request()`, réponse **relayée en flux** (`pipeline(body, res)`), sans décodage ni copie complète |
| `fetch` natif, Express (`/fake-fetch`) | `fetch()` intégré à Node |

### 1.1 Comment les mesures sont produites

Chaque run produit deux familles de mesures, issues de deux sources indépendantes, puis rapprochées palier par palier par le runner.

```
 k6 (pod runner) ──── requêtes ────▶ BFF testé ──── appel ────▶ API simulée (Go)
     │  latence, erreurs, débit          │
     │                                    │ toutes les 5 s : relevé JSON
     │                                    ▼
     └──────────────▶ runner k6 ◀──── POST /metrics/push
                        │
                        ▼
          paliers.csv, metrics.csv (+ avancé), metadata.json
```

#### Côté charge : ce que mesure k6

- **Le débit est imposé** (modèle ouvert, exécuteur `ramping-arrival-rate`) : k6 lance le nombre de requêtes par seconde demandé, que le BFF suive ou non. C'est ce qui permet de voir la rupture.
- **Latence** (`http_req_duration`) : temps entre l'envoi de la requête et la réception complète de la réponse, mesuré par k6 pour **chaque** requête. Les p50, p95 et p99 sont calculés par palier.
- **Erreurs** (`http_req_failed`) : réponses en erreur HTTP (4xx, 5xx) et échecs réseau ou timeouts.
- **Débit obtenu** : nombre de requêtes terminées pendant le palier, divisé par sa durée.
- **Requêtes non envoyées** (`dropped_iterations`) : requêtes que k6 n'a pas pu lancer faute de VU libre (tous attendaient une réponse). Elles apparaissent quand le BFF ralentit, en général au palier de rupture.
- **Saturation de k6** (colonne `k6_sature`) : le runner relève aussi la consommation CPU de son propre pod. Si k6 manque de CPU, le palier est signalé, car il ne mesurerait plus le BFF mais k6 lui-même. Ce n'est arrivé sur aucun palier exploité dans ce document.

#### Côté consommation : ce que relève le BFF

Un petit module ajouté aux BFF (`benchMetrics.js` pour Node, `BenchMetrics` pour Java), **activé uniquement sur l'environnement de bench** (`BENCH_METRICS=true`), envoie **toutes les 5 secondes** un relevé au runner (`POST /metrics/push`). Chaque réplica envoie le sien, avec son nom de pod : le runner suit donc automatiquement tous les pods, y compris ceux ajoutés en cours de run.

**D'où viennent les valeurs ?** Le module lit des **fichiers spéciaux du noyau Linux** : ceux des **cgroups**, montés dans le conteneur sous `/sys/fs/cgroup/`. Ce ne sont pas des fichiers écrits sur disque par une application, ni des logs : le noyau génère leur contenu au moment de la lecture. Ce sont les **compteurs avec lesquels le noyau comptabilise et limite les ressources du conteneur**, c'est-à-dire la même source que celle utilisée par Kubernetes pour appliquer les limites (et par la supervision, via cAdvisor). Les valeurs relevées couvrent tout le conteneur (le process Node ou la JVM, et `dumb-init`).

| Fichier (cgroup v2) | Équivalent cgroup v1 | Ce qu'il contient | Ce qu'on en tire |
|---|---|---|---|
| `cpu.stat` → `usage_usec` | `cpuacct/cpuacct.usage` (en ns) | **Temps CPU cumulé** consommé par le conteneur depuis son démarrage, en µs | CPU moyen entre deux relevés (voir ci-dessous) |
| `cpu.stat` → `nr_periods`, `nr_throttled`, `throttled_usec` | `cpu/cpu.stat` | Nombre de périodes de 100 ms écoulées, et nombre de celles où le conteneur a été **bridé** par sa limite CPU | % de bridage (mode avancé) |
| `cpu.max` | `cpu/cpu.cfs_quota_us` et `cpu.cfs_period_us` | **Limite CPU** : quota par période, ou `max` s'il n'y a pas de limite | Colonne `cpu_limite_m` |
| `memory.current` | `memory/memory.usage_in_bytes` | Mémoire utilisée par le conteneur, cache de fichiers compris | — |
| `memory.stat` → `inactive_file` | `memory/memory.stat` → `total_inactive_file` | Part du cache de fichiers récupérable par le noyau | Retranchée pour obtenir la **mémoire réellement utilisée** (*working set*) |
| `memory.max` | `memory/memory.limit_in_bytes` | **Limite mémoire** du conteneur | Colonne `ram_limite_mo` |

La mémoire retenue (`ram_mo`) est le **working set** = `memory.current − inactive_file`. C'est la valeur que Kubernetes compare à la limite pour décider d'un `OOMKilled`, et celle qu'affiche `kubectl top`.

En plus des cgroups, le module ajoute quelques mesures internes au process, **qui ne viennent pas de fichiers** :
- **Node** : mémoire du process et du tas JavaScript (`process.memoryUsage()`), et retard de la boucle d'événements (`monitorEventLoopDelay`, p50/p99/max depuis le relevé précédent) ;
- **Java** : tas et hors-tas, nombre et durée des passages du ramasse-miettes (GC), nombre de threads (API de supervision de la JVM).

#### Côté runner : du relevé brut aux chiffres du tableau

Les compteurs CPU sont **cumulés** : un relevé isolé ne veut rien dire. Le runner calcule donc la consommation **entre deux relevés successifs** du même pod :

- **CPU (mCPU)** = temps CPU consommé entre les deux relevés (µs) ÷ temps écoulé (ms). Exemple : 5 000 000 µs consommées en 5 000 ms → **1000 m**, soit 1 cœur occupé en moyenne pendant ces 5 s.
- **Bridage (%)** = périodes bridées ÷ périodes écoulées, entre les deux relevés.
- **RAM** : valeur instantanée du working set au moment du relevé.

Chaque intervalle est ensuite rattaché au **palier** pendant lequel il s'est déroulé (le début exact du scénario est signalé par k6 dans ses logs). Par palier :
- `cpu_m` = **moyenne par pod** des intervalles du palier (avec 3 pods, c'est la consommation d'un pod, pas la somme) ;
- `ram_mo` = **maximum** atteint sur le palier, tous pods confondus ;
- `nb_pods` = nombre de pods ayant envoyé des relevés.

Si un compteur CPU repart à zéro, le runner en déduit que **le conteneur a redémarré** et le signale.

#### Chiffres dérivés dans ce document

- **CPU par requête** = CPU du palier ÷ débit obtenu. Il inclut la consommation de fond du pod (timers, GC, envoi des métriques), donc il est surestimé à faible débit.
- **Coût d'un composant** (framework, client HTTP, disjoncteur) = différence de CPU entre deux runs qui ne diffèrent que par ce composant, au même palier.
- **Capacité saine** = débit le plus élevé tenu avec une latence p99 proche du délai de l'API et sans erreur. **Rupture** = premier palier où le débit obtenu s'effondre ou où les erreurs dépassent le seuil.

#### Précision et limites de la méthode

- **Granularité de 5 s** : un palier de 60 s donne ~12 intervalles par pod ; une montée de 10 s n'en donne que 1 ou 2, d'où des valeurs moins fiables sur les montées.
- **Coût du module négligeable** : lecture de quelques fichiers du noyau et un petit envoi HTTP toutes les 5 s.
- **Mesures indépendantes de Grafana**, mais issues de la même source (les cgroups) : les ordres de grandeur concordent avec la supervision.
- **Cas 20** : le relevé du pod Java n'a pas été reçu (envoi inactif). Le CPU indiqué vient de Grafana.

---

## 2. Les 24 cas testés

| # | BFF | Route | Client / relais | Disjoncteur | Latence API | Taille |
|---|---|---|---|---|---|---|
| 1 | Node framework | `/fake-nothing` | aucun (renvoie « OK ») | — | — | — |
| 2 | Node framework | `/fake` | lib interne | oui | 500 ms | 1 Ko |
| 3 | Node framework | `/fake-no-cb` | lib interne | non | 500 ms | 1 Ko |
| 4 | Node framework | `/fake-undici` | undici (texte) | oui | 500 ms | 1 Ko |
| 5 | Node framework | `/fake-undici-no-cb` | undici (texte) | non | 500 ms | 1 Ko |
| 6 | Java Tomcat | `/fake` | client Java | — | 500 ms | 1 Ko |
| 7 | Express pur | `/fake-nothing` | aucun (renvoie « OK ») | — | — | — |
| 8 | Express pur | `/fake-fetch` | `fetch` natif | non | 500 ms | 1 Ko |
| 9 | Express pur | `/fake-undici` | undici (JSON) | non | 500 ms | 1 Ko |
| 10 | Express pur | `/fake-undici` | undici (JSON) | non | 1 s | 1 Ko |
| 11 | Node framework | `/fake-undici` | undici (texte) | oui | 1 s | 1 Ko |
| 12 | Java Tomcat | `/fake` | client Java | — | 1 s | 1 Ko |
| 13 | Java Tomcat | `/fake` | client Java | — | 2 s | 1 Ko |
| 14 | Node framework | `/fake` | lib interne | oui | 2 s | 1 Ko |
| 15 | Node framework | `/fake-undici` | undici (texte) | oui | 2 s | 1 Ko |
| 16 | Express pur | `/fake-undici` | undici (JSON) | non | 2 s | 1 Ko |
| 17 | Express pur | `/fake-undici` | undici (JSON) | non | 2 s | **1 Mo** |
| 18 | Node framework | `/fake-undici` | undici (texte) | oui | 2 s | **1 Mo** |
| 19 | Java Tomcat | `/fake` | client Java | — | 2 s | **1 Mo** |
| 20 | Java Tomcat | `/fake` | client Java | — | 500 ms | **1 Mo** |
| 21 | Express pur | `/fake-undici-stream` | undici (**flux**) | non | 500 ms | **1 Mo** |
| 22 | Express pur | `/fake-undici-stream` | undici (**flux**) | non | 2 s | **1 Mo** |
| 23 | Node framework | `/fake` | **lib interne optimisée** | oui | 500 ms | 1 Ko |
| 24 | Node framework | `/fake-nothing` | aucun (renvoie « OK »), **après optimisation de la lib** | — | — | — |

---

## 3. Résultats détaillés

*Capacité saine : latence p99 proche du délai de l'API, sans erreur. Les valeurs de CPU indiquent la consommation totale du pod au palier indiqué. Les capacités sont données à ±50 req/s près (paliers de 100), et à ±25 % près pour les cas à 1 Mo.*

### 3.1 Réponses de 1 Ko, API à 500 ms (et routes vides)

| # | Cas | Capacité saine (req/s) | Rupture (req/s) | CPU à 200 req/s | CPU à 300 req/s | RAM | Commentaire |
|---|---|---|---|---|---|---|---|
| 1 | Framework `/fake-nothing` | ~400 | 500 | 819 m | 982 m | 110–146 Mo | Le framework coûte déjà ~1,5 ms par requête, même sans rien faire. |
| 2 | Framework `/fake` (lib + disj.) | ~150 | 300 | 1260 m (saturé) | saturé | 118–141 Mo | Pire cas : il cumule le framework et la lib HTTP interne. p95 > 1,1 s dès 200 req/s. |
| 3 | Framework `/fake-no-cb` (lib) | ~150–180 | 300 | 1217 m | saturé | 116–145 Mo | Même coût que le 2 : la lib est en cause, pas le disjoncteur. |
| 4 | Framework `/fake-undici` (+ disj.) | ~250 | 400 | 1027 m | 1248 m | 113–149 Mo | Undici divise par deux le coût de l'appel. |
| 5 | Framework `/fake-undici-no-cb` | ~300 | 400 | 988 m | 1208 m | 111–148 Mo | Le disjoncteur ne coûte que ~0,2 ms. |
| 6 | **Java Tomcat** | ~300–350 | 500 | 1295 m | 1749 m | 593–682 Mo | Bridé par les 200 threads (400 req/s × 0,5 s = 200), pas par le CPU (2,75 cœurs utilisés). |
| 7 | Express `/fake-nothing` | ~1100 | 1300 | 496 m | 567 m | 66–104 Mo | Le vrai plancher de Node + Express : ~1 ms par requête à forte charge. |
| 8 | Express `/fake-fetch` | ~300 | 400 | 998 m | 1197 m | 74–131 Mo | Le `fetch` natif est le client le plus cher (~2,5 ms par appel). |
| 9 | **Express `/fake-undici`** | **~450–500** | **600** | **760 m** | **917 m** | **72–145 Mo** | Meilleure configuration à 1 Ko, malgré le décodage/réencodage JSON. |

### 3.2 Réponses de 1 Ko, API à 1 s

| # | Cas | Capacité saine (req/s) | Rupture (req/s) | CPU à 200 req/s | CPU à 300 req/s | RAM | Commentaire |
|---|---|---|---|---|---|---|---|
| 10 | **Express `/fake-undici`** | **~500–600** | **800** | 693 m | 831 m | 104–166 Mo | Capacité intacte quand l'API ralentit. |
| 11 | Framework `/fake-undici` (+ disj.) | ~250–300 | ~350–400 | 1000 m | 1211 m | 120–154 Mo | Identique au cas 4. Rupture brutale (36 % d'erreurs) : le disjoncteur s'ouvre. |
| 12 | Java Tomcat | ~150–190 | 300 | 966 m | ~960 m | 643–671 Mo | Plafond de 200 threads atteint exactement à 200 req/s, CPU sous-utilisé (< 1 cœur). |

### 3.3 Réponses de 1 Ko, API à 2 s

| # | Cas | Capacité saine (req/s) | Rupture (req/s) | CPU à 100 req/s | CPU à 200 req/s | RAM | Commentaire |
|---|---|---|---|---|---|---|---|
| 13 | Java Tomcat | ~90–100 | ~150–200 | 598 m | — | 643–665 Mo | Plafond de 200 threads atteint à 100 req/s. Le pod n'utilise que 0,6 cœur : il attend, il ne travaille pas. |
| 14 | Framework `/fake` (lib + disj.) | ~150 | 300 | 889 m | 1293 m (saturé) | 127–177 Mo | Identique au cas 2. Même non optimisé, Node bat Java d'environ ×1,5. Rupture à 78 % d'erreurs (disjoncteur ouvert). |
| 15 | Framework `/fake-undici` (+ disj.) | ~200–250 | 300 | 729 m | 1078 m | 124–193 Mo | Quasi stable (−10 à 15 % par rapport à 500 ms, plus de requêtes en vol). |
| 16 | **Express `/fake-undici`** | **~500–600** | **700–800** | 525 m | 775 m | **74–295 Mo** | Capacité identique à 1 s. La RAM monte près de la rupture (~1400 requêtes en vol). |

### 3.4 Réponses de 1 Mo

| # | Cas | Latence API | Capacité saine (req/s) | Rupture (req/s) | CPU mesuré | CPU par requête | RAM | Commentaire |
|---|---|---|---|---|---|---|---|---|
| 17 | Express `/fake-undici` (JSON) | 2 s | **< 30** | ~30 | 1173 m à ~30 req/s | ~39 ms | 270 Mo | `JSON.parse` + `JSON.stringify` de 1 Mo bloquent le thread JS : p95 à 4,9 s dès 30 req/s. |
| 18 | Framework `/fake-undici` (texte) | 2 s | ~30–50 | 50–70 | 1119 m à ~30 req/s, 1900 m à la rupture | ~37 ms | 149–167 Mo | Sans décodage JSON, il fait mieux qu'Express (JSON), malgré le framework. |
| 19 | Java Tomcat | 2 s | ~75 | 100 | 935 m à ~30 req/s, 1927 m à ~74, 3256 m à 100 | ~26 ms | 646–673 Mo | Le multithreading répartit le travail. Deux limites coïncident à 100 req/s : threads (200 ÷ 2 s) et CPU. |
| 20 | Java Tomcat | 500 ms | ~100 | 150–200, **crash du pod** | ~3,2 cœurs (Grafana) | — | non mesurée | Limité par le CPU et la mémoire. **Le pod redémarre** (OOM ou sonde de vie). Push des métriques Java absent sur ce run. |
| 21 | **Express `/fake-undici-stream`** | 500 ms | **~100–130** | 150–200 | **997 m à 100 req/s**, 1338 m à ~150 | **~10 ms** | **87 Mo à 100 req/s** (274 à la rupture) | Le streaming divise le coût par requête par ~4. Le pod survit à la rupture. |
| 22 | **Express `/fake-undici-stream`** | 2 s | **~150** | **200** | **1020 m à 100 req/s, 1185 m à ~147** | **~8 ms** | **77–150 Mo** | Meilleur cas à 1 Mo : ×2 Java par pod, ×3 par cœur. |

*Note : un premier run Java à 500 ms et 1 Mo, lancé 45 s après la rupture du run précédent, a échoué en 32 s avec des erreurs en moins de 1 ms (pod indisponible). Il a été écarté et refait (cas 20).*

### 3.5 Amélioration du BFF Node interne : lib HTTP optimisée

**Seule la lib permettant de faire les appels HTTP a été optimisée** ; le framework et la route `/fake` (avec disjoncteur) sont inchangés. Deux runs ont été faits après l'optimisation :
- **cas 23** : `/fake`, même scénario que le cas 2 (API à 500 ms, 1 Ko, 1 pod), pour mesurer le gain ;
- **cas 24** : `/fake-nothing` (sans appel), pour vérifier que le socle du framework n'a pas changé.

#### 3.5.1 Synthèse avant / après

| Mesure | Avant (cas 2) | **Après (cas 23)** | Référence undici direct (cas 4) |
|---|---|---|---|
| CPU au palier de 100 req/s | 840 m | **802 m** | 708 m |
| CPU au palier de 200 req/s | 1260 m (saturé) | **1077 m** | 1027 m |
| p95 au palier de 200 req/s | 1123 ms (dégradé) | **601 ms (sain)** | 524 ms |
| p99 au palier de 200 req/s | 1187 ms | **704 ms** | 537 ms |
| p99 pendant la montée vers 300 req/s | 2287 ms (rupture) | **815 ms (sain)** | 606 ms |
| Au palier de 300 req/s | 62 req/s obtenues, 11 % d'erreurs | **44 req/s obtenues, 19 % d'erreurs** | 300 req/s, sans erreur |
| Capacité saine | ~150 req/s | **~200–250 req/s** | ~250 req/s |
| Rupture | 300 req/s | **300 req/s** | 400 req/s |
| RAM | 118–141 Mo | **104–140 Mo** | 113–149 Mo |

#### 3.5.2 Détail par palier : `/fake` avant (cas 2) et après (cas 23)

| Palier | req/s obtenues (avant → après) | p50 (ms) | p95 (ms) | p99 (ms) | Erreurs | CPU | RAM |
|---|---|---|---|---|---|---|---|
| montée 10 → 50 | 29,7 → 29,9 | 512 → 512 | 521 → 521 | 526 → 528 | 0 → 0 % | 403 → 403 m | 118 → 104 Mo |
| montée 50 → 100 | 73,3 → 74,8 | 510 → 510 | 518 → 520 | 524 → 532 | 0 → 0 % | 629 → 796 m | 120 → 112 Mo |
| palier 100 | 100 → 100 | 509 → 509 | 519 → 520 | 527 → 535 | 0 → 0 % | 840 → **802 m** | 126 → 117 Mo |
| montée 100 → 200 | 146,6 → 149,5 | 512 → 513 | 539 → 566 | 552 → 603 | 0 → 0 % | 998 → 1056 m | 130 → 123 Mo |
| **palier 200** | 200 → 200 | **595 → 515** | **1123 → 601** | **1187 → 704** | 0 → 0 % | **1260 → 1077 m** | 140 → 127 Mo |
| **montée 200 → 300** | 246,7 → 249,3 | **953 → 542** | **2235 → 676** | **2287 → 815** | 0 → 0 % | 1290 → 1241 m | 140 → 132 Mo |
| palier 300 | 62,4 → 44,3 | 2879 → 848 | 5913 → 1462 | 8964 → 1834 | 11,1 → 19,3 % | 1301 → 1265 m | 141 → 140 Mo |

**Lecture :**
- **Jusqu'à 100 req/s, aucune différence** : le pod n'est pas chargé.
- **Au palier de 200 req/s, l'ancienne version décroche** (p95 à 1123 ms) **alors que la nouvelle reste saine** (p95 à 601 ms), avec ~180 m de CPU en moins.
- **La montée vers 300 req/s passe désormais sans dégradation notable** (p99 à 815 ms au lieu de 2287 ms).
- **Le palier de 300 req/s reste la rupture** dans les deux cas. Mais la nouvelle version échoue plus vite (p99 à 1,8 s au lieu de 9 s) : les requêtes en trop sont rejetées au lieu d'attendre.

#### 3.5.3 Contrôle : `/fake-nothing` avant (cas 1) et après (cas 24)

| Palier | req/s obtenues (avant → après) | p50 (ms) | p95 (ms) | p99 (ms) | Erreurs | CPU | RAM |
|---|---|---|---|---|---|---|---|
| montée 10 → 50 | 29,7 → 29,9 | 5,0 → 4,6 | 11,0 → 11,0 | 15,5 → 15,9 | 0 → 0 % | 246 → 243 m | 111 → 107 Mo |
| montée 50 → 100 | 73,2 → 74,8 | 4,5 → 4,2 | 9,7 → 9,3 | 12,8 → 12,3 | 0 → 0 % | 438 → 462 m | 113 → 111 Mo |
| palier 100 | 100 → 100 | 4,2 → 4,0 | 8,5 → 8,1 | 13,0 → 13,3 | 0 → 0 % | 562 → **545 m** | 121 → 116 Mo |
| montée 100 → 200 | 146,3 → 149,5 | 3,7 → 3,6 | 8,4 → 8,3 | 12,3 → 12,4 | 0 → 0 % | 635 → 676 m | 121 → 117 Mo |
| palier 200 | 200 → 200 | 3,5 → 3,6 | 9,7 → 8,5 | 15,6 → 16,7 | 0 → 0 % | 819 → **764 m** | 127 → 120 Mo |
| montée 200 → 300 | 246,3 → 249,5 | 3,7 → 3,6 | 13,1 → 16,3 | 27,8 → 103,0 | 0 → 0 % | 870 → 860 m | 127 → 120 Mo |
| palier 300 | 300 → 300 | 4,3 → 3,7 | 19,3 → 14,3 | 33,6 → 25,3 | 0 → 0 % | 982 → **921 m** | 134 → 121 Mo |
| montée 300 → 400 | 346,3 → 349,5 | 8,9 → 6,5 | 78,2 → 56,3 | 108,8 → 87,0 | 0 → 0 % | 1060 → 1007 m | 134 → 122 Mo |
| palier 400 | 400 → 400 | 10,3 → 7,9 | 66,4 → 109,5 | 115,4 → 218,8 | 0 → 0 % | 1105 → **1050 m** | 142 → 122 Mo |
| montée 400 → 500 | 446,2 → 449,5 | 77,7 → 11,2 | 452,5 → 41,5 | 497,9 → 57,4 | 0 → 0 % | 1164 → 1100 m | 142 → 122 Mo |
| palier 500 | 238,2 → 57,8 | 1184 → 430 | 2881 → 728 | 8943 → 738 | 6,4 → 43,5 % | 1161 → 1136 m | 146 → 124 Mo |

**Lecture :**
- **Le socle du framework est quasiment inchangé** : −3 à −7 % de CPU selon le palier, ce qui reste dans la variabilité entre deux runs. Capacité (~400 req/s) et rupture (500 req/s) identiques.
- **Le gain du cas 23 vient donc bien de la lib HTTP seule**, et pas d'un effet de bord sur le framework.
- **Le coût fixe du framework (~1,5 ms par requête) est toujours présent** : c'est désormais le principal levier restant (×2,75 d'écart avec Express pur sur la route vide, cas 7).
- **La rupture a changé de forme** : au palier de 500 req/s, les requêtes en trop sont rejetées vite (p99 à 738 ms, 43 % d'erreurs) au lieu de faire la queue (p99 à 8,9 s, 6 % d'erreurs). C'est le comportement souhaité en production ; reste à confirmer si un réglage de toobusy ou d'un middleware a changé en même temps que la lib.

#### 3.5.4 Bilan

**Gain : +40 à 60 % de capacité saine** sur `/fake`, et un CPU par requête qui passe de ~6,3 ms à ~5,4 ms au palier de 200 req/s. La lib optimisée reste ~0,5 à 1 ms plus coûteuse par requête qu'un appel undici direct (rupture à 300 au lieu de 400 req/s) : la marge restante vient de ce que la lib fait en plus de l'appel (décodage JSON, intercepteurs, logs ou traces). *Mesures issues d'un seul run chacune, à confirmer par un second.*

---

## 4. D'où vient le coût : décomposition par requête

Chaque ligne est obtenue en soustrayant deux tests qui ne diffèrent que d'un élément (mesures à 200 req/s, API à 500 ms, 1 Ko).

| Élément | Coût CPU par requête | Calcul |
|---|---|---|
| Node + Express + cluster | ~1 ms à forte charge | cas 7 |
| **Framework interne** (`route`, `sendResponse`, middlewares) | **~1,6 ms** | cas 1 − cas 7 |
| Appel via la **lib interne** | **~2,0 ms** | cas 3 − cas 1 |
| Appel via le **`fetch` natif** | **~2,5 ms** | cas 8 − cas 7 |
| Appel via **undici** | **~0,9 à 1,3 ms** | cas 5 − cas 1 ; cas 9 − cas 7 |
| **Disjoncteur** | **~0,2 ms** | cas 2 − cas 3 ; cas 4 − cas 5 |

**À 1 Mo, le contenu domine tout** (mesures à ~30–150 req/s) :

| Façon de relayer 1 Mo | CPU par requête |
|---|---|
| Express, décodage JSON + réencodage | ~39 ms |
| Framework, texte | ~37 ms |
| Java Tomcat | ~26 ms (réparti sur plusieurs cœurs) |
| **Express, streaming** | **~8–10 ms** |

*Remarque : à 1 Ko, la route Express `/fake-undici` décodait et réencodait déjà le JSON. Les cas 9, 10 et 16 sont donc légèrement pessimistes ; le streaming n'a pas été mesuré à 1 Ko.*

---

## 5. Effet de la latence de l'API

### 5.1 Capacité saine selon la latence (req/s par pod, 1 Ko)

| BFF | 500 ms | 1 s | 2 s | Évolution 500 ms → 2 s |
|---|---|---|---|---|
| **Java Tomcat** | ~300–350 | ~150–190 | ~90–100 | **−70 %** |
| Node framework + lib interne | ~150 | (non testé) | ~150 | stable |
| Node framework + undici | ~250 | ~250–300 | ~200–250 | −10 à 15 % |
| **Express pur + undici** | ~450–500 | ~500–600 | ~500–600 | **stable** |

### 5.2 Pourquoi les deux technologies réagissent à l'opposé

- **Java Tomcat** attribue un thread à chaque requête pendant toute la durée de l'appel à l'API. Sa capacité vaut donc **200 threads ÷ latence** : 400 req/s à 500 ms, 200 à 1 s, 100 à 2 s. Les mesures tombent exactement sur ces valeurs. Plus l'API est lente, plus le pod attend, et moins il utilise son CPU (2,75 cœurs à 500 ms, 0,6 cœur à 2 s).
- **Node** ne bloque rien pendant l'attente : une requête en attente ne coûte qu'un peu de mémoire. Sa capacité dépend seulement du **CPU consommé par requête**, qui ne change pas avec la latence. Seule la RAM augmente, car il y a plus de requêtes en vol.

---

## 6. Comparatif par scénario

### 6.1 Capacité saine par pod (req/s)

| Version | 1 Ko · 500 ms | 1 Ko · 1 s | 1 Ko · 2 s | 1 Mo · 500 ms | 1 Mo · 2 s |
|---|---|---|---|---|---|
| Node framework + lib interne (d'origine) | ~150 | — | ~150 | — | — |
| **Node framework + lib interne optimisée** | **~200–250** | — | — | — | — |
| Node framework + undici | ~250–300 | ~250–300 | ~200–250 | — | ~30–50 (texte) |
| Express pur + `fetch` | ~300 | — | — | — | — |
| Express pur + undici (JSON) | ~450–500 | ~500–600 | ~500–600 | — | < 30 |
| **Express pur + undici (streaming)** | — | — | — | **~100–130** | **~150** |
| Java Tomcat | ~300–350 | ~150–190 | ~90–100 | ~100 (crash au-delà) | ~75 |
| **Meilleure version** | **Express + undici** | **Express + undici** | **Express + undici** | **Express streaming** (≈ Java, sans crash) | **Express streaming** |

### 6.2 Ratio par rapport à Java Tomcat (par pod)

| Version | 1 Ko · 500 ms | 1 Ko · 1 s | 1 Ko · 2 s | 1 Mo · 500 ms | 1 Mo · 2 s |
|---|---|---|---|---|---|
| Node framework + lib interne | ×0,5 | — | ×1,5 | — | — |
| Node framework + undici | ×0,8 | ×1,5 | ×2,2–2,5 | — | ×0,5 |
| Express pur + undici (JSON) | ×1,5 | ×3 | ×5–6 | — | < ×0,4 |
| **Express pur + undici (streaming)** | — | — | — | **×1–1,3** | **×2** |

### 6.3 Efficacité par cœur de CPU (req/s par cœur, à la limite saine)

| Version | 1 Ko · 500 ms | 1 Mo · 2 s |
|---|---|---|
| Node framework + lib interne | ~120 | — |
| Node framework + undici | ~240 | ~27–40 |
| Express pur + undici (JSON) | ~500 | ~25 |
| **Express pur + undici (streaming)** | — | **~125** |
| Java Tomcat | ~190 | ~38 |

### 6.4 RAM par pod

| Version | 1 Ko | 1 Mo |
|---|---|---|
| Node framework | 110–193 Mo | 149–167 Mo |
| Express pur (JSON) | 66–295 Mo | 270 Mo |
| **Express pur (streaming)** | — | **77–150 Mo** |
| Java Tomcat | 593–682 Mo | 646–673 Mo |

---

## 7. Conclusion

### 7.1 Framework interne contre Express pur : le framework est le premier frein à 1 Ko

| Fonction | Framework interne | Express pur | Écart |
|---|---|---|---|
| Route vide : capacité | ~400 req/s | ~1100 req/s | **×2,75** |
| Appel undici à 500 ms | ~250–300 req/s | ~450–500 req/s | ×1,6–1,8 |
| Appel undici à 1 s | ~250–300 req/s | ~500–600 req/s | **×2** |
| Appel undici à 2 s | ~200–250 req/s | ~500–600 req/s | **×2,4** |

- Le framework ajoute un **coût fixe d'environ 1,5 ms à chaque requête**, quelle que soit la route. Sur des routes légères, il **divise la capacité par 2 à 3**.
- **À 1 Mo, la hiérarchie s'inverse** : le framework (en texte) fait mieux qu'Express avec décodage JSON, parce que le traitement du contenu coûte bien plus que le framework.
- **Le framework ne permet pas le streaming** : `sendResponse()` reçoit une chaîne ou un objet. Sur de grosses réponses, il ne peut donc pas atteindre le niveau d'Express en streaming.
- Le framework a une valeur (homogénéité, sécurité, conventions). L'enjeu est de **trouver ce qui coûte à l'intérieur** et d'**ajouter un mode « relais de flux »**, pas forcément de le supprimer.

### 7.2 Le client HTTP pèse autant que le framework

| Client | Coût par appel (1 Ko) |
|---|---|
| **undici `request()`** | ~1 ms |
| lib interne `@cats-cdr/bff-http` | ~2 ms |
| `fetch` natif | ~2,5 ms |

- **Le `fetch` natif, bien que standard, est le plus coûteux**, à cause de sa couche de compatibilité navigateur (flux Web).
- **Undici est le seul client qui laisse Node exprimer sa capacité.**

### 7.3 La façon de relayer la réponse décide de tout sur les gros contenus

| Relais de 1 Mo (2 s) | Capacité | CPU par requête |
|---|---|---|
| Express, décodage JSON | < 30 req/s | ~39 ms |
| Framework, texte | ~30–50 req/s | ~37 ms |
| Java Tomcat | ~75 req/s | ~26 ms |
| **Express, streaming** | **~150 req/s** | **~8 ms** |

- `JSON.parse` et `JSON.stringify` **bloquent le thread unique de Node** pendant toute leur durée : la latence explose avant même la saturation du CPU.
- Le **streaming** relaie les octets sans décodage ni copie complète : **×5 de capacité** par rapport au décodage JSON, et une RAM quasi plate.
- **Règle : un BFF Node qui relaie sans transformer doit relayer en flux. S'il doit transformer, il ne doit décoder que ce dont il a besoin.**

### 7.4 Le disjoncteur est quasiment gratuit

Il coûte environ 0,2 ms par requête, soit moins de 5 %. Face à des API qui répondent en plus d'une seconde, la protection qu'il apporte vaut largement ce prix. **Il faut le garder.**

### 7.5 Node contre Java : quel Node, et quelle API ?

- **À 500 ms et 1 Ko, Java bat le BFF Node actuel d'un facteur 2**, mais pas parce que Node est lent : c'est à cause du framework interne et de la lib HTTP interne.
- **Dès 1 s, le rapport s'inverse.** À 2 s, qui correspond aux API réelles du SI, **même le BFF Node actuel, sans aucune optimisation, dépasse Java** (×1,5), et Express + undici atteint **×5 à 6**.
- **À 1 Mo, Java garde l'avantage tant que Node décode le JSON**, grâce au multithreading. **Avec le streaming, Node repasse devant** : ×2 par pod à 2 s, ×3 par cœur, avec 4 à 5 fois moins de RAM.
- **Les deux ne cassent pas de la même façon** :
  - Node sature son unique thread JS (plafond vers 1,2–1,3 cœur) : il **dégrade et rejette**, mais **le pod survit**. On monte en charge en ajoutant des pods.
  - Java sature ses threads (plafond = 200 ÷ latence), puis son CPU et sa mémoire sur les gros contenus : à 500 ms et 1 Mo, **le pod a redémarré**. En production, c'est le comportement le plus dangereux.

### 7.6 Traduction en ressources pour 1000 req/s, API à 2 s

*Estimation par extrapolation linéaire, avec une marge de capacité de 20 %.*

**Réponses de 1 Ko :**

| Option | Pods | CPU total | RAM totale |
|---|---|---|---|
| Java Tomcat (cas 13) | ~12 | ~6–7 cœurs | **~8 Go** |
| Node actuel (cas 14) | ~8 | ~9 cœurs | ~1,4 Go |
| Node framework + undici (cas 15) | ~5 | ~5,5 cœurs | ~1 Go |
| **Express pur + undici (cas 16)** | **~2–3** | **~2,5 cœurs** | **~0,6 Go** |

**Réponses de 1 Mo :**

| Option | Pods | CPU total | RAM totale |
|---|---|---|---|
| Java Tomcat (cas 19) | ~16 | ~30 cœurs | **~10,5 Go** |
| Node framework, texte (cas 18) | ~25–40 | ~30–40 cœurs | ~4–6 Go |
| **Express pur, streaming (cas 22)** | **~8** | **~10 cœurs** | **~1,2 Go** |

**Nuance :** à 2 s et 1 Ko, Java consomme peu de CPU par requête, car ses threads attendent. Son coût réel est le **nombre de pods** imposé par le plafond de threads, et donc la **RAM**.

### 7.7 Limites de ces mesures

- **Java a été testé en configuration par défaut** : 200 threads Tomcat, tas JVM par défaut (25 % de la RAM du conteneur, sauf `-Xmx` explicite), sonde de vie standard. Les virtual threads et un tas plus grand pourraient relever son plafond ; ils n'ont pas été testés, l'étude portant en priorité sur Node.
- **Les métriques CPU/RAM du pod Java manquent pour le cas 20** (push inactif) : le CPU vient de Grafana, la cause du redémarrage (OOM ou sonde de vie) n'est pas établie.
- **Il n'y a eu qu'un run par cas.** Les écarts inférieurs à 10 % (disjoncteur, 500 ms contre 1 s pour Express, streaming à 500 ms contre 2 s) sont à confirmer.
- **Les paliers de 100 req/s sont grossiers pour les tests à 1 Mo** : les ruptures tombent pendant les montées. Les capacités à 1 Mo sont données à ±25 %.
- **À 1 Ko, Express décodait le JSON**, et le streaming n'a pas été testé à 1 Ko : la capacité d'Express à 1 Ko est probablement légèrement sous-estimée.
- **Le request CPU de 100 m ne reflète pas la réalité** : les pods consomment 1 cœur ou plus. Sur un nœud chargé, les résultats seraient moins bons.
- **Java n'a pas eu de vrai warm-up** : ses premiers paliers sont surestimés en CPU.

---

## 8. Axes d'amélioration

### 8.1 BFF Node interne (par ordre de gain)

| # | Action | Gain mesuré ou attendu | Effort |
|---|---|---|---|
| 1 | **Optimiser la lib HTTP interne** (fait) ou la remplacer par undici | **+40 à 60 %** de capacité avec la lib optimisée (cas 23) ; **+60 %** avec undici direct (cas 4) | faible — **réalisé** |
| 2 | **Ajouter un mode « relais de flux » au framework** pour les routes qui ne transforment pas la réponse | **×3 à ×5** sur les grosses réponses (mesuré en Express) | moyen |
| 3 | **Profiler le framework** (`/bench/profile` sur `/fake-nothing` à 200 req/s) et alléger ce qui coûte ; vérifier `NODE_ENV=production` et l'absence d'agent APM (`/bench/env`) | jusqu'à **×2 à ×2,75** à 1 Ko (écart framework / Express) | moyen |
| 4 | **Ne jamais décoder le JSON sans besoin** : relayer en texte ou en flux ; ne décoder que les champs utiles quand une transformation est nécessaire | **×5** à 1 Mo (mesuré) | faible |
| 5 | **Désactiver l'ETag** (`app.set('etag', false)`) | faible à 1 Ko, notable sur les gros contenus | trivial |
| 6 | **Garder le disjoncteur** et vérifier ses seuils (timeout inférieur à celui d'undici) | protection pour ~0,2 ms | — |

### 8.2 Dimensionnement et exploitation des pods Node

| Réglage | Valeur conseillée | Pourquoi |
|---|---|---|
| Request CPU | **~1000 m** | les pods consomment réellement 1 cœur ; 100 m n'est pas garanti sur un nœud chargé |
| Limite RAM | **384 Mo** (1 Ko), **512 Mo** si API ≥ 2 s ou grosses réponses | la RAM monte avec les requêtes en vol (jusqu'à ~295 Mo mesurés) |
| Replicas | pointe ÷ **400** (Express + undici) ou ÷ **200** (framework + undici) ; ÷ **120** à 1 Mo en streaming | garde une marge sous la capacité saine |
| Autoscaling (HPA) | déclenchement à **~70 % d'un cœur** | la rupture est brutale au-delà de 1,2 cœur |
| toobusy | seuil réglé pour rejeter vite avant la saturation | évite que tout ralentisse au lieu de rejeter quelques requêtes |

### 8.3 Si Java reste dans le périmètre

| Action | Effet attendu |
|---|---|
| Virtual threads (`spring.threads.virtual.enabled=true`, Java 21, Spring Boot ≥ 3.2) | lève le plafond de 200 ÷ latence |
| Vérifier le pool de connexions du client HTTP sortant | sinon, il devient le nouveau plafond |
| `-XX:MaxRAMPercentage=75` | évite un tas JVM trop petit pour les gros contenus |
| Sonde de vie plus tolérante (timeout ~5 s, `failureThreshold` ~6) | évite que Kubernetes tue un pod simplement saturé |
| Relais en flux (`StreamingResponseBody`, WebClient) | même gain potentiel que Node sur les gros contenus |

### 8.4 Méthode de bench

- **Attendre 3 à 5 minutes entre deux runs lourds**, et vérifier que le CPU du pod est revenu au repos.
- **Ajouter un warm-up** (2 min pour Node, 5 min pour Java) avant les paliers.
- **Affiner les paliers autour de la rupture** : pas de 25–50 req/s, et de 5–25 req/s à 1 Mo.
- **Répéter 2 fois les cas clés** pour valider les écarts inférieurs à 10 %.
- **Surveiller le CPU de l'API simulée** sur les tests à gros contenus.
- **Vérifier que tous les pods testés poussent leurs métriques** avant chaque run (cas 20).
- **Dimensionner les VUs de k6 sur la capacité attendue** (VUs ≈ débit × latence × 1,2), et non sur un palier maximal irréaliste : 13 200 VUs pré-alloués ont fait tomber le pod k6.

---

## 9. Verdict

| Question | Réponse | Preuve |
|---|---|---|
| Node est-il plus lent que Java ? | **Non.** Node optimisé tient 1,5 à 6 fois plus par pod selon la latence, et 2 fois plus à 1 Mo en streaming. | cas 6, 13, 16, 19, 22 |
| Et le BFF Node actuel ? | Moins bon que Java à 500 ms (×0,5), meilleur dès 2 s (×1,5). | cas 2, 6, 13, 14 |
| Pourquoi le BFF Node actuel n'est-il pas meilleur ? | Framework interne (~1,5 ms) et lib HTTP interne (~2 ms). | cas 1, 3, 7 |
| Quel client HTTP choisir ? | **undici `request()`** | ~1 ms, contre 2 ms (lib) et 2,5 ms (`fetch`) |
| Comment relayer une grosse réponse ? | **En flux** (`pipeline(body, res)`), jamais en décodant le JSON sans besoin. | cas 17, 18, 21, 22 |
| Faut-il garder le disjoncteur ? | **Oui** | ~0,2 ms par requête |
| Que faire du framework interne ? | Le profiler, l'alléger, et lui ajouter un mode « relais de flux ». | ×2 à ×2,75 à 1 Ko ; ×3 à ×5 à 1 Mo |
| La latence de l'API impacte-t-elle Node ? | **Non** (CPU identique, seule la RAM augmente). | cas 9, 10, 16 ; 4, 11, 15 ; 21, 22 |
| La latence de l'API impacte-t-elle Java Tomcat ? | **Oui** : capacité = 200 ÷ latence. | cas 6, 12, 13 |
| Que se passe-t-il à la rupture ? | Node dégrade et rejette, le pod survit. Java peut perdre le pod (gros contenus). | cas 20, 21, 22 |
| Comment dimensionner un pod Node ? | Request ~1000 m, 384 à 512 Mo, replicas = pointe ÷ 400 (Express) ou ÷ 200 (framework). | cas 15, 16, 22 |

---

## 10. Prochaines étapes (focus Node)

1. **Lib HTTP interne optimisée : fait** (+40 à 60 %, cas 23). Confirmer par un second run, puis réduire l'écart restant avec undici direct (~0,5 à 1 ms par requête) en vérifiant ce que la lib fait en plus de l'appel.
2. **Profiler le framework interne** (`/bench/profile`, `/bench/env`) pour identifier le coût fixe de ~1,5 ms.
3. **Proposer un mode « relais de flux »** dans `sendResponse()` à l'équipe du framework.
4. **Tester le streaming à 1 Ko** (Express) pour compléter la série.
5. **Tester avec 3 pods** (Express + undici et framework + undici, à 1 s) pour vérifier que la capacité monte de façon linéaire.
6. **Lancer un test d'endurance de 30 min** à 70 % de la capacité, pour vérifier la stabilité de la RAM et du GC.
