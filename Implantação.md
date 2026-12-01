<h1><span>Deploy no Render</span></h1><h2><span>Monitoramento Hidrológico Fullstack</span></h2><p><span>Guia de publicação do frontend React + Vite, backend Django REST Framework e banco PostgreSQL no Render.</span></p><div><hr></div><h2><span>1. Arquitetura de publicação</span></h2><p><span>A aplicação utiliza uma arquitetura cliente-servidor, com frontend e backend publicados como serviços independentes.</span></p>
Serviço | Tecnologia | Hospedagem
-- | -- | --
Frontend | React + TypeScript + Vite | Render Static Site
Backend | Python + Django REST Framework | Render Web Service
Banco de dados | PostgreSQL | Render PostgreSQL

<div><hr></div><h2><span>14. Checklist final de publicação</span></h2><h3><span>Backend</span></h3><ul><li><span><input type="checkbox" disabled=""></span><div><p><span>Dependências de produção no </span><code><span>requirements.txt</span></code><span>.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><code><span>DATABASE_URL</span></code><span> com fallback SQLite.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>WhiteNoise configurado.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><code><span>STATIC_ROOT</span></code><span> e </span><code><span>STORAGES</span></code><span> configurados.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><code><span>DJANGO_SECRET_KEY</span></code><span> definida no Render.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><code><span>DJANGO_DEBUG=False</span></code><span>.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><code><span>DJANGO_ALLOWED_HOSTS</span></code><span> com o domínio do backend.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>CORS configurado para o domínio do frontend.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Web Service publicado sem erros.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Migrations aplicadas.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>PostgreSQL conectado.</span></p></div></li></ul><h3><span>Banco de dados</span></h3><ul><li><span><input type="checkbox" disabled=""></span><div><p><span>PostgreSQL criado no Render.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Internal Database URL configurada no backend.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>External Database URL utilizada na carga local.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Arquivos CSV gerados.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Importação concluída.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Registros conferidos no banco.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Superusuário criado, se necessário.</span></p></div></li></ul><h3><span>Frontend</span></h3><ul><li><span><input type="checkbox" disabled=""></span><div><p><span>Static Site criado.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Root Directory configurado como </span><code><span>frontend</span></code><span>.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Build Command configurado.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Publish Directory configurado como </span><code><span>dist</span></code><span>.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><code><span>VITE_API_BASE_URL</span></code><span> aponta para o backend.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Rewrite SPA configurado, se necessário.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Frontend publicado sem erros.</span></p></div></li></ul><h3><span>Validação final</span></h3><ul><li><span><input type="checkbox" disabled=""></span><div><p><span>API de estações responde.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Swagger abre corretamente.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>CORS permite o consumo da API.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Painel carrega os dados.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Gráficos e indicadores funcionam.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Navegação e atualização das rotas funcionam.</span></p></div></li></ul><div><hr></div><h2><span>15. Referências</span></h2><ul><li><p><a href="https://github.com/vitorhngo/monitoramento-hidrologico-fullstack"><span>Repositório do projeto</span></a></p></li><li><p><a href="https://render.com/docs/deploy-django"><span>Render: Django</span></a></p></li><li><p><a href="https://render.com/docs/static-sites"><span>Render: Static Sites</span></a></p></li><li><p><a href="https://render.com/docs/databases"><span>Render: PostgreSQL</span></a></p></li><li><p><a href="https://www.django-rest-framework.org/"><span>Django REST Framework</span></a></p></li><li><p><a href="https://vite.dev/"><span>Vite</span></a></p></li></ul><p><strong><span>Princípio operacional:</span></strong><span> o frontend utiliza a URL pública do backend para consumir a API; o backend utiliza a URL interna do PostgreSQL no Render; e a carga inicial executada localmente utiliza a URL externa do mesmo banco.</span></p># Deploy no Render

## Monitoramento Hidrológico Fullstack

Guia de publicação do frontend React + Vite, backend Django REST Framework e banco PostgreSQL no Render.

---

## 1. Arquitetura de publicação

A aplicação utiliza uma arquitetura cliente-servidor, com frontend e backend publicados como serviços independentes.

| Serviço | Tecnologia | Hospedagem |
|---|---|---|
| Frontend | React + TypeScript + Vite | Render Static Site |
| Backend | Python + Django REST Framework | Render Web Service |
| Banco de dados | PostgreSQL | Render PostgreSQL |

### Fluxo de comunicação

