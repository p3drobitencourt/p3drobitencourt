<a id="inicio"></a>
<a href="https://p3drobitencourt.github.io"><img src="assets/capa-ceu.jpg" width="100%" alt="Pedro Bitencourt, desenvolvedor Java. Vale com lavoura de café à noite, uma casa com a janela acesa e um céu com 368 estrelas, uma para cada commit."></a>

Cada estrela desse céu é um commit meu. São 368, de setembro de 2024 a dezembro de 2026, espalhadas pela hora em que saíram: a manhã à esquerda, a madrugada à direita. Quase metade é da noite.

**[Início](#inicio)** | **[30 segundos](#resumo)** | **[Projetos](#projetos)** | **[Engenharia](#engenharia)** | **[Conhecimentos](#conhecimentos)** | **[Trajetória](#trajetoria)** | **[Estudos](#estudos)** | **[Contato](#contato)**

<a id="resumo"></a>
## Conheça Pedro em 30 segundos

Busco minha primeira vaga como **desenvolvedor Java**: estágio, trainee ou júnior em back-end.

- **O que faço:** APIs com Java, Spring Boot e PostgreSQL.
- **Prova:** [ClickSmile](https://github.com/p3drobitencourt/ClickSmile), agenda para clínicas odontológicas, com [demonstração no ar](https://click-smile.vercel.app).
- **Formação:** Sistemas de Informação no IFSULDEMINAS. TCC defendido, colação de grau prevista para abril de 2027.
- **Trabalho atual:** provedor de internet, com atendimento e apoio à infraestrutura. Também fiz o site da empresa.
- **Onde:** São João da Mata, MG. Prefiro remoto, aceito híbrido e presencial, e posso mudar de cidade.

**[Portfólio](https://p3drobitencourt.github.io)** | **[Currículo em PDF](https://p3drobitencourt.github.io/Pedro-Bitencourt-Curriculo.pdf)** | **[LinkedIn](https://www.linkedin.com/in/-pedrobitencourt/)** | **[E-mail](mailto:pedro.b1tencourt2801@gmail.com)**

<a id="projetos"></a>
## Projetos

<a href="https://github.com/p3drobitencourt/ClickSmile"><img src="assets/clicksmile-portas.jpg" width="100%" alt="Abrir o ClickSmile, agenda para dentistas em Java e Spring Boot. Quatro portas numa parede vermelha, só uma aberta: cada clínica só abre a própria porta."></a>

Várias clínicas usam o mesmo sistema, e cada uma só enxerga os próprios dados. O banco impede dois pacientes no mesmo horário do mesmo dentista. Projeto de minha autoria, desenvolvido com apoio de agentes de IA.

Java 21, Spring Boot 3.5, Spring Data JPA, PostgreSQL, Flyway e Angular. **[Código](https://github.com/p3drobitencourt/ClickSmile)** | **[Demonstração](https://click-smile.vercel.app)**

<a href="https://github.com/LuisGustavo52/smartBarter"><img src="assets/smart-barter-graos.jpg" width="100%" alt="Abrir o Smart Barter, meu TCC em dupla com Luis Gustavo. Uma fila de grãos de café: cada troca por café fica registrada."></a>

O cafeicultor pega o insumo hoje e paga com sacas da próxima safra. O acordo vira um registro em blockchain. TCC em dupla com [Luis Gustavo Teodoro da Silva](https://github.com/LuisGustavo52). Minha parte: checkout, cálculo das sacas, notificações, histórico de transações e nota de reputação. É um MVP em rede local.

TypeScript, NestJS, Next.js, PostgreSQL e Solidity. **[Código](https://github.com/LuisGustavo52/smartBarter)**

<details>
<summary><b>Outros projetos</b></summary>
<br>

| Projeto | O que é | Minha parte |
|---|---|---|
| [Chat com sockets](https://github.com/p3drobitencourt/EstudoChatUDP) | Conversa sem servidor, em Java puro | Projeto individual |
| [Retromaster](https://github.com/LuisGustavo52/CRUD-spring-tdi-II) | Cadastro de máquinas com Spring Boot, em dupla | Módulo de fabricantes |
| [Dabar](https://github.com/p3drobitencourt/Dabar) | Aplicativo Android de resumos em áudio, em grupo de quatro | Acesso a dados, metas, lembretes e navegação |
| [Assistente RAG](https://github.com/p3drobitencourt/APIFLASK-ChatBot) | API que responde com base em textos próprios, usando o Gemini, em dupla | API em Flask e base em PostgreSQL com pgvector |
| [Hospitais do SUS](https://github.com/LuisGustavo52/cd-ranking-hospitais-DATASUS) | Análise de internações em Minas Gerais, em grupo de quatro | Dashboard e revisão da limpeza e dos cálculos |

</details>

<a id="engenharia"></a>
## Engenharia e decisões técnicas

<details>
<summary><b>Como impedir dois agendamentos no mesmo horário?</b></summary>
<br>

Conferir antes de gravar não basta: dois pedidos simultâneos veem o horário livre. No ClickSmile, uma [restrição de exclusão no PostgreSQL](https://github.com/p3drobitencourt/ClickSmile/blob/main/backend/src/main/resources/db/migration/V1__clicksmile_mvp.sql) recusa períodos sobrepostos do mesmo dentista, e a API responde [HTTP 409](https://github.com/p3drobitencourt/ClickSmile/blob/main/backend/src/main/java/projetosSpringcom/example/ClickSmile/config/ApiProblemDetailsAdvice.java).

No [portfólio](https://p3drobitencourt.github.io/#engenharia), dá para simular os dois pedidos.

</details>

<details>
<summary><b>Como separar os dados de cada clínica?</b></summary>
<br>

Em duas camadas. O [`TenantAspect`](https://github.com/p3drobitencourt/ClickSmile/blob/main/backend/src/main/java/projetosSpringcom/example/ClickSmile/security/TenantAspect.java) ativa um filtro do Hibernate, e as [políticas de Row Level Security](https://github.com/p3drobitencourt/ClickSmile/blob/main/backend/src/main/resources/db/migration/V11__enable_rls_policies.sql) conferem de novo no banco.

</details>

<details>
<summary><b>Como guardar o histórico quando a blockchain local reinicia?</b></summary>
<br>

No Smart Barter, um [indexador](https://github.com/LuisGustavo52/smartBarter/blob/main/api/src/historico/historico-indexer.service.ts) lê cada evento e grava no banco. A [reputação](https://github.com/LuisGustavo52/smartBarter/blob/main/api/src/reputacao/reputacao.logic.ts) é calculada a partir desse histórico.

</details>

<a id="conhecimentos"></a>
## Conhecimentos, com o código que os mostra

| Conhecimento | Onde ver |
|---|---|
| API REST com Spring Boot | [`AgendamentoController`](https://github.com/p3drobitencourt/ClickSmile/blob/main/backend/src/main/java/projetosSpringcom/example/ClickSmile/controller/AgendamentoController.java) |
| Tratamento de erros da API | [`ApiProblemDetailsAdvice`](https://github.com/p3drobitencourt/ClickSmile/blob/main/backend/src/main/java/projetosSpringcom/example/ClickSmile/config/ApiProblemDetailsAdvice.java) |
| JPA, Hibernate e AOP | [`TenantAspect`](https://github.com/p3drobitencourt/ClickSmile/blob/main/backend/src/main/java/projetosSpringcom/example/ClickSmile/security/TenantAspect.java) |
| SQL e Flyway | [23 migrations no PostgreSQL](https://github.com/p3drobitencourt/ClickSmile/tree/main/backend/src/main/resources/db/migration) |
| Testes com JUnit 5 e Mockito | [`AgendamentoServiceTest`](https://github.com/p3drobitencourt/ClickSmile/blob/main/backend/src/test/java/projetosSpringcom/example/ClickSmile/service/AgendamentoServiceTest.java) |
| Orientação a objetos e threads | [Chat com sockets UDP e TCP](https://github.com/p3drobitencourt/EstudoChatUDP) |

<a id="trajetoria"></a>
## Trajetória

- **2023:** início do bacharelado em Sistemas de Informação, no IFSULDEMINAS, campus Machado.
- **2025:** entrada na Intertel, provedor de internet, onde sigo até hoje.
- **2026:** início do ClickSmile, 2º lugar na feira Inovatec com o easyGrão, em equipe de quatro, e defesa do TCC.
- **2027:** colação de grau prevista para abril.

<a id="estudos"></a>
## Estudos

Agora: Spring Security, Docker, Angular e testes de integração. Já aparecem no ClickSmile, e estudo para dominar cada parte.

Cursos: AWS Academy Generative AI Foundations (2026), CCNA: Introduction to Networks, da Cisco (2026), e Linux Unhatched, da Cisco (2025). Inglês básico.

<a id="contato"></a>
## Contato

[LinkedIn](https://www.linkedin.com/in/-pedrobitencourt/) | [pedro.b1tencourt2801@gmail.com](mailto:pedro.b1tencourt2801@gmail.com) | [p3drobitencourt.github.io](https://p3drobitencourt.github.io)

[Voltar ao início](#inicio)
