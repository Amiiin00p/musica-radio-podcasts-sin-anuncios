# Música, radio y podcasts sin anuncios ni interrupciones

Proyecto Intermodular · 1º CFGS ASIR · IES El Caminàs

**Autores:** Alex Serra Valles ([@serra2008](https://github.com/serra2008)) y Amin El Haki ([@Amiiin00p](https://github.com/Amiiin00p))

## Elevator pitch

**Música, radio y podcasts sin anuncios** es una plataforma de streaming propia para quien escucha música a diario y no quiere anuncios ni suscripciones. Permite escuchar todo sin interrupciones ni ceder datos personales. A diferencia de Spotify, **funciona en un servidor propio: sin anuncios y con los datos en casa.**

## Producto mínimo viable (versión 1.0)

1. **Servidor base:** Ubuntu Server 24.04 LTS con Docker Compose, IP fija y acceso SSH solo con clave y solo desde la red local.
2. **Música y radio:** contenedor Navidrome con usuarios y roles (administrador y oyente), emisoras de radio por Internet y acceso desde el móvil mediante la API Subsonic.
3. **Podcasts:** contenedor Audiobookshelf con suscripción por RSS y descarga automática de episodios.
4. **Acceso externo seguro:** proxy inverso Nginx Proxy Manager con certificados HTTPS de Let's Encrypt, firewall UFW con solo los puertos `80` y `443` abiertos, y Fail2ban.
5. **Copias y control:** script en Bash con `rsync`, programado con `cron` cada noche hacia otro disco, con prueba de restauración. Uptime Kuma comprueba los servicios y avisa por correo si uno se cae.

## Origen del contenido

- **Música:** solo canciones con licencia Creative Commons (Jamendo, Free Music Archive, Internet Archive). Apuntamos la licencia de cada una.
- **Podcasts:** podcasts públicos y gratuitos, desde su RSS oficial.
- **Radio:** enlaces a la emisión oficial de emisoras públicas.
- La música personal de cada usuario se queda en su móvil y nunca pasa por el servidor.

## Tecnologías

| Parte | Herramienta |
|---|---|
| Sistema operativo | Ubuntu Server 24.04 LTS |
| Contenedores | Docker y Docker Compose |
| Música y radio | Navidrome |
| Podcasts | Audiobookshelf |
| Proxy y HTTPS | Nginx Proxy Manager y Let's Encrypt |
| Seguridad | UFW y Fail2ban |
| Copias | rsync y cron |
| Monitorización | Uptime Kuma |

## Ampliaciones para el futuro

- Paneles de monitorización con gráficas (Grafana y Prometheus)
- Radio propia con programación (AzuraCast)
- Acceso por VPN (WireGuard)
- Inicio de sesión único (Authelia)
- Copias de seguridad en la nube

## Enlaces

- Tablero Kanban: [Trello](https://trello.com/b/7EtmJk1p/musica-radio-y-podcasts-sin-anuncios-ni-interrupciones)
- Elevator pitch: [Notion](https://wakeful-quit-d47.notion.site/M-sica-radio-y-podcasts-sin-anuncios-ni-interrupciones-413c4248d52280b58466f8366e181f4b)
