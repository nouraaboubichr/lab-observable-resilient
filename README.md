# Lab — Microservices observables et résilients

## Prérequis
- JDK 21
- Maven 3.9+
- Docker Desktop / Docker Engine avec Docker Compose v2

## Démarrage avec Docker
À la racine du projet :

```bash
docker compose up -d --build
docker compose ps
```

Vérifier les services :

```bash
curl http://localhost:8082/actuator/health
curl http://localhost:8081/actuator/health
curl http://localhost:8083/actuator/health
curl http://localhost:8084/actuator/health
```

## Créer et emprunter un livre

```bash
curl -X POST http://localhost:8081/api/books -H "Content-Type: application/json" -d '{"title":"Dune","author":"Herbert","stock":3}'
curl http://localhost:8083/api/books
curl -X POST http://localhost:8081/api/books/1/borrow
```

## Vérifier les 3 instances

```bash
curl http://localhost:8081/api/debug/instance
curl http://localhost:8083/api/debug/instance
curl http://localhost:8084/api/debug/instance
```

## Tester le fallback
Arrêter temporairement le service de prix :

```bash
docker compose stop pricing-service
curl -X POST http://localhost:8081/api/books/1/borrow
docker compose start pricing-service
```

Si le stock est positif, l'emprunt continue et le prix de secours est `0.0`.

## Persistance MySQL
```bash
docker compose down
docker compose up -d
curl http://localhost:8081/api/books
```

Le volume `mysql_data` conserve les données. Pour supprimer aussi les données :
`docker compose down -v`.

## Démarrage local sans Docker
Terminal 1 :
```bash
cd pricing-service
mvn spring-boot:run
```

Terminal 2 :
```bash
cd book-service
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

Le service book utilise alors H2 en mémoire.
