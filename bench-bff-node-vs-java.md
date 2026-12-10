# Benchmarks BFF : Node.js vs Java

> Date : 9–10 décembre 2026
> Outil : k6 (runner dans le cluster) + métriques CPU/RAM poussées par les pods testés

---

## 1. Contexte et conditions

**Objectif :** mesurer ce que coûte un BFF qui relaie une API lente, trouver d'où vient ce coût, et comparer Node et Java sur des bases factuelles.

**Conditions communes à tous les tests :**

| Paramètre | Valeur |
|---|---|
| Nombre de pods | 1 |
| CPU | request 100 m, sans limite |
| RAM | limite 384 Mo pour Node, 1152 Mo pour Java |
| API simulée (Go) | délai de **500 ms**, réponse de **1 Ko** |
| Paliers | de 100 en 100 req/s, 60 s chacun |
| Arrêt | automatique dès que le seuil d'erreurs (`http_req_failed`) est dépassé |
| Fiabilité | k6 n'a jamais saturé, métriques CPU/RAM poussées par le pod lui-même |

---

## 2. Les 9 cas testés

| # | BFF | Route | Ce qu'elle fait |
|---|---|---|---|
| 1 | Node + framework interne | `/fake-nothing` | Renvoie « OK », sans appel |
| 2 | Node + framework interne | `/fake` | Appel via la lib interne `@cats-cdr/bff-http`, avec disjoncteur |
| 3 | Node + framework interne | `/fake-no-cb` | Appel via la lib interne, sans disjoncteur |
| 4 | Node + framework interne | `/fake-undici` | Appel via undici, avec disjoncteur |
| 5 | Node + framework interne | `/fake-undici-no-cb` | Appel via undici, sans disjoncteur |
| 6 | Java Spring Boot (Tomcat) | `/fake` | Appel de l'API |
| 7 | Express pur | `/fake-nothing` | Renvoie « OK », sans appel |
| 8 | Express pur | `/fake-fetch` | Appel via le `fetch` natif |
| 9 | Express pur | `/fake-undici` | Appel via undici |

---

## 3. Tableau récapitulatif

*Capacité saine : p99 inférieur à environ 1 s, sans erreur. Les colonnes de CPU indiquent la consommation totale du pod au palier indiqué.*

| # | Cas | Capacité saine (req/s) | Rupture (req/s) | CPU à 200 req/s | CPU à 300 req/s | RAM | Commentaire |
|---|---|---|---|---|---|---|---|
| 1 | Framework `/fake-nothing` | ~400 | 500 | 819 m | 982 m | 110–146 Mo | Le framework coûte déjà ~1,5 ms par requête, même sans rien faire. |
| 2 | Framework `/fake` | ~150 | 300 | 1260 m | saturé | 118–141 Mo | Pire cas : il cumule le framework et la lib HTTP interne. |
| 3 | Framework `/fake-no-cb` | ~150–180 | 300 | 1217 m | saturé | 116–145 Mo | Même coût que le 2 : c'est la lib qui est en cause, pas le disjoncteur. |
| 4 | Framework `/fake-undici` | ~250 | 400 | 1027 m | 1248 m | 113–149 Mo | Undici divise par deux le coût de l'appel. |
| 5 | Framework `/fake-undici-no-cb` | ~300 | 400 | 988 m | 1208 m | 111–148 Mo | Le disjoncteur ne coûte que ~0,2 ms. |
| 6 | **Java Tomcat** | ~300–350 | 500 | 1295 m | 1749 m | 593–682 Mo | Bridé par les 200 threads Tomcat, pas par le CPU (2,75 cœurs utilisés). |
| 7 | Express `/fake-nothing` | ~1100 | 1300 | 496 m | 567 m | 66–104 Mo | Le vrai plancher de Node + Express : ~1 ms par requête. |
| 8 | Express `/fake-fetch` | ~300 | 400 | 998 m | 1197 m | 74–131 Mo | Le `fetch` natif est le client le plus cher. |
| 9 | **Express `/fake-undici`** | **~450–500** | **600** | **760 m** | **917 m** | **72–145 Mo** | **Meilleure configuration mesurée.** |

### Résumé de chaque cas en une phrase

