<h1 align="center">Olá, eu sou o Guilherme Malagutti 👋</h1>

<p align="center">
  Desenvolvedor Java Pleno na <b>TecBan</b> · Ciência da Computação (USCS) · Santo André, SP<br>
  Construo sistemas web de ponta a ponta: do back-end em Spring Boot ao front-end em React, com deploy, CI e monitoramento.
</p>

<p align="center">
  <a href="https://app.meucontadorbarber.com.br"><img src="https://img.shields.io/badge/Meu%20Contador%20Barber-no%20ar-f5c518?style=for-the-badge&logoColor=black" alt="Meu Contador Barber no ar"></a>
  <a href="mailto:guimalagutti4@gmail.com"><img src="https://img.shields.io/badge/E--mail-contato-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"></a>
</p>

---

## 💈 Projeto em destaque: Meu Contador Barber

SaaS de gestão para barbearias, em produção em [app.meucontadorbarber.com.br](https://app.meucontadorbarber.com.br). Código privado; abaixo, o que ele faz e como foi construído.

**O que o sistema faz**

- 📅 **Agenda e agendamento online**: página pública de reserva com o logo da barbearia, grade de horários e proteção contra duas reservas no mesmo horário
- 👥 **Clientes**: ficha com histórico de sessões, anotações e fotos dos serviços
- 💰 **Financeiro e dashboard**: receita realizada e prevista, gráficos e alerta de atendimentos sem fechamento
- 🧾 **Nota fiscal de serviço (NFS-e)**: emissão pelo Emissor Nacional, com leiaute de produção e tributos do Simples Nacional (ME/EPP)
- 💬 **WhatsApp**: lembretes e mensagens recorrentes automáticas, no fuso de Brasília
- 🔐 **Acessos**: login do dono e login próprio do barbeiro, que vê só a agenda; recuperação de senha por e-mail
- 📱 **Funciona no celular**: interface pensada para o dia a dia de quem atende

**Como foi construído**

| Camada | Tecnologias |
| --- | --- |
| Back-end | Java 17, Spring Boot 3 (Web, Security, Data JPA, Validation, Mail), JWT, Flyway, OpenAPI |
| Banco e cache | PostgreSQL 15, Redis |
| Front-end | React 19, Vite, React Router, design system próprio com animações |
| Integrações | Emissor Nacional de NFS-e, Evolution API (WhatsApp), Resend (e-mail) |
| Infra | Docker Compose, Caddy (HTTPS), nginx, VPS Linux, backup diário automático, alertas por notificação |
| Qualidade | GitHub Actions barrando lint e testes, testes de integração com Testcontainers, teste de carga, revisão de código automatizada antes de cada PR |

**Alguns marcos**

- Corrigi falhas de concorrência e de fuso horário encontradas em auditoria (reservas simultâneas, datas passadas, loop perto da meia-noite)
- Reduzi o peso do front-end com code splitting, imagens WebP e cache no nginx
- Fiz SEO para o Google: favicon, sitemap, robots.txt e dados estruturados
- Teste de estresse nas rotas públicas: cerca de 350 requisições por segundo em 2 vCPUs
- Mais de 40 pull requests revisados e entregues em produção

---

## 🛠️ Tecnologias

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C">
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white" alt="C#">
</p>

---

## 🎓 Da faculdade

- [TCC_web](https://github.com/Gui-Malagutti/TCC_web): aplicação web do TCC
- [Editor_Segmento_De_Reta](https://github.com/Gui-Malagutti/Editor_Segmento_De_Reta): editor gráfico em Java (USCS)
- [AED1](https://github.com/Gui-Malagutti/AED1) e [USCS-AE2](https://github.com/Gui-Malagutti/USCS-AE2): algoritmos e estruturas de dados em C

---

## 📊 Atividade

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Gui-Malagutti&show_icons=true&count_private=true&hide_border=true&theme=transparent" alt="Estatísticas do GitHub">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Gui-Malagutti&layout=compact&hide_border=true&theme=transparent" alt="Linguagens mais usadas">
</p>
