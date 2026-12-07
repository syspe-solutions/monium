# Monium

**Inventário e patrimônio open source e self-hosted: troque a planilha por um sistema único para equipamentos, imóveis, empréstimos, manutenção, garantia e depreciação, sem limite de uso e sem custo de licença.**

[![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue.svg)](LICENSE)
[![CI](https://github.com/syspe-solutions/monium/actions/workflows/ci.yml/badge.svg)](https://github.com/syspe-solutions/monium/actions/workflows/ci.yml)
[![Docker publish](https://github.com/syspe-solutions/monium/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/syspe-solutions/monium/actions/workflows/docker-publish.yml)
![Django](https://img.shields.io/badge/Django-5.2-092E20?logo=django&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-CSS-06B6D4?logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-esbuild-3178C6?logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/self--hosted-Docker%20Compose-2496ED?logo=docker&logoColor=white)
![Banco](https://img.shields.io/badge/banco-SQLite%20ou%20PostgreSQL-4169E1?logo=postgresql&logoColor=white)

<!-- TODO: adicionar captura do dashboard de patrimônio (docs/screenshots/dashboard.png) -->

---

## Para quem é

Escolas, ONGs, prefeituras, igrejas, coworkings e empresas que controlam computadores, móveis, ferramentas e imóveis numa planilha que ninguém atualiza. Você instala no seu servidor, seus dados ficam com você e não há plano pago.

## Principais recursos

- **Patrimônio móvel e imóvel**: itens com categoria, setor, localização, marca, fornecedor, status, condição, valor e data de aquisição. Imóveis com cadastro próprio e **mapa por localização**. Busca global e filtros.
- **Dashboard**: valor total do patrimônio, distribuição por categoria e setor, e alertas do que precisa de atenção.
- **Empréstimos internos**: quem está com o quê, com detecção automática de atraso e alerta por e-mail.
- **Manutenção**: histórico por item e o que está parado para reparo.
- **Garantia e depreciação**: alerta de garantia perto de vencer e depreciação por categoria.
- **Importação e exportação CSV**: traga sua planilha atual em minutos.
- **Multi-organização**: uma conta em várias organizações (dono ou membro), logotipo próprio e onboarding guiado com categorias e setores sugeridos conforme o ramo de atuação.
- **Segurança**: autenticação em dois fatores por e-mail, login via **LDAP/Active Directory** (opcional), bloqueio progressivo de tentativas (exponential backoff) e credenciais SMTP cifradas.
- **Auditoria**: log estruturado por camada (acesso, negócio, segurança, performance, erros, banco) com dashboards internos e trilha de alterações em modelos sensíveis.
- **Instalador de primeira execução**: escolha SQLite ou PostgreSQL e crie o administrador pelo navegador, sem editar arquivo.

## Arquitetura

```mermaid
flowchart LR
    U["Navegador<br/>(web responsiva)"] --> G["gunicorn + WhiteNoise<br/>Django 5.2"]
    G --> DB[("SQLite ou PostgreSQL")]
    G -. "opcional" .-> LDAP["LDAP / AD"]
    G -. "opcional" .-> SMTP["SMTP<br/>alertas e 2FA"]
    G -. "opcional" .-> ST["Storage HTTP<br/>avatar, logo, fotos"]
    S["Scheduler no gunicorn<br/>atrasos e garantias"] --> G
```

**Decisões de engenharia:** a stack self-hosted foi enxugada de propósito. Redis, Celery e Nginx foram removidos: o cache usa uma tabela do próprio banco, as tarefas de fundo rodam num scheduler embutido no `gunicorn.conf.py` e os estáticos são servidos pelo WhiteNoise. Resultado: **um container**, que roda até numa máquina modesta da própria organização.

## Stack

- **Backend**: Django 5.2, gunicorn, WhiteNoise. Comandos de gestão para tarefas agendadas (`check_overdue_loans`, `check_expiring_warranties`) e dados de demonstração (`populate_demo_data`).
- **Frontend**: templates Django server-side, Tailwind CSS e TypeScript compilado via esbuild.
- **Banco de dados**: SQLite (padrão, zero configuração) ou PostgreSQL externo, escolhido no instalador.
- **Infra**: imagem Docker publicada no GHCR, Docker Compose com healthcheck e volume persistente para a configuração.
- **CI**: GitHub Actions com Ruff, checagem de migrações pendentes, testes Django, typecheck e build dos assets, e Dependabot para as dependências.

## Instalação (Docker Compose)

```bash
git clone https://github.com/syspe-solutions/monium.git
cd monium
cp src/.env.example src/.env
# edite src/.env — no mínimo DJANGO_SECRET_KEY e DJANGO_ENCRYPTION_KEY
# (veja os comandos de geração nos comentários do próprio arquivo)

docker compose pull
docker compose up -d
```

Isso baixa a imagem já pronta publicada em
`ghcr.io/syspe-solutions/monium` — não precisa compilar nada localmente.
Se preferir construir a imagem a partir do código-fonte (por exemplo,
para testar uma alteração antes de contribuir), troque as duas últimas
linhas por `docker compose up -d --build`.

Acesse `http://localhost:8088/` (porta configurável via `APP_PORT` no
`.env`) e siga o instalador — próxima seção.

> **Upload de arquivos**: avatar de usuário, logo de organização e fotos de
> item dependem de um serviço de storage HTTP externo (variáveis
> `STORAGE_BASE_URL`/`STORAGE_TOKEN`), que **não está incluído neste
> repositório**. Sem isso configurado, a aplicação funciona normalmente,
> mas upload de arquivos falha. Ver `src/.env.example` para detalhes.

## Primeira execução

Sem `DB_ENGINE` definido no `.env`, a aplicação sobe em modo instalador: toda
navegação é redirecionada para `/setup/`. O fluxo é:

1. **Banco de dados** (`/setup/database/`) — escolha SQLite (recomendado para
   uso simples, nenhum serviço extra necessário) ou informe host/porta/usuário/
   senha de um PostgreSQL externo. A conexão é testada (roundtrip de escrita)
   antes de qualquer coisa ser salva. Escolhendo SQLite, a configuração é
   aplicada na hora; escolhendo PostgreSQL, a aplicação reinicia sozinha (via
   `restart: always`) pra aplicar a nova configuração.

   | SQLite | PostgreSQL |
   | --- | --- |
   | ![Escolha de banco SQLite](docs/screenshots/setup-01-database-sqlite.png) | ![Escolha de banco PostgreSQL](docs/screenshots/setup-02-database-postgresql.png) |

2. **Administrador** (`/setup/admin/`) — depois do banco confirmado e
   migrado, cria a primeira conta de superusuário antes de liberar o resto do
   sistema.

   | Criação de conta | Validação de erros |
   | --- | --- |
   | ![Criação da conta de administrador](docs/screenshots/setup-03-admin-account.png) | ![Validação de erros no formulário](docs/screenshots/setup-04-admin-validation-error.png) |

A configuração escolhida fica persistida em `APP_DATA_DIR/database.env` (um
volume Docker — `app_data` no `compose.yml`), sobrevivendo a recriações do
container. Quem preferir configurar o banco manualmente pode simplesmente
definir `DB_ENGINE`/`DB_NAME`/`DB_USER`/`DB_PASSWORD`/`DB_HOST`/`DB_PORT` no
`.env` — o instalador é pulado inteiramente nesse caso.

## Desenvolvimento

```bash
cd src
uv sync                       # dependências Python
npm install && npm run build  # assets (Tailwind + TypeScript)
cp .env.example .env          # ajuste os valores
uv run python manage.py migrate
uv run python manage.py runserver
```

## Perguntas frequentes (FAQ)

**O Monium é realmente gratuito?**
Sim. É open source (AGPLv3), sem limite de uso, sem plano pago e sem cartão
de crédito. Você roda a própria instância na sua infraestrutura, então não
há assinatura para gerenciar.

**Como eu faço o self-host?**
Via Docker Compose — ver a seção [Instalação](#instalação-docker-compose)
acima. Não há worker/broker separado: as únicas tarefas de fundo rodam
síncronas ou por um scheduler simples embutido no próprio processo do
`gunicorn`.

**Onde meus dados ficam armazenados?**
Inteiramente na infraestrutura que você escolher para rodar o Monium — SQLite
local ou um PostgreSQL que você aponte. Por ser self-hosted, nenhum dado é
enviado a serviços de terceiros pelo próprio projeto.

**Existe limite de itens, usuários ou organizações?**
Não. O Monium não impõe limites artificiais — o único limite real são os
recursos do servidor onde você o executa.

**Como meus dados são protegidos?**
Senhas são armazenadas com hash (nunca em texto puro), há bloqueio
progressivo de tentativas de login (exponential backoff) e trilha de
auditoria para alterações em modelos sensíveis. Campos sensíveis de
configuração (como credenciais SMTP) são armazenados criptografados via
`DJANGO_ENCRYPTION_KEY`. TLS em trânsito e backups do banco são
responsabilidade de quem opera a instância (normalmente via reverse proxy
como Nginx na frente do Docker Compose).

**Dá para importar meu inventário existente de uma planilha?**
Sim, há importação e exportação de itens via CSV (ver `item_import.py` /
`item_export_view.py` no app `inventory`).

**O Monium tem aplicativo mobile?**
Não como app nativo — a interface é web responsiva e funciona no navegador
de qualquer celular.

**Posso contribuir ou pedir uma funcionalidade?**
Sim, é open source — issues e pull requests são bem-vindos no repositório.

## Privacidade e LGPD

Por ser um software **self-hosted**, o projeto Monium em si não processa
dados de ninguém — quem opera uma instância (você, ou a sua organização) é
quem assume o papel de controlador de dados perante a LGPD, e deve avaliar
suas próprias obrigações (DPO, canal de atendimento a titulares, políticas de
retenção etc.) de acordo com o contexto de uso. As notas abaixo descrevem o
que **o software processa**, para embasar essa avaliação — não substituem uma
política de privacidade própria de quem faz o deploy.

- **Dados de conta**: nome completo, e-mail, username e senha (armazenada
  como hash, nunca em texto puro).
- **Dados de perfil**: avatar e demais campos opcionais preenchidos pelo
  próprio usuário.
- **Dados de uso**: logs estruturados de acesso, ações de negócio, eventos de
  segurança e erros — usados para auditoria e diagnóstico, ficam no banco da
  própria instância.
- **Dados de inventário**: descrições de itens, localizações, responsáveis e
  demais informações cadastradas pelos usuários da organização.

**Bases legais típicas (LGPD, Art. 7º)** para o processamento acima: execução
de contrato/uso do serviço (cadastro, autenticação, funcionalidades de
inventário), interesse legítimo (monitoramento de segurança e prevenção a
fraude) e cumprimento de obrigação legal, quando aplicável.

**Retenção**: dados de conta ficam ativos enquanto a conta existir; ao
solicitar exclusão, há um período de carência antes da remoção definitiva
(ver função de exclusão de conta em `account`). Logs de auditoria e
segurança ficam retidos conforme a configuração de banco de dados de cada
instância — não há expurgo automático embutido hoje.

**Cookies**: o Monium usa apenas cookie de sessão, necessário para
autenticação. Não há cookies de rastreamento ou scripts de analytics
de terceiros embutidos na aplicação.

**Direitos dos titulares (Art. 18 LGPD)** — acesso, correção, exclusão,
portabilidade, oposição e revogação de consentimento — devem ser atendidos
pelo controlador de dados de cada instância (ou seja, por quem opera o
deploy), já que o projeto Monium não tem acesso aos dados de instâncias de
terceiros.

## Implantação e suporte profissional

O Monium é e continuará gratuito. Se a sua organização prefere não cuidar da instalação, a **[SysPE Solutions](https://syspe.solutions)** oferece:

- implantação no seu servidor ou na nuvem, com HTTPS e backup configurados;
- importação da planilha atual e configuração de categorias, setores e usuários;
- integração com LDAP/Active Directory;
- suporte e personalizações.

Entre em contato pelo [site](https://syspe.solutions).

## Contribuindo

Issues e pull requests são bem-vindos. Para rodar o ambiente local, veja [Desenvolvimento](#desenvolvimento).

## Licença

Distribuído sob a [GNU Affero General Public License v3.0](LICENSE). Em
resumo: você pode usar, modificar e redistribuir livremente, inclusive
rodando uma instância própria — mas se você rodar uma versão modificada como
serviço de rede acessível a terceiros, é obrigado a disponibilizar o código
dessa versão modificada para os usuários desse serviço.

---

Mantido por **[SysPE Solutions](https://syspe.solutions)** · [Jonathas Cardoso](https://github.com/JonathasSC)
