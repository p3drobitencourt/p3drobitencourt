<a href="https://p3drobitencourt.github.io"><img src="assets/capa.svg" width="100%" alt="Pedro Bitencourt, desenvolvedor Java. Vale com lavoura de café à noite, uma casa com a janela acesa e um céu com 368 estrelas, uma para cada commit."></a>

Sou de São João da Mata, no Sul de Minas. Trabalho em um provedor de internet e programo em Java nos meus projetos. Cada estrela da capa é um commit meu: são 368, e quase metade saiu à noite.

Defendi o TCC em dezembro e me formo em Sistemas de Informação, no IFSULDEMINAS, em abril de 2027. **Procuro minha primeira vaga como desenvolvedor: estágio, trainee ou júnior em back-end.** Prefiro remoto, aceito híbrido e presencial, e posso mudar de cidade.

**[Portfólio](https://p3drobitencourt.github.io)** · **[Currículo em PDF](https://p3drobitencourt.github.io/Pedro-Bitencourt-Curriculo.pdf)** · **[LinkedIn](https://www.linkedin.com/in/-pedrobitencourt/)** · **[E-mail](mailto:pedro.b1tencourt2801@gmail.com)**

## Do primeiro repositório até aqui

<picture><source media="(max-width: 1011px)" srcset="assets/cafezal-m.svg"><img src="assets/cafezal.svg" width="100%" alt="Fileira de 53 pés de café, um por repositório, de 2023 a 2026. Os mais altos são ClickSmile e Smart Barter; antes deles aparecem os exercícios em C e o Dabar. Marcos: 2023, entrada na faculdade; 2025, entrada na Intertel; 2026, 2º lugar na Inovatec e TCC defendido."></picture>

Cada pé de café é um repositório público em que trabalhei, na ordem em que comecei. Quanto mais alto, mais commits meus.

## ClickSmile

<a href="https://click-smile.vercel.app"><img src="assets/clicksmile.jpg" width="100%" alt="Telas do ClickSmile com dados de exemplo: a agenda semanal do dentista e, no celular do paciente, o aviso de que o horário acabou de ser reservado."></a>

Agenda para clínicas odontológicas. O paciente encontra o dentista no mapa, conversa pelo chat e marca a consulta. Se dois pacientes pedem o mesmo horário ao mesmo tempo, o banco aceita um só, e o outro recebe o aviso da imagem.

Várias clínicas usam o mesmo sistema, e cada uma só enxerga os próprios dados. O projeto é meu, feito com apoio de agentes de IA.

Java 21, Spring Boot, Spring Data JPA, PostgreSQL e Angular. No código, veja [a trava de horário](https://github.com/p3drobitencourt/ClickSmile/blob/main/backend/src/main/resources/db/migration/V1__clicksmile_mvp.sql), [a separação entre clínicas](https://github.com/p3drobitencourt/ClickSmile/blob/main/backend/src/main/java/projetosSpringcom/example/ClickSmile/security/TenantAspect.java) e [os testes](https://github.com/p3drobitencourt/ClickSmile/blob/main/backend/src/test/java/projetosSpringcom/example/ClickSmile/service/AgendamentoServiceTest.java).

**[Abrir a demonstração](https://click-smile.vercel.app)** · **[Ver o código](https://github.com/p3drobitencourt/ClickSmile)**

## Smart Barter, meu TCC

<a href="https://github.com/LuisGustavo52/smartBarter"><img src="assets/smart-barter.jpg" width="100%" alt="Telas do Smart Barter com dados de exemplo: o histórico de uma troca, da proposta à liquidação, e o checkout que converte 25 toneladas de adubo em 38 sacas de café."></a>

O cafeicultor pega o adubo hoje e paga com sacas da próxima safra. O sistema calcula a troca e registra o acordo em blockchain, da proposta à liquidação.

Fiz em dupla com [Luis Gustavo Teodoro da Silva](https://github.com/LuisGustavo52). Minha parte: checkout, cálculo das sacas, notificações, histórico e nota de reputação. A blockchain local perdia o histórico a cada reinício, então criei [um serviço que copia cada evento para o banco](https://github.com/LuisGustavo52/smartBarter/blob/main/api/src/historico/historico-indexer.service.ts). É um MVP em rede local.

TypeScript, NestJS, Next.js, PostgreSQL e Solidity.

**[Ver o código](https://github.com/LuisGustavo52/smartBarter)**

## Também fiz

- **[Dabar](https://github.com/p3drobitencourt/Dabar)**, aplicativo Android de resumos em áudio, em grupo de quatro. Fiz o acesso a dados, as metas, os lembretes e a navegação. Java, Room e Firebase.
- **[Retromaster](https://github.com/LuisGustavo52/CRUD-spring-tdi-II)**, cadastro de máquinas, em dupla. Fiz o módulo de fabricantes. Spring Boot, Thymeleaf e MySQL.
- **[Chat com sockets](https://github.com/p3drobitencourt/EstudoChatUDP)**, conversa entre dois computadores, sem servidor. Java puro.
- **[Assistente RAG](https://github.com/p3drobitencourt/APIFLASK-ChatBot)**, API que responde a partir de textos próprios, em dupla. Python, Flask, pgvector e Gemini.
- **[Hospitais do SUS](https://github.com/LuisGustavo52/cd-ranking-hospitais-DATASUS)**, análise de internações em Minas Gerais, em grupo de quatro. Fiz o dashboard e revisei os cálculos. Python e Streamlit.
- **easyGrão**, 2º lugar na feira Inovatec 2026, em equipe de quatro.
- **Site da Intertel**, o provedor em que trabalho com atendimento e apoio à infraestrutura. React e TypeScript.

## Estudando agora

Spring Security, Docker, Angular e testes de integração. Já aparecem no ClickSmile, e estudo para dominar cada parte. Em 2026 concluí CCNA: Introduction to Networks, da Cisco, e AWS Academy Generative AI Foundations. Meu inglês é básico.