```mermaid
flowchart TD
    A[Usuário] --> B[Frontend React]
    B -->|Requisições HTTP / JSON| C[API REST]
    C --> D[Django REST Framework]
    D --> E[Models e ORM]
    E --> F[(PostgreSQL)]
    F --> E
    E --> D
    D --> C
    C --> B
```

### Estrutura do repositório

```text
monitoramento-hidrologico-fullstack/
│
├── backend/
│   ├── api/
│   ├── setup/
│   ├── manage.py
│   ├── requirements.txt
│   └── .env
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.ts
│   ├── .env
│   └── .env.example
│
└── README.md
```

---

## 2. Preparação do backend

### 2.1. Ativar o ambiente virtual

Entre na pasta do backend:

```bash
cd backend
source venv/bin/activate
```

Se o ambiente virtual estiver na raiz do repositório:

```bash
source ../venv/bin/activate
```

### 2.2. Instalar dependências

```bash
python -m pip install -r requirements.txt
```

Garanta que as dependências de produção estejam no `requirements.txt`:

```text
psycopg[binary]
gunicorn
whitenoise
django-cors-headers
```

- `psycopg`: conexão com PostgreSQL.
- `gunicorn`: servidor WSGI de produção.
- `whitenoise`: disponibilização de arquivos estáticos.
- `django-cors-headers`: controle de acesso entre origens diferentes.

Não substitua as demais dependências existentes por essa lista reduzida.

### 2.3. Configuração do banco de dados

No arquivo `backend/setup/settings.py`:

```python
DATABASES = {
    "default": env.db(
        "DATABASE_URL",
        default=f"sqlite:///{BASE_DIR / 'db.sqlite3'}",
    )
}
```

| Ambiente | Banco utilizado |
|---|---|
| Desenvolvimento local | SQLite |
| Produção no Render | PostgreSQL |

A ausência de `DATABASE_URL` permite utilizar SQLite localmente.

---

## 3. Configuração de produção do Django

### 3.1. Variáveis de ambiente

| Variável | Desenvolvimento | Produção |
|---|---|---|
| `DJANGO_SECRET_KEY` | Chave local | Chave secreta de produção |
| `DJANGO_DEBUG` | `True` | `False` |
| `DJANGO_ALLOWED_HOSTS` | `localhost,127.0.0.1` | Domínio do backend |
| `DATABASE_URL` | Ausente para SQLite | Internal Database URL |

O arquivo `.env` local deve permanecer fora do Git.

O `.env.example` deve conter somente nomes e valores ilustrativos das variáveis.

### 3.2. Arquivos estáticos e WhiteNoise

No `settings.py`, configure o middleware logo após `SecurityMiddleware`:

```python
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "whitenoise.middleware.WhiteNoiseMiddleware",

    # Demais middlewares existentes.
]
```

Configure os arquivos estáticos:

```python
STATIC_URL = "/static/"
STATIC_ROOT = BASE_DIR / "staticfiles"

STORAGES = {
    "default": {
        "BACKEND": "django.core.files.storage.FileSystemStorage",
    },
    "staticfiles": {
        "BACKEND": "whitenoise.storage.CompressedManifestStaticFilesStorage",
    },
}
```

O comando `collectstatic` será executado durante o build do backend.

### 3.3. CORS: comunicação entre frontend e backend

Como os serviços possuem domínios diferentes, é necessário autorizar a origem do frontend.

Adicione `corsheaders` ao `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    # Aplicativos existentes.
    "corsheaders",
]
```

No `MIDDLEWARE`, adicione `CorsMiddleware` antes de `CommonMiddleware`:

```python
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "whitenoise.middleware.WhiteNoiseMiddleware",
    "corsheaders.middleware.CorsMiddleware",

    # Demais middlewares existentes.
    "django.middleware.common.CommonMiddleware",
]
```

Configure a origem autorizada:

```python
CORS_ALLOWED_ORIGINS = [
    "https://monitoramento-hidrologico-fullstack-1.onrender.com",
]
```

O endereço acima corresponde ao Static Site do frontend. Se o domínio mudar, atualize essa configuração.

**Diferença entre as configurações:**

- `DJANGO_ALLOWED_HOSTS`: domínios que podem acessar o backend.
- `CORS_ALLOWED_ORIGINS`: origens de frontend autorizadas a consumir a API.

---

## 4. Preparação do frontend

### 4.1. Variável de ambiente

