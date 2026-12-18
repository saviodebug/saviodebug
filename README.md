<p align="center">
  <img src="./assets/profile-header.svg" width="960" alt="Savio Junior, desenvolvimento e TI." />
</p>

Sou **Savio Busana Beckhauser Junior**, estudante de Ciência da Computação na **Univali** e **estagiário de TI na Elastri Engenharia**.

Trabalho com back-end em Python e Node.js, automação e a infraestrutura de um homelab com Proxmox. Tenho interesse em engenharia de software.

[Portfólio](https://saviodebug.github.io/) · [LinkedIn](https://www.linkedin.com/in/saviojunior/) · [busanasavio@gmail.com](mailto:busanasavio@gmail.com)

## Projetos

| | Projeto | O que é |
| :---: | :--- | :--- |
| <img src="./assets/confereai.webp" width="46" height="46" alt="" /> | **[ConfereAí](https://github.com/saviodebug/ConfereAi)** | Extensão Manifest V3 que aponta sinais de risco em notícias, com OCR local (Tesseract.js), API em Node.js/Express, histórico no Supabase e testes com `node:test`. Tem um [site educativo](https://confereai-site.vercel.app/) com artigos, critérios e fontes. Feito com Carolina Jardim Ribeiro. |
| <img src="./assets/yoshi-community.webp" width="46" height="46" alt="" /> | **[YoshiBot](https://github.com/saviodebug/YoshiBot)** | Bot para Discord em Python (discord.py), organizado em cogs: tickets com transcript, moderação, anti-spam, logs e avisos do YouTube. |
| <img src="./assets/homelab.svg" width="46" height="46" alt="" /> | **Painel do homelab** (`yoshi-homelab-panel`, publicação em preparação) | Painel na Vercel que mostra o estado do servidor Proxmox de casa sem expô-lo à internet: o servidor publica um resumo num PostgreSQL e o painel lê com contas de permissão mínima. Sessão cifrada, CSP estrita, testes com `node:test`. |
| <img src="./assets/tickets.svg" width="46" height="46" alt="" /> | **Tickets e verificação** (`yoshi-tickets`, publicação em preparação) | Funções serverless em Node.js para transcripts de tickets do Discord e verificação de membros por OAuth, guardando só o HMAC e uma versão mascarada do IP. |
| <img src="./assets/watchdog.svg" width="46" height="46" alt="" /> | **[yoshi-watchdog](https://github.com/saviodebug/yoshi-watchdog)** | Vigia externo no GitHub Actions: a cada 5 minutos confere um heartbeat autenticado e avisa no Discord quando o servidor de casa some. |
| <img src="./assets/infra.svg" width="46" height="46" alt="" /> | **Infraestrutura do homelab** | Proxmox com containers LXC e Docker Compose, contingência entre o servidor de casa e um reserva com lease e fencing token no PostgreSQL (módulo `lease-fencing`, publicação em preparação) e backups diários com verificação de integridade. |

Também no GitHub: [YOSHI Control Studio](https://github.com/saviodebug/Macro-Yoshi), aplicação comercial para Windows com macros, perfis e editor Lua. O código é fechado; o repositório tem a documentação e as versões oficiais.

## Tecnologias

| Uso nos projetos | Infraestrutura e ferramentas | Estudando |
| :--- | :--- | :--- |
| Python, discord.py, asyncio | Linux (Omarchy), Proxmox, LXC | Java e orientação a objetos |
| JavaScript, Node.js, Express | Docker Compose, systemd | Estruturas de dados |
| PostgreSQL, Supabase, SQL | GitHub Actions, Vercel | |
| HTML, CSS, APIs REST, OAuth 2.0 | Git e GitHub, Neovim | |
