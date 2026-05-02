# 🐳 WordPress com Docker Compose

Ambiente local de desenvolvimento WordPress com MySQL, totalmente configurado via Docker Compose.

---

## 📋 Pré-requisitos

- [Docker](https://www.docker.com/products/docker-desktop) instalado
- [Docker Compose](https://docs.docker.com/compose/) instalado (já incluso no Docker Desktop)

---

## 🚀 Como usar

### Subir os containers

```bash
docker-compose up
```

> Use a flag `-d` para rodar em segundo plano (modo *detached*):
```bash
docker-compose up -d
```

### Acessar o WordPress

Após subir, acesse no navegador:

```
http://localhost:81
```

### Parar os containers

```bash
docker-compose down
```

> Para parar **e remover os volumes** (apaga os dados do banco):
```bash
docker-compose down -v
```

### Ver os logs

```bash
docker-compose logs
```

> Apenas de um serviço específico:
```bash
docker-compose logs wordpress
docker-compose logs db
```

### Verificar containers em execução

```bash
docker-compose ps
```

---

## 🔄 Reinicialização automática de containers

Para configurar um container para reiniciar automaticamente em caso de falha ou após reinício do sistema, adicione a política `restart` no serviço desejado:

```yaml
services:
  wordpress:
    restart: always      # sempre reinicia
    # restart: on-failure  # reinicia só se sair com erro
    # restart: unless-stopped  # reinicia sempre, exceto se parado manualmente
```

---

## 📊 Status e manutenção de containers

### Ver o status detalhado dos containers

```bash
docker-compose ps
```

### Inspecionar um container específico

```bash
docker inspect docker-compose-curso-wordpress-1
```

### Acessar o terminal de um container em execução

```bash
docker-compose exec wordpress bash
docker-compose exec db bash
```

### Reconstruir as imagens (após alterações no Compose)

```bash
docker-compose up --build
```

### Remover containers parados, imagens e volumes não utilizados

```bash
docker system prune
```

> Adicione `-a` para remover também imagens não usadas por nenhum container:
```bash
docker system prune -a
```

---

## 🗂️ Estrutura esperada do projeto

```
.
├── docker-compose.yaml
├── config/
│   └── php.conf.uploads.ini   # Configurações de upload do PHP
└── wp-app/                    # Arquivos do WordPress (gerado automaticamente)
```

> A pasta `wp-app/` é criada automaticamente pelo container na primeira execução.

---

## ⚙️ Explicação do `docker-compose.yaml`

### Serviço `db` — Banco de dados MySQL

```yaml
db:
  image: mysql:5.7.22
  command: mysqld --default_authentication_plugin=mysql_native_password
```

Usa a imagem oficial do MySQL 5.7.22. O comando `--default_authentication_plugin=mysql_native_password` garante compatibilidade com o WordPress, que não suporta o método de autenticação padrão do MySQL 8+.

```yaml
  environment:
    TZ: America/Sao_Paulo
    MYSQL_USER: root
    MYSQL_ROOT_PASSWORD: root
    MYSQL_DATABASE: wordpress
```

Define o fuso horário, o usuário, a senha do root e cria automaticamente o banco `wordpress` na inicialização.

```yaml
  ports:
    - "3308:3306"
```

Mapeia a porta interna `3306` do MySQL para a porta `3308` do host. Isso permite conectar com ferramentas externas (ex: DBeaver, MySQL Workbench) em `localhost:3308`, evitando conflito caso você já tenha MySQL instalado localmente.

---

### Serviço `wordpress`

```yaml
wordpress:
  image: wordpress:latest
```

Usa a imagem oficial mais recente do WordPress (Apache + PHP inclusos).

```yaml
  volumes:
    - ./config/php.conf.uploads.ini:/usr/local/etc/php/conf.d/uploads.ini
    - ./wp-app:/var/www/html
```

Dois volumes são montados:
- O arquivo de configuração do PHP para ajustar limites de upload é mapeado para dentro do container.
- A pasta `wp-app/` local é sincronizada com o diretório raiz do WordPress no container, permitindo editar os arquivos diretamente no host.

```yaml
  environment:
    TZ: America/Sao_Paulo
    WORDPRESS_DB_HOST: db
    WORDPRESS_DB_NAME: wordpress
    WORDPRESS_DB_USER: root
    WORDPRESS_DB_PASSWORD: root
```

Configura a conexão do WordPress com o banco. `WORDPRESS_DB_HOST: db` usa o nome do serviço como hostname — o Docker resolve isso automaticamente via rede interna.

```yaml
  ports:
    - "81:80"
```

Expõe o WordPress na porta `81` do host. Acesse em `http://localhost:81`.

```yaml
  depends_on:
    - db
```

Garante que o container do banco sobe antes do WordPress.

---

### Rede

```yaml
networks:
  wordpress-network:
    driver: bridge
```

Cria uma rede isolada do tipo bridge para que os containers `db` e `wordpress` se comuniquem entre si pelo nome do serviço, sem expor essa comunicação para outras redes do Docker.

---

## 🔑 Credenciais padrão

| Serviço   | Usuário | Senha | Porta        |
|-----------|---------|-------|--------------|
| MySQL     | root    | root  | 3308 (host)  |
| WordPress | —       | —     | 81 (host)    |

> ⚠️ Essas credenciais são apenas para desenvolvimento local. Nunca use em produção.
