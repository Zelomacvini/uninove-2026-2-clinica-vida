## O caminho de uma requisição

```mermaid
sequenceDiagram
    participant N as Navegador do paciente
    participant D as Servidor DNS
    participant S as Servidor da Clínica Vida+
    N->>D: clinicavidamais.com.br?
    D-->>N: 203.0.113.42
    N->>S: conexão TCP e TLS na porta 443
    N->>S: GET /consultas/agendar
    S-->>N: 200 OK, HTML da agenda
```
    ##evidência do DNS
    
    Server:         127.0.0.53
    Address:        127.0.0.53#53

    Non-authoritative answer:
    Name:   github.com
    Address: 140.82.112.4

    #evidência do HTTPS

    GET	github.com	200 OK	HTML principal
    GET	fluidicon.png	200 OK	Imagem PNG
    GET	favicon.svg	200 OK	Imagem SVG
    POST	stats	200 OK	Requisição de API