O frontend utiliza:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000
```

No desenvolvimento local, ela aponta para o servidor Django.

No arquivo `frontend/.env.example`, mantenha o nome da variável como referência, sem credenciais.

### 4.2. URL da API em produção

No Static Site do Render, cadastre:

| Key | Value |
|---|---|
| `VITE_API_BASE_URL` | `https://monitoramento-hidrologico-fullstack.onrender.com` |

A URL deve apontar para o backend, sem acrescentar `/api` quando o código já adiciona esse caminho às requisições.

As variáveis `VITE_` são incorporadas ao frontend durante o build. Alterações exigem uma nova compilação e publicação.

### 4.3. Gerar build local

Na pasta do frontend:

```bash
cd frontend
npm install
npm run build
```

O Vite deve gerar:

```text
frontend/dist/
```

Essa pasta contém os arquivos estáticos publicados pelo Render.

---

## 5. Publicação do PostgreSQL

### 5.1. Criar o banco

No Dashboard do Render:

1. Selecione `New +`.
2. Escolha `PostgreSQL`.
3. Defina o nome do banco.
4. Escolha a mesma região do Web Service.
5. Aguarde o status `Available` ou `Ready`.

### 5.2. URLs de conexão

O Render fornece duas URLs:

| URL | Utilização |
|---|---|
| Internal Database URL | Backend hospedado no Render |
| External Database URL | Computador local |

O Web Service utiliza a URL interna do banco, preferencialmente na mesma região.

---

## 6. Criar e configurar o Web Service

O Web Service executa o Django e disponibiliza os endpoints da API.

No Dashboard:

1. Clique em `New +`.
2. Selecione `Web Service`.
3. Conecte o repositório GitHub.
4. Selecione a branch de publicação.
5. Escolha o runtime Python.

### 6.1. Configurações de build

Considerando a estrutura atual:

| Campo | Valor |
|---|---|
| Root Directory | `backend` |
| Build Command | `pip install -r requirements.txt && python manage.py collectstatic --noinput && python manage.py migrate` |
| Start Command | `gunicorn setup.wsgi:application` |

O `Root Directory` deve apontar para a pasta que contém `manage.py` e `requirements.txt`.

### 6.2. Variáveis de ambiente

Na seção `Environment` do Web Service:

| Key | Value |
|---|---|
| `DJANGO_SECRET_KEY` | Chave secreta de produção |
| `DJANGO_DEBUG` | `False` |
| `DJANGO_ALLOWED_HOSTS` | `monitoramento-hidrologico-fullstack.onrender.com` |
| `DATABASE_URL` | Internal Database URL do PostgreSQL |

O domínio em `DJANGO_ALLOWED_HOSTS` deve ser o hostname real do Web Service, sem protocolo ou caminho.

### 6.3. Verificar o deploy

Acompanhe `Events` e `Logs`.

Verifique se:

- As dependências foram instaladas.
- O `collectstatic` foi concluído.
- As migrations foram aplicadas.
- O Gunicorn iniciou sem erros.

---

## 7. Criar e configurar o Static Site

O frontend React é publicado separadamente do Django.

No Dashboard do Render:

1. Clique em `New +`.
2. Selecione `Static Site`.
3. Conecte o mesmo repositório GitHub.
4. Selecione a branch de publicação.

### 7.1. Configurações de publicação

| Campo | Valor |
|---|---|
| Root Directory | `frontend` |
| Build Command | `npm install && npm run build` |
| Publish Directory | `dist` |

### 7.2. Variável de ambiente

Na seção `Environment`, adicione:

| Key | Value |
|---|---|
| `VITE_API_BASE_URL` | `https://monitoramento-hidrologico-fullstack.onrender.com` |

Utilize o domínio real do Web Service.

### 7.3. Redirecionamento do React Router

Se a aplicação utiliza rotas no frontend, configure em `Redirects/Rewrites`:

| Campo | Valor |
|---|---|
| Source | `/*` |
| Destination | `/index.html` |
| Action | `Rewrite` |

Essa regra permite atualizar páginas internas, como `/painel`, sem receber 404 do servidor estático.

### 7.4. Publicação

Salve as configurações e aguarde o build.

O Render deverá gerar a pasta `dist` e publicar seu conteúdo como site estático.

---

## 8. Carga inicial dos dados no PostgreSQL

A carga inicial pode ser executada pelo computador local utilizando a External Database URL.

### 8.1. Gerar os arquivos CSV

Execute o script de geração de dados do projeto a partir do diretório correto.

O comando documentado originalmente é:

```bash
python scripts/seed.py
```

