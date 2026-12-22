# Lab — Microservices observables et résilients

Projet Spring Boot composé de `book-service` (3 instances), `pricing-service` et MySQL.

## Prérequis
- Docker Desktop avec Docker Compose v2
- Pour lancer les scripts localement : Bash + curl (Linux/macOS/Git Bash) ou PowerShell 5.1+
- Java 21 et Maven 3.9+ uniquement pour le lancement hors Docker

## 1. Démarrer le stack
Depuis ce dossier :

```bash
docker compose up -d --build
docker compose ps
```

Vérifier les quatre API :

```bash
curl -s http://localhost:8082/actuator/health
curl -s http://localhost:8081/actuator/health
curl -s http://localhost:8083/actuator/health
curl -s http://localhost:8084/actuator/health
```

Chaque réponse doit contenir `"status":"UP"`. Ne lancez pas le test de charge si un service est indisponible.

## 2. Créer un livre de test et récupérer son ID

```bash
curl -i -X POST http://localhost:8081/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"TP-Concurrency","author":"Demo","stock":10}'
curl -s http://localhost:8081/api/books
```

Notez l'`id` du livre `TP-Concurrency` : il sera nommé `BOOK_ID` ci-dessous.

## 3. Faire un emprunt simple
Remplacez `BOOK_ID` par le vrai identifiant :

```bash
curl -i -X POST http://localhost:8081/api/books/BOOK_ID/borrow
```

Réponse attendue : HTTP 200, `stockLeft` diminué et `price` positif si pricing fonctionne.

## 4. Test de charge — Bash
Sous Linux/macOS/Git Bash :

```bash
chmod +x loadtest.sh
./loadtest.sh BOOK_ID 50
```

## 5. Test de charge — Windows PowerShell
Dans PowerShell, à la racine du projet :

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\loadtest.ps1 -BookId BOOK_ID -Requests 50
```

Avec un stock initial de 10 (et aucun emprunt préalable), résultat attendu : environ 10 réponses 200, 40 réponses 409 et 0 `Other`. Si vous avez déjà fait un emprunt simple, il restera environ 9 succès.

## 6. Vérifier que le stock n'est jamais négatif

```bash
curl -s http://localhost:8081/api/books
```

Le stock du livre doit être à 0, jamais inférieur à 0. Le repository utilise `PESSIMISTIC_WRITE` via `findByIdForUpdate()` et l'emprunt est transactionnel.

## 7. Tester le fallback lorsque pricing est arrêté
Arrêter pricing :

```bash
docker compose stop pricing-service
curl -s http://localhost:8082/actuator/health
```

Créer un second livre :

```bash
curl -X POST http://localhost:8081/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"TP-Fallback","author":"Demo","stock":10}'
curl -s http://localhost:8081/api/books
```

Repérez son ID, puis lancez 30 emprunts :

```bash
./loadtest.sh ID_FALLBACK 30
```

Sous PowerShell :

```powershell
.\loadtest.ps1 -BookId ID_FALLBACK -Requests 30
```

Attendu : environ 10 succès, 20 conflits et `price: 0.0` dans les réponses réussies. Redémarrer pricing :

```bash
docker compose start pricing-service
```

## 8. Observer Actuator et Resilience4j

```bash
curl -s http://localhost:8081/actuator/metrics
curl -s http://localhost:8081/actuator/metrics | grep -i resilience
```

PowerShell :

```powershell
(Invoke-RestMethod http://localhost:8081/actuator/metrics).names | Select-String resilience
```

Les noms disponibles dépendent des versions et des métriques effectivement enregistrées. Pour suivre les transitions du circuit breaker :

```bash
docker compose logs -f book-service-1
```

## 9. Instances et persistance

```bash
curl http://localhost:8081/api/debug/instance
curl http://localhost:8083/api/debug/instance
curl http://localhost:8084/api/debug/instance
```

Les données MySQL sont conservées dans le volume `mysql_data`. `docker compose down` conserve le volume ; `docker compose down -v` le supprime.

## Remarques
- Le test de concurrence doit être lancé sur un livre neuf avec stock 10 pour obtenir les chiffres théoriques 10/40.
- Le service de prix comporte aussi des échecs aléatoires : Retry/CircuitBreaker peuvent donc se déclencher ponctuellement même sans arrêt manuel.
- `Other` doit être diagnostiqué (healthcheck, ID du livre, logs, ports) et ne doit pas être compté comme un conflit normal de stock.
