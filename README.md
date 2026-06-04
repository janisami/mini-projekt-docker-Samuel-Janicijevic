# Mini-Projekt: NGINX Docker Image auf AWS

## Beschreibung
Eigenes NGINX-Docker-Image, deployed auf AWS EC2, erreichbar auf Port 8080.

## Voraussetzungen
- Docker installiert
- AWS EC2 Instanz läuft

## Starten
```bash
docker build -t mein-nginx-image .
docker run -d -p 8080:80 mein-nginx-image
```

## Autor
Samuel Janicijevic