A geração dos CSVs não grava diretamente no banco.

Confirme os caminhos dos scripts na estrutura atual do backend antes de executar, pois os diretórios foram reorganizados.

### 8.2. Configurar a conexão externa

No Render:

1. Abra o PostgreSQL.
2. Acesse `Connect`.
3. Copie a `External Database URL`.

No terminal local, dentro de `backend/`:

```bash
export DATABASE_URL='COLE_A_EXTERNAL_DATABASE_URL'
```

Não publique essa URL, pois ela contém credenciais.

### 8.3. Confirmar a conexão

```bash
python manage.py shell -c "from django.db import connection; print(connection.vendor, connection.settings_dict.get('HOST'))"
```

O resultado deve indicar PostgreSQL.

### 8.4. Aplicar migrations e importar

```bash
python manage.py migrate
python manage.py import_csv
```

O comando `import_csv` deve corresponder ao nome efetivamente registrado no projeto.

Aguarde a conclusão da importação.

### 8.5. Retornar ao SQLite local

Após concluir a carga:

```bash
unset DATABASE_URL
```

A configuração volta a utilizar SQLite, desde que o fallback esteja ativo.

---

## 9. Criar o superusuário Django

Para criar o usuário administrador no PostgreSQL de produção, configure temporariamente a conexão externa:

```bash
export DATABASE_URL='COLE_A_EXTERNAL_DATABASE_URL'
```

Depois:

```bash
python manage.py migrate
python manage.py createsuperuser
```

O usuário será criado no PostgreSQL remoto.

Após concluir:

```bash
unset DATABASE_URL
```

A administração ficará disponível em:

```text
https://SEU-BACKEND.onrender.com/admin/
```

---

## 10. Validar a publicação

### 10.1. Endereços dos serviços

| Serviço | Endereço |
|---|---|
| Frontend | `https://monitoramento-hidrologico-fullstack-1.onrender.com` |
| Backend | `https://monitoramento-hidrologico-fullstack.onrender.com` |

### 10.2. Testar os endpoints

As rotas da API utilizam `trailing_slash=False`, portanto não devem receber barra final.

| Recurso | Endpoint |
|---|---|
| Estações | `/api/stations` |
| Resumo | `/api/stations/EST-01/summary` |
| Série de nível | `/api/stations/EST-01/series?metric=level&hours=24` |
| Série de chuva | `/api/stations/EST-01/series?metric=rain&hours=24` |
| Swagger | `/api/docs/` |
| Schema OpenAPI | `/api/schema/` |
| Administração | `/admin/` |

### 10.3. Verificar o frontend

Acesse:

```text
https://monitoramento-hidrologico-fullstack-1.onrender.com
```

Teste:

- Página inicial.
- Painel de monitoramento.
- Listagem das estações.
- Indicadores de nível e chuva.
- Gráficos históricos.
- Navegação entre páginas.
- Atualização direta da rota `/painel`.

### 10.4. Verificar CORS

Abra as ferramentas do navegador (`F12`) e consulte a aba `Console`.

O frontend deve conseguir consumir a API sem apresentar:

```text
No 'Access-Control-Allow-Origin' header
```

Se esse erro aparecer, confira:

1. Se `django-cors-headers` está no `requirements.txt`.
2. Se `corsheaders` está em `INSTALLED_APPS`.
3. Se `CorsMiddleware` está antes de `CommonMiddleware`.
4. Se `CORS_ALLOWED_ORIGINS` contém a origem exata do Static Site.
5. Se o backend foi publicado novamente após a alteração.

### 10.5. Verificar os dados

Uma resposta `200 OK` com `[]` significa que a API respondeu, mas não encontrou registros.

Nesse caso, verifique:

- Se a importação foi concluída.
- Se as tabelas possuem registros.
- Se o Web Service utiliza a Internal Database URL do mesmo PostgreSQL populado pela conexão externa.

Um 404 na raiz do backend (`/`) não significa necessariamente falha no deploy. A API pode estar funcionando normalmente em `/api/stations`.

---

## 11. Testes antes da publicação

No ambiente local, com SQLite:

```bash
python manage.py check
python manage.py migrate
python manage.py test
python manage.py collectstatic --noinput
```

No frontend:

```bash
npm install
npm run build
```

Verifique se os comandos terminam sem erros antes de enviar as alterações.

---

## 12. Fluxo de atualização da aplicação

Após modificar o código:

1. Realizar as alterações localmente.
2. Executar os testes do backend.
3. Executar o build do frontend.
4. Conferir as variáveis de ambiente.
5. Fazer commit e push para a branch conectada ao Render.
6. Acompanhar o deploy do serviço afetado.
7. Validar os endpoints e a interface no navegador.

Exemplo:

```bash
git status
git add .
git commit -m "chore: atualiza aplicação"
git push origin main
```

O Render executará um novo deploy automaticamente quando a integração com o GitHub estiver configurada para a branch enviada.

---

## 13. Solução de problemas

| Sintoma | Causa provável | Verificação |
|---|---|---|
| `404 Not Found` na raiz do backend | Não existe rota `/` | Testar `/api/stations` |
| `404` ao atualizar `/painel` | Regra SPA ausente | Configurar Rewrite para `/index.html` |
| `Failed to fetch` | Falha na comunicação com a API | Conferir URL, CORS e disponibilidade do backend |
| Erro de CORS | Origem não autorizada | Conferir `CORS_ALLOWED_ORIGINS` |
| `DisallowedHost` | Domínio ausente em `ALLOWED_HOSTS` | Corrigir `DJANGO_ALLOWED_HOSTS` |
| `No module named psycopg` | Driver ausente | Adicionar `psycopg[binary]` |
| `gunicorn: command not found` | Gunicorn ausente | Adicionar `gunicorn` |
| CSS ou JS não carregam no Django | Arquivos estáticos não coletados | Conferir WhiteNoise e `collectstatic` |
| API retorna `[]` | Banco vazio ou banco incorreto | Conferir importação e conexão |
| Erro de conexão PostgreSQL | URL incorreta ou banco indisponível | Conferir `DATABASE_URL` |
| `No such table` | Migrations não aplicadas | Executar `python manage.py migrate` |
| Frontend continua usando localhost | Variável não incorporada no build | Conferir `VITE_API_BASE_URL` e republicar |

---

## 14. Checklist final de publicação

### Backend

- [ ] Dependências de produção no `requirements.txt`.
- [ ] `DATABASE_URL` com fallback SQLite.
- [ ] WhiteNoise configurado.
- [ ] `STATIC_ROOT` e `STORAGES` configurados.
- [ ] `DJANGO_SECRET_KEY` definida no Render.
- [ ] `DJANGO_DEBUG=False`.
- [ ] `DJANGO_ALLOWED_HOSTS` com o domínio do backend.
- [ ] CORS configurado para o domínio do frontend.
- [ ] Web Service publicado sem erros.
- [ ] Migrations aplicadas.
- [ ] PostgreSQL conectado.

### Banco de dados

- [ ] PostgreSQL criado no Render.
- [ ] Internal Database URL configurada no backend.
- [ ] External Database URL utilizada na carga local.
- [ ] Arquivos CSV gerados.
- [ ] Importação concluída.
- [ ] Registros conferidos no banco.
- [ ] Superusuário criado, se necessário.

### Frontend

- [ ] Static Site criado.
- [ ] Root Directory configurado como `frontend`.
- [ ] Build Command configurado.
- [ ] Publish Directory configurado como `dist`.
- [ ] `VITE_API_BASE_URL` aponta para o backend.
- [ ] Rewrite SPA configurado, se necessário.
- [ ] Frontend publicado sem erros.

### Validação final

- [ ] API de estações responde.
- [ ] Swagger abre corretamente.
- [ ] CORS permite o consumo da API.
- [ ] Painel carrega os dados.
- [ ] Gráficos e indicadores funcionam.
- [ ] Navegação e atualização das rotas funcionam.

---

## 15. Referências

- [[Repositório do projeto](https://github.com/vitorhngo/monitoramento-hidrologico-fullstack)](https://github.com/vitorhngo/monitoramento-hidrologico-fullstack)
- [[Render: Django](https://render.com/docs/deploy-django)](https://render.com/docs/deploy-django)
- [[Render: Static Sites](https://render.com/docs/static-sites)](https://render.com/docs/static-sites)
- [[Render: PostgreSQL](https://render.com/docs/databases)](https://render.com/docs/databases)
- [[Django REST Framework](https://www.django-rest-framework.org/)](https://www.django-rest-framework.org/)
- [[Vite](https://vite.dev/)](https://vite.dev/)

**Princípio operacional:** o frontend utiliza a URL pública do backend para consumir a API; o backend utiliza a URL interna do PostgreSQL no Render; e a carga inicial executada localmente utiliza a URL externa do mesmo banco.