1. **Framework `/fake-nothing`** : même sans appel, le framework interne et le process coûtent environ 4 ms de CPU par requête, et le pod sature vers 400–500 req/s.
2. **Framework `/fake`** : c'est le cas le plus lourd, avec environ 6,3 ms par requête, une dégradation dès 200 req/s et une rupture à 300.
3. **Framework `/fake-no-cb`** : son CPU est quasi identique au cas 2, ce qui prouve que le coût vient de la lib HTTP interne.
4. **Framework `/fake-undici`** : undici divise par deux le coût de l'appel ; ce cas tient environ 250 req/s.
5. **Framework `/fake-undici-no-cb`** : il ne gagne qu'environ 0,2 ms sur le cas 4, ce qui montre que le disjoncteur coûte peu.
6. **Java Tomcat** : il est parfait jusqu'à 300 req/s, puis plafonne à cause des 200 threads Tomcat (400 req/s × 0,5 s = 200 requêtes en vol), alors que le CPU n'est pas saturé.
7. **Express `/fake-nothing`** : il tient environ 1100 req/s, soit 2,75 fois plus que la même route dans le framework interne.
8. **Express `/fake-fetch`** : le `fetch` natif coûte environ 2,5 ms par appel et annule le gain obtenu en retirant le framework.
9. **Express `/fake-undici`** : c'est la meilleure configuration, avec environ 500 req/s par pod, soit environ 1,5 fois Java, et 5 fois moins de RAM.

---

## 4. D'où vient le coût : décomposition par requête

Chaque ligne est obtenue en soustrayant deux tests qui ne diffèrent que d'un élément (mesures à 200 req/s).

| Élément | Coût CPU par requête | Calcul |
|---|---|---|
| Node + Express + cluster | ~1 ms à forte charge | cas 7 |
| **Framework interne** (`route`, `sendResponse`, middlewares) | **~1,6 ms** | cas 1 − cas 7 |
| Appel via la **lib interne** | **~2,0 ms** | cas 3 − cas 1 |
| Appel via le **`fetch` natif** | **~2,5 ms** | cas 8 − cas 7 |
| Appel via **undici** | **~0,9 à 1,3 ms** | cas 5 − cas 1 ; cas 9 − cas 7 |
| **Disjoncteur** | **~0,2 ms** | cas 2 − cas 3 ; cas 4 − cas 5 |

---

## 5. Conclusion

### 5.1 Framework interne contre Express pur : le framework est le premier frein

| Fonction | Framework interne | Express pur | Écart |
|---|---|---|---|
| Route vide : capacité | ~400 req/s | ~1100 req/s | **×2,75** |
| Route vide : CPU à 200 req/s | 819 m | 496 m | +65 % |
| Appel undici : capacité | ~300 req/s (cas 5) | ~450–500 req/s (cas 9) | **×1,6** |
| Appel undici : CPU à 300 req/s | 1208 m | 917 m | +32 % |
| RAM | 110–148 Mo | 66–145 Mo | équivalente à forte charge |

**Comment lire ces chiffres :**

- Le framework ajoute un **coût fixe d'environ 1,5 ms à chaque requête**, quelle que soit la route.
- Sur une route vide, ce coût domine tout, d'où un écart de près de 3.
- Sur une route avec appel, il pèse relativement moins, mais retire encore **40 % de capacité**.
- Plus les routes seront légères (agrégation simple, relais), plus le framework pèsera lourd en proportion.

**Le framework a pourtant une valeur** : homogénéité des projets, sécurité, conventions. La question n'est donc pas forcément de le supprimer, mais de **trouver ce qui coûte à l'intérieur**, avec un profil CPU, pour le corriger ou le contourner sur les routes critiques.

### 5.2 Le client HTTP pèse autant que le framework

| Client | Coût par appel | Capacité en Express pur |
|---|---|---|
| **undici `request()`** | ~1 ms | ~500 req/s |
| lib interne `@cats-cdr/bff-http` | ~2 ms | (non testée en Express pur) |
| `fetch` natif | ~2,5 ms | ~300 req/s |

- **Le `fetch` natif, bien que standard, est le plus coûteux**, à cause de sa couche de compatibilité navigateur (flux Web). Il annule entièrement le gain obtenu en retirant le framework : le cas 8 (Express + `fetch`) fait exactement aussi bien que le cas 5 (framework + undici).
- **Undici est le seul client qui laisse Node exprimer sa capacité.**

### 5.3 Le disjoncteur est quasiment gratuit

Il coûte environ 0,2 ms par requête, soit moins de 5 %. Face à des API qui répondent en plus d'une seconde, la protection qu'il apporte vaut largement ce prix. **Il faut le garder.**

