# Date Guiado

Aplicação web estática leve com experiência interativa em página única e suporte a deploy em container via Docker.

## Stack

- **Frontend**: HTML5 (`index.html`)
- **Infraestrutura**: Docker (`Dockerfile`)

## Como Executar com Docker

```bash
docker build -t date-guiado .
docker run -p 8080:80 date-guiado
```