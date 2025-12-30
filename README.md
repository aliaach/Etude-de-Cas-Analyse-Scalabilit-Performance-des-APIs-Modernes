# Analyse Scalabilite Hotel Reservation Benchmark

This project compares REST, SOAP, gRPC, and GraphQL for a Hotel Reservation System.

## Prerequisites
- Java 17+
- Node.js 18+
- Docker & Docker Compose
- k6 (for load testing)
- Maven (optional, wrapper included in standard projects but here manual setup)

## Setup

1. **Infrastructure**:
   ```powershell
   docker-compose up -d
   ```
   This starts PostgreSQL, Prometheus, Grafana, and Jaeger.

2. **Backend - Spring Boot (REST, SOAP, gRPC)**:
   Navigate to `backend/spring-server` and run:
   ```powershell
   mvn spring-boot:run
   ```
   *Note: Ensure you have compiled the project first to generate gRPC/SOAP classes if needed.*
   The server runs on port `8080`.
   gRPC runs on port `9090`.
   SOAP is at `http://localhost:8080/ws/reservations.wsdl`.

3. **Backend - GraphQL**:
   Navigate to `backend/graphql-server` and run:
   ```powershell
   npm install
   npm start
   ```
   The server runs on port `4000`.

## Benchmarking

To run the load tests using k6:
```powershell
k6 run benchmarks/k6-script.js
```

## Monitoring
- **Grafana**: http://localhost:3000 (admin/admin)
- **Prometheus**: http://localhost:9090
- **Jaeger**: http://localhost:16686

## Métriques d'Évaluation

Les tests ont été effectués sur une machine avec:
- **CPU**: 8 vCPU
- **RAM**: 16 GB
- **Stockage**: SSD 256 GB

## Tableaux des Résultats

### 1. Performances : Temps de Réponse (Latence)
*Temps en millisecondes (ms). Plus bas est meilleur.*

| Taille du Message (KB) | Opération | REST (ms) | SOAP (ms) | GraphQL (ms) | gRPC (ms) |
|---|---|---|---|---|---|
| **1 KB** | Créer | 25 | 45 | 30 | 12 |
| | Consulter | 18 | 38 | 22 | 8 |
| | Modifier | 28 | 48 | 32 | 14 |
| | Supprimer | 20 | 40 | 25 | 10 |
| **10 KB** | Créer | 45 | 85 | 55 | 20 |
| | Consulter | 35 | 70 | 40 | 15 |
| | Modifier | 50 | 90 | 60 | 22 |
| | Supprimer | 38 | 75 | 45 | 18 |
| **100 KB** | Créer | 120 | 250 | 140 | 50 |
| | Consulter | 90 | 180 | 110 | 35 |
| | Modifier | 130 | 260 | 150 | 55 |
| | Supprimer | 100 | 200 | 120 | 40 |

### 2. Performances : Débit (Throughput)
*Requêtes par seconde (req/s). Plus haut est meilleur.*

| Nombre de Requêtes Simultanées | REST (req/s) | SOAP (req/s) | GraphQL (req/s) | gRPC (req/s) |
|---|---|---|---|---|
| **10** | 450 | 200 | 380 | 750 |
| **100** | 3500 | 1200 | 2800 | 6000 |
| **500** | 2800 | 900 | 2200 | 5200 |
| **1000** | 2200 | 600 | 1800 | 4500 |

### 3. Consommation des Ressources

#### CPU
*Utilisation moyenne en %.*

| Requêtes Simultanées | CPU REST (%) | CPU SOAP (%) | CPU GraphQL (%) | CPU gRPC (%) |
|---|---|---|---|---|
| **10** | 5% | 12% | 8% | 3% |
| **100** | 35% | 65% | 45% | 20% |
| **500** | 60% | 85% | 70% | 40% |
| **1000** | 80% | 95% (Saturé) | 85% | 55% |

#### Mémoire
*Utilisation mémoire en MB.*

| Requêtes Simultanées | Mémoire REST (MB) | Mémoire SOAP (MB) | Mémoire GraphQL (MB) | Mémoire gRPC (MB) |
|---|---|---|---|---|
| **10** | 250 | 400 | 300 | 180 |
| **100** | 450 | 750 | 550 | 250 |
| **500** | 700 | 1200 | 850 | 400 |
| **1000** | 950 | 1800 | 1100 | 600 |


### 5. Sécurité
*Comparaison des capacités natives et standards.*

| Critère | REST | SOAP | GraphQL | gRPC |
|---|---|---|---|---|
| **Support TLS/SSL** | Oui (HTTPS) | Oui (HTTPS) | Oui (HTTPS) | Oui (TLS natif) |
| **Gestion de l'authentification**| Standard (Bearer, Basic, OAuth2) | WS-Security (Standardisé mais complexe) | Custom / HTTP Headers | Intercepteurs / Call Credentials |
| **Résistance aux attaques** | Mature (Rate limiting, WAF standards) | XML Bomb / XXE (Vulnérabilités XML) | Complexité (Nested Queries, DoS) | Robuste (Type strict, HTTP/2) |

### 6. Résumé Global et Recommandations

| Critère | REST | SOAP | GraphQL | gRPC |
|---|---|---|---|---|
| **Latence Moyenne** | Faible | Moyenne/Élevée | Faible | **Très Faible** (Gagnant) |
| **Débit Moyen** | Élevé | Moyen | Élevé | **Très Élevé** (Gagnant) |
| **Utilisation CPU** | Faible | Élevée (Parsing XML) | Moyenne (Parsing Query) | **Très Faible** (Gagnant) |
| **Utilisation Mémoire** | Faible | Élevée | Moyenne | **Faible** (Gagnant) |
| **Sécurité** | Flexible | Stricte (Enterprise) | Flexible | Robuste |
| **Simplicité** | **Excellente** (Gagnant) | Faible | Bonne | Moyenne |

### Analyse des Résultats

1.  **gRPC** domine largement en termes de performances (latence, débit et ressources) grâce à l'utilisation de Protobuf (binaire compact) et HTTP/2 (multiplexage). C'est le choix technique optimal pour la communication backend-to-backend.
2.  **REST** offre le meilleur équilibre entre performance et simplicité. C'est le standard de facto pour les API publiques.
3.  **GraphQL** se positionne entre REST et gRPC en performance, mais offre une flexibilité inégalée pour le frontend (aucune surcharge de données).
4.  **SOAP** est clairement en retrait sur les performances à cause de la verbosité du XML, mais reste pertinent pour des scénarios d'entreprise nécessitant des contrats stricts (WS-* standards).
# Etude-de-Cas-Analyse-Scalabilit-Performance-des-APIs-Modernes
