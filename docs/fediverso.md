# Arquitectura Técnica del Fediverso: Protocolos y Datos

Detrás de la interfaz de usuario de servicios como Mastodon o Lemmy, existe una robusta arquitectura de red basada en estándares abiertos aprobados por el consorcio internacional de la web.

---

## 1. El Protocolo Standard: ActivityPub

La federación e interoperabilidad entre plataformas completamente distintas (como comentar una foto de Pixelfed desde una cuenta de Mastodon) ocurre gracias a **ActivityPub**, un protocolo estandarizado por el *World Wide Web Consortium* (W3C).

!!! info "Intercambio tipo Correo Electrónico"
    ActivityPub funciona bajo una lógica muy similar a la del correo electrónico tradicional. No importa si usas Outlook o Gmail, ambos se entienden porque usan el protocolo SMTP; en el Fediverso ocurre igual gracias a las API abiertas de ActivityPub.

---

## 2. Flujo de una Publicación Inter-Servicio (Diagrama Mermaid)

El siguiente modelo describe la secuencia técnica que ocurre cuando un usuario de una instancia de microblogging publica contenido y este es notificado y renderizado en una plataforma de foros de otra comunidad:

```mermaid
graph TD;
    U1[Usuario en Instancia Mastodon] -->|1. Crea Publicación| S_Origen[Servidor Origen A];
    S_Origen -->|2. Procesa Actor y Objeto| API[API de ActivityPub];
    API -->|3. Petición POST HTTP| S_Destino[Servidor Destino B - Nodo Lemmy];
    S_Destino -->|4. Inyecta en la Base de Datos| Feed[Feed Local de la Comunidad];
    Feed -->|5. Renderiza Contenido| U2[Usuario Final en Lemmy];