### 5.4 Node contre Java : tout dépend de quel Node on parle

| | Node actuel (cas 2) | Java Tomcat (cas 6) | Node optimisé (cas 9) |
|---|---|---|---|
| Capacité saine par pod | ~150 req/s | ~300–350 req/s | **~450–500 req/s** |
| Rupture | 300 req/s | 500 req/s | **600 req/s** |
| CPU par requête (à 300 req/s) | ~6,3 ms | ~5,8 ms | **~3,1 ms** |
| RAM | 118–141 Mo | 593–682 Mo | **72–145 Mo** |
| Ce qui le limite | CPU (1 cœur) | threads Tomcat (200) | CPU (1 cœur) |

**Trois enseignements :**

- **Java bat le BFF Node actuel d'un facteur 2**, mais pas parce que Node est lent : c'est à cause du framework interne et de la lib HTTP interne.
- **Node optimisé bat Java d'environ 1,5 fois par pod**, avec deux fois moins de CPU par requête et 4 à 5 fois moins de RAM.
- **Les deux ne cassent pas pour la même raison :**
  - **Node** sature son unique thread JS, d'où un plafond vers 1,25 cœur. On monte en charge en **ajoutant des pods**.
  - **Java** n'utilise que 2,75 cœurs sur ce qui est disponible : ce sont ses **200 threads** qui bloquent. Ce plafond **baissera quand l'API ralentira** (environ 200 req/s à 1 s, 100 req/s à 2 s), sauf avec les virtual threads.

### 5.5 Traduction en ressources pour 1000 req/s

*Estimation par extrapolation linéaire, avec une API à 500 ms.*

| Option | Pods | CPU total | RAM totale |
|---|---|---|---|
| Node actuel (cas 2) | ~7 | ~6,5 cœurs | ~1 Go |
| Java Tomcat (cas 6) | ~3–4 | ~6 cœurs | ~2,5 Go |
| **Node optimisé (cas 9)** | **~3** | **~3 cœurs** | **~450 Mo** |

**L'optimisation de Node permet de diviser par deux le CPU et par cinq la RAM par rapport aux deux autres options.**

### 5.6 Limites de ces mesures

- **Un seul profil d'API a été testé : 500 ms et 1 Ko.** Les API réelles répondent en plus d'une seconde, ce qui est défavorable à Java en configuration Tomcat.
- **Il n'y a eu qu'un run par cas.** Les écarts inférieurs à 5 % (par exemple pour le disjoncteur) sont à confirmer.
- **Java n'a pas eu de vrai warm-up** : ses premiers paliers sont surestimés en CPU.
- **Le request de 100 m ne reflète pas la réalité** : les pods consomment 1 cœur ou plus. Sur un nœud chargé, les résultats seraient moins bons.

---

## 6. Verdict

| Question | Réponse | Preuve |
|---|---|---|
| Node est-il plus lent que Java ? | **Non.** Node optimisé tient environ 1,5 fois plus par pod. | cas 9 contre cas 6 |
| Pourquoi le BFF Node actuel est-il moins bon ? | Framework interne (~1,5 ms) et lib HTTP interne (~2 ms) | cas 1, 3, 7 |
| Quel client HTTP choisir ? | **undici `request()`** | ~1 ms, contre 2 ms (lib) et 2,5 ms (`fetch`) |
| Faut-il garder le disjoncteur ? | **Oui** | ~0,2 ms par requête |
| Que faire du framework interne ? | Le profiler et l'alléger, ou le contourner sur les routes critiques | jusqu'à ×2,75 de capacité |
| Quelle est la limite de chaque techno ? | Node : le CPU (on ajoute des pods). Java : les threads (sensible à la latence). | cas 6 et 9 |
| Comment dimensionner un pod Node ? | Request d'environ 1000 m, 256 à 384 Mo, replicas = pointe ÷ 400 | cas 9 |

---

## 7. Prochaines étapes

1. **Rejouer les cas 6 et 9 avec des API à 1 s et 2 s**, et ajouter **Java avec virtual threads** (`spring.threads.virtual.enabled=true`). C'est le test décisif, car il correspond aux vraies API du SI.
2. **Profiler le framework interne** (`/bench/profile` sur `/fake-nothing`) pour identifier précisément ce qui coûte 1,5 ms par requête.
3. **Remplacer la lib HTTP interne par undici**, ou faire évoluer la lib pour qu'elle repose sur `undici.request()`.
