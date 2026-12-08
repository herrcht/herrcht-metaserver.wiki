# Especificação do `slug.json` & Governança de Servidores

Esta página detalha o arquivo de metadados necessário para listar um servidor no `herrcht-metaserver`, bem como os documentos internos e links institucionais expostos pelo `herrcht-server`.

---

## 1. Referência Detalhada do `slug.json`

Cada servidor público é registrado em um arquivo individual em `servers/<id>.json` (utilizando `example/slug.json` como modelo):

```json
{
  "id": "meu-servidor",
  "name": "Meu Servidor Comunitário",
  "baseUrl": "[https://play.meu-servidor.example](https://play.meu-servidor.example)",
  "region": "SA",
  "languages": ["pt-BR", "en-US"],
  "official": false,
  "description": "Instância comunitária equilibrada com backups diários e moderação ativa.",
  "tags": ["comunidade", "velocidade-padrao"]
}

```

### Detalhamento dos Campos

| Campo | Tipo | Obrigatório | Regras e Descrição |
| --- | --- | --- | --- |
| `id` | `string` | Sim | Identificador único em `kebab-case` (`^[a-z0-9-]+$`). **Deve ser exatamente igual ao nome do arquivo** (`servers/<id>.json`). |
| `name` | `string` | Sim | Nome público exibido no catálogo de servidores (3 a 60 caracteres). |
| `baseUrl` | `string` | Sim | URL pública raiz em **HTTPS** da instância `herrcht-server` sem barra no final (ex.: `https://play.meu-servidor.example`). |
| `region` | `string` | Sim | Região geográfica/de rede onde o servidor está hospedado (referência de latência): `NA`, `SA`, `EU`, `AS`, `OC` ou `GLOBAL`. |
| `languages` | `string[]` | Sim | Lista de códigos de idiomas (BCP 47) tolerados/suportados para comunicação entre jogadores na instância (ex.: `["pt-BR", "en-US"]`). |
| `official` | `boolean` | Sim | Deve ser `false` para servidores da comunidade. Reservado exclusivamente às instâncias oficiais do projeto. |
| `description` | `string` | Não | Resumo curto sobre o foco, ritmo ou comunidade do servidor (máx. 200 caracteres). |
| `tags` | `string[]` | Não | Até 5 etiquetas em minúsculas para busca e filtragem (ex.: `["pvp", "casual"]`). |

> **Recomendação Operacional:** Mantenha um **SLA de disponibilidade acima de 95%** e certificados TLS válidos para que o `herrcht-client` se conecte sem bloqueios de segurança.

---

## 2. Documentos do Servidor & Links Externos (`/api/v1/status`)

Enquanto o `slug.json` armazena os metadados estáticos do diretório, o `herrcht-server` entrega documentos operacionais e links institucionais diretamente via `GET /api/v1/status` (configurados via variáveis de ambiente ou `application.yml` — consulte a [Wiki do Servidor](https://github.com/herrcht/herrcht-server/wiki)).

### Documentos Markdown Internos (`docs-dir`)

Esses três arquivos Markdown são renderizados diretamente dentro do perfil do servidor no `herrcht-client`:

* **`welcome.md` (`docs.welcome` — Boas-vindas):** Guia inicial da instância. Explica as características do servidor, ritmo de aceleração, duração de temporadas e orientações para novos jogadores.
* **`motd.md` (`docs.motd` — Mensagem do Dia):** Avisos operacionais exibidos em destaque no perfil do servidor. Ideal para comunicar manutenções programadas, atualizações de versão, resets de temporada ou eventos ativos.
* **`rules.md` (`docs.rules` — Regras do Servidor):** Regulamento direto de jogabilidade aplicado pela equipe administrativa da instância.

### Links Institucionais Externos (`herrcht.server.links.*`)

Como cada servidor é operado de forma independente, recomenda-se configurar três URLs externas em HTTPS para dar transparência jurídica e comunitária antes do cadastro:

* **`homepageUrl` (`HERRCHT_LINK_HOMEPAGE`):** Site principal, portal, fórum ou página inicial da comunidade/servidor.
* **`termsOfServiceUrl` (`HERRCHT_LINK_TOS`):** Contrato formal que rege o uso de contas, disponibilidade do serviço, tratamento de dados e responsabilidades da instância.
* **`codeOfConductUrl` (`HERRCHT_LINK_COC`):** Padrões éticos e de convivência esperados dos jogadores e da equipe de moderação.

---

## 3. Diferença entre Regras, Termos de Serviço e Código de Conduta

Embora complementares, esses três documentos possuem papéis distintos na gestão de uma instância multiplayer independente:

| Aspecto | Regras do Servidor (`rules.md`) | Código de Conduta (`codeOfConductUrl`) | Termos de Serviço (`termsOfServiceUrl`) |
| --- | --- | --- | --- |
| **Foco Principal** | **Mecânicas de jogo e *fair play*** | **Comportamento humano e convivência** | **Relação jurídica, responsabilidades e uso do serviço** |
| **O que Aborda** | Multicontas (*multi-accounting*), uso de bots/scripts, abuso de bugs, compartilhamento de contas, limites de guerra/aliança. | Assédio, discurso de ódio, exposição de dados pessoais (*doxxing*), spam e respeito nos canais de comunicação. | Titularidade da conta, direito de encerramento/suspensão, privacidade de dados (LGPD/GDPR), isenção de garantia de uptime e doações/monetização. |
| **Público-Alvo** | Jogadores interagindo com os sistemas do jogo. | Jogadores, moderadores e administradores interagindo entre si. | Titulares de conta e a entidade/administrador responsável pela instância. |
| **Aplicação / Sanção** | Punições dentro do jogo (advertências, remoção de recursos, banimento temporário ou permanente). | Silenciamento (*mute*), remoção de canais comunitários e sanções de moderação. | Suspensão/exclusão de conta e delimitação formal de responsabilidade legal. |