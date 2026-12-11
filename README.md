# LuxMenu

Painel interno da Lux Sistemas: cadastro de clientes/contabilidades, fechamentos
mensais, escala de plantão, agenda/tarefas, chat interno, extração de certificado
digital e a central de vídeos tutoriais do LuxAuto.

Arquitetura, convenções e o fluxo de cadastro de vídeos estão no [`CLAUDE.md`](CLAUDE.md).

## Requisitos

- Node.js 24 (é a versão da produção; o `better-sqlite3` é compilado pra versão
  instalada, então rodar `npm install` de novo se trocar a versão do Node)
- Git

## Rodar localmente

```
npm install
npm start                 # http://localhost:3000
```

Banco novo começa vazio: as migrations de `server/migrations/` rodam sozinhas no
primeiro boot. Pra criar o primeiro login:

```
node server/seed/criar_admin.js "Nome Completo" usuario senha
```

Ambiente de teste com cópia dos dados reais, sem risco pra produção:

```
npm run clonar-teste      # copia data/ -> data-teste/
npm run start:teste       # http://localhost:3001
```

## Variáveis de ambiente

| Variável         | Padrão   | Uso |
|------------------|----------|-----|
| `SESSION_SECRET` | (fraco, fixo no código) | **Obrigatório em produção.** Gerar com `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |
| `PORT`           | `3000`   | Porta HTTP |
| `DATA_DIR`       | `data/`  | Pasta do banco e dos arquivos enviados |

O projeto não lê arquivo `.env` — as variáveis ficam no ambiente do serviço (abaixo).

## O que NÃO está no Git

A pasta `data/` é ignorada de propósito (tem dado real de cliente) e precisa ser
copiada à mão ao trocar de servidor:

```
data/
  luxmenu.sqlite (+ -wal, -shm)   banco inteiro
  arquivos/                       instaladores/pastas enviados pela tela de arquivos
  chat-arquivos/                  anexos do chat
  tesseract-cache/                cache do OCR (pode ser apagado, baixa de novo)
```

Copiar com o serviço **parado**, senão o `-wal` pode ficar inconsistente.

Também fora do Git: o valor real de `SESSION_SECRET` (fica no serviço NSSM) e
`server/seed/DB_CLIENTES.csv` (planilha da importação inicial de clientes, já usada;
os dados hoje estão no banco).

## Produção (Windows Server)

Roda como serviço do Windows via [NSSM](https://nssm.cc). Acesso só pela rede
interna (`http://192.168.5.164:3000`) — sem HTTPS, então não expor na internet.

Instalação do zero (PowerShell **como Administrador**):

```
git clone https://github.com/Lux-Sistemas/LuxMenu.git C:\LuxMenu
cd C:\LuxMenu
npm install
# copiar a pasta data/ do servidor antigo pra C:\LuxMenu\data

& "C:\nssm\nssm.exe" install LuxMenu "C:\Program Files\nodejs\node.exe" "C:\LuxMenu\server\server.js"
& "C:\nssm\nssm.exe" set LuxMenu AppDirectory C:\LuxMenu
& "C:\nssm\nssm.exe" set LuxMenu AppEnvironmentExtra SESSION_SECRET=<valor gerado>
& "C:\nssm\nssm.exe" start LuxMenu

New-NetFirewallRule -DisplayName "LuxMenu 3000" -Direction Inbound -Protocol TCP -LocalPort 3000 -Action Allow
```

Atualizar depois de um push:

```
cd C:\LuxMenu
git pull
npm install                                   # só se o package.json mudou
& "C:\nssm\nssm.exe" restart LuxMenu          # só se mudou server/ ou migration
```

Mudança só em `public/` (HTML/JS/CSS) vale na hora, sem reiniciar.

## Backup

Não existe backup automático. O mínimo é copiar `data/` periodicamente pra fora do
servidor. Pra copiar o banco sem parar o serviço, usar o backup online do SQLite
(mesma técnica do `server/scripts/clonar-para-teste.js`).

## Repositórios

| Remote        | Repo                         | Pra quê |
|---------------|------------------------------|---------|
| `origin`      | `Lux-Sistemas/LuxMenu` (privado) | Repo oficial |
| `luxsistemas` | `LuxSistemas/Lux-Menu` (público) | Espelho; publica `docs/videos` no GitHub Pages |
| `tutoriais`   | `LuxSistemas/Tutoriais`      | Só `docs/tutoriais/`, via `git subtree push --prefix=docs/tutoriais tutoriais main` |

Sites públicos:
- https://luxsistemas.github.io/Tutoriais/ (navegação por menu, pro cliente)
- https://luxsistemas.github.io/Lux-Menu/videos/ (busca simples)
