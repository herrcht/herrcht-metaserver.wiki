# Herrcht Metaserver Wiki

[ 🇺🇸 English ](#-english) | [ 🇧🇷 Português ](#-português)

---

## 🇺🇸 English

### What is the Metaserver?
**Herrcht Metaserver** is the official, Git-backed public directory of community-hosted `herrcht-server` instances. Any server listed here becomes automatically discoverable inside `herrcht-client` under the **Public Server Discovery** tab, complete with live latency checks, registration status, and institutional links.

### Prerequisites Before Listing a Public Server
1. **Deploy Your Server Instance:** Make sure your `herrcht-server` instance is up, publicly reachable over **HTTPS**, and exposing `/api/v1/status` and `/api/v1/ping`. For full installation and configuration instructions, follow the [**Herrcht Server Wiki**](https://github.com/herrcht/herrcht-server/wiki).
2. **Reliability & Uptime (Recommended SLA > 95%):** Public instances are queried directly by players worldwide. To ensure a good player experience and avoid dead entries in the directory, administrators are strongly recommended to maintain an availability **SLA above 95%** (e.g., reliable VPS/cloud hosting, automated container restarts, and database backups).
3. **Configure Server Identity & Policies:** Set up your instance's internal documents (`welcome.md`, `motd.md`, `rules.md`) and external policy links (`homepageUrl`, `termsOfServiceUrl`, `codeOfConductUrl`). See the full specification in [**slug.json & Server Governance**](Server-Specification-and-Governance).

### How to Publish Your Server
1. **Fork** [`herrcht/herrcht-metaserver`](https://github.com/herrcht/herrcht-metaserver).
2. Copy `example/slug.json` to `servers/<your-id>.json`.
   * The filename `<your-id>` **must** be lowercase `kebab-case` (`^[a-z0-9-]+$`) and **must match** the `"id"` field inside the JSON file.
3. Fill in your server metadata (with `"official": false`).
4. Open a **Pull Request** targeting `main`. Automated checks will validate your JSON schema and endpoint reachability before maintainer review.

---

## 🇧🇷 Português

### O que é o Metaserver?
O **Herrcht Metaserver** é o diretório público oficial (versionado via Git) de instâncias comunitárias do `herrcht-server`. Qualquer servidor listado aqui passa a aparecer automaticamente na aba **Descoberta de Servidores Públicos** do `herrcht-client`, exibindo latência em tempo real, status de registro e links institucionais.

### Pré-requisitos Antes de Publicar um Servidor
1. **Suba sua Instância do Servidor:** Certifique-se de que seu `herrcht-server` esteja online, acessível publicamente via **HTTPS** e respondendo nos endpoints `/api/v1/status` e `/api/v1/ping`. Para instruções completas de instalação e configuração, consulte a [**Wiki do Herrcht Server**](https://github.com/herrcht/herrcht-server/wiki).
2. **Disponibilidade e Estabilidade (SLA Recomendado > 95%):** Instâncias públicas são consultadas diretamente pelos jogadores. Para garantir uma boa experiência e evitar servidores inacessíveis no catálogo, recomenda-se fortemente manter um **SLA de disponibilidade acima de 95%** (hospedagem estável, reinício automático de contêineres e rotina de backup do banco de dados).
3. **Configure a Identidade e Políticas da Instância:** Prepare os documentos internos do servidor (`welcome.md`, `motd.md`, `rules.md`) e os links institucionais externos (`homepageUrl`, `termsOfServiceUrl`, `codeOfConductUrl`). Veja o detalhamento completo em [**slug.json & Governança de Servidores**](Especificacao-e-Governanca-de-Servidores).

### Passo a Passo para Publicar seu Servidor
1. Faça um **Fork** de [`herrcht/herrcht-metaserver`](https://github.com/herrcht/herrcht-metaserver).
2. Copie `example/slug.json` para `servers/<seu-id>.json`.
   * O nome do arquivo `<seu-id>` **deve** estar em `kebab-case` minúsculo (`^[a-z0-9-]+$`) e **deve ser idêntico** ao campo `"id"` dentro do arquivo JSON.
3. Preencha os metadados da sua instância (mantendo `"official": false`).
4. Abra um **Pull Request** para a branch `main`. A validação automática verificará o schema do JSON antes da aprovação pela mantenedora.