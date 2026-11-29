# ⏰ Hora Certa — Tecnologia e cuidado na rotina de saúde

**Um aplicativo desenvolvido para ajudar pessoas idosas a não esquecerem seus medicamentos e compromissos médicos.**

Projeto individual de Design Thinking, desenvolvido desde a identificação do problema até a criação de um protótipo interativo.

**Protótipo:** https://claude.ai/artifact/JMU2k6JbJXD8CdUnnTj4Ep

**Arquivo do protótipo:** [`hora-certa-app.html`](hora-certa-app.html)

**Pesquisa:** https://docs.google.com/forms/d/e/1FAIpQLSdaKto4e8HjI7Ldu4TRiYf7yrg9a8qwTccCojzjzAQKFA6zGA/viewform

**GitHub:** https://github.com/thiagooliveira260308-byte

---

## 1. Sobre o projeto

O Hora Certa surgiu a partir da identificação de uma dificuldade presente na rotina de muitas pessoas idosas: organizar os horários dos medicamentos e acompanhar consultas e exames médicos.

Com o passar dos anos, algumas pessoas precisam administrar diferentes medicamentos ao longo do dia, além de manter uma agenda frequente de compromissos médicos. Nesse cenário, esquecer um horário ou confundir uma data pode gerar preocupação e comprometer a organização dos cuidados com a saúde.

As alternativas tradicionais, como anotações em papel e lembretes na memória, nem sempre são suficientes. Além disso, muitos aplicativos disponíveis apresentam interfaces complexas, com excesso de informações e funcionalidades que dificultam a utilização por pessoas com pouca familiaridade com tecnologia.

**Objetivo do projeto:** desenvolver uma solução digital simples, acessível e intuitiva que facilite o controle de medicamentos e consultas, proporcionando mais autonomia ao usuário e tranquilidade aos familiares.

## 2. Processo de Design Thinking

O desenvolvimento foi organizado em cinco etapas:

| Etapa | Atividades desenvolvidas | Objetivo |
|---|---|---|
| Empatizar | Questionário, conversas e mapa de empatia | Compreender as dificuldades dos usuários |
| Definir | Persona, jornada do usuário e definição do problema | Identificar as principais necessidades |
| Idear | Brainstorming e matriz de impacto e esforço | Selecionar as melhores soluções |
| Prototipar | Fluxograma, wireframes e protótipo interativo | Transformar as ideias em uma solução visual |
| Testar | Avaliação da navegação e usabilidade | Identificar melhorias na experiência |

## 3. Pesquisa e identificação das necessidades

Para compreender melhor o problema, foi elaborado um questionário no Google Forms com 13 perguntas, buscando conhecer os hábitos, dificuldades e necessidades relacionados ao controle de medicamentos e compromissos médicos.

A pesquisa buscou identificar:
- A frequência com que os participantes esquecem de tomar medicamentos.
- A ocorrência de consultas ou exames perdidos.
- As dificuldades de utilização de celulares e aplicativos.
- A necessidade de auxílio de familiares na organização da rotina.
- O interesse em utilizar um aplicativo de lembretes.

**Base de pesquisa:** as respostas foram organizadas em uma planilha do Google Sheets para facilitar a análise das informações.

Planilha: https://docs.google.com/spreadsheets/d/1doq38sC96d7wYBtktUgO_m0X-InoUe29QAYOmRe4Wmk/edit?usp=sharing

### Principais pontos investigados

A partir do problema identificado e das necessidades que orientaram a pesquisa, foram considerados três aspectos fundamentais:

1. **Organização:** facilitar o acompanhamento dos horários e das doses dos medicamentos.
2. **Acessibilidade:** permitir que pessoas com pouca familiaridade com tecnologia consigam utilizar o aplicativo.
3. **Segurança e tranquilidade:** oferecer a possibilidade de acompanhamento por familiares, respeitando a autonomia do usuário.

### Mapa de empatia

| Dimensão | Características identificadas |
|---|---|
| Pensa e sente | Preocupação em esquecer medicamentos e compromissos importantes |
| Vê | Anotações, receitas, caixas de medicamentos e calendários |
| Ouve | Orientações médicas e lembretes de familiares |
| Fala e faz | Procura organizar os horários e utiliza anotações para lembrar das atividades |
| Dores | Esquecimentos, dificuldade com tecnologia e excesso de informações |
| Ganhos | Mais autonomia, organização, segurança e tranquilidade |

### Persona

**Maria, 67 anos.**

Maria representa o perfil de usuário considerado durante o desenvolvimento do projeto. Ela possui uma rotina que envolve o uso de medicamentos e consultas médicas periódicas. Para organizar seus compromissos, costuma recorrer a anotações e à ajuda de familiares.

Sua principal dificuldade está em acompanhar diferentes horários e lembrar de todos os compromissos. Ela precisa de uma solução simples, com letras grandes, poucos botões e lembretes fáceis de compreender.

Seu principal objetivo é conseguir cuidar da própria rotina de saúde com mais independência.

## 4. Definição do problema

Com base no problema investigado, foi estabelecida a seguinte declaração:

**POV (Point of View):**

Pessoas idosas que possuem uma rotina de medicamentos e consultas precisam de uma maneira simples e acessível de organizar seus compromissos de saúde, pois os métodos tradicionais podem dificultar o acompanhamento dos horários e gerar esquecimentos.

### Como podemos?

1. Como podemos ajudar pessoas idosas a lembrarem de tomar seus medicamentos no horário correto?
2. Como podemos facilitar a visualização e organização das consultas médicas?
3. Como podemos oferecer mais tranquilidade aos familiares sem comprometer a autonomia dos usuários?

## 5. Ideação e escolha das soluções

Durante a etapa de ideação, foram levantadas diferentes possibilidades para solucionar o problema.

As funcionalidades foram avaliadas considerando o impacto para o usuário e a dificuldade de implementação.

| Ideia | Impacto | Esforço | Prioridade |
|---|---|---|---|
| Alarme com botão "Tomei" | Alto | Baixo | Implementar |
| Agenda de consultas | Alto | Baixo | Implementar |
| Notificação para familiares | Alto | Médio | Implementar |
| Letras grandes e navegação simples | Alto | Baixo | Implementar |
| Fotos dos medicamentos | Médio | Baixo | Evolução futura |
| Lembretes por ligação | Médio | Alto | Evolução futura |
| Leitura de receitas pela câmera | Alto | Alto | Evolução futura |
| Sistema de pontos e recompensas | Baixo | Médio | Não priorizado |

A escolha das funcionalidades priorizou a simplicidade, a acessibilidade e a resolução das principais dificuldades identificadas.

## 6. Desenvolvimento do protótipo

O protótipo do Hora Certa foi desenvolvido com foco em uma experiência intuitiva, priorizando as necessidades de pessoas idosas.

A solução foi organizada em quatro áreas principais:

**1. Hoje**
- Exibe o próximo medicamento programado.
- Apresenta o horário de administração.
- Possui um botão de destaque para marcar o medicamento como tomado.

**2. Remédios**
- Apresenta a lista de medicamentos cadastrados.
- Permite acompanhar os horários.
- Identifica os medicamentos já registrados como tomados.

**3. Consultas**
- Organiza consultas e exames.
- Destaca datas e horários.
- Apresenta lembretes antecipados.

**4. Família**
- Permite configurar o acompanhamento por um familiar de confiança.
- Prevê notificações quando um medicamento não for registrado como tomado.

### Decisões de design

O desenvolvimento da interface considerou princípios de acessibilidade e facilidade de utilização:

- Fonte Atkinson Hyperlegible, desenvolvida para favorecer a legibilidade.
- Textos com tamanho ampliado.
- Botões grandes e de fácil identificação.
- Alto contraste entre textos e elementos visuais.
- Opções de modo claro e escuro.
- Navegação simplificada.
- Linguagem direta e sem termos técnicos desnecessários.

**Protótipo interativo:** https://claude.ai/artifact/JMU2k6JbJXD8CdUnnTj4Ep

## 7. Avaliação da usabilidade

A avaliação da usabilidade foi considerada uma etapa importante para analisar se a proposta apresenta uma navegação clara e se as funcionalidades são fáceis de compreender.

Foram definidos quatro objetivos principais de avaliação:

1. Localizar o próximo medicamento.
2. Identificar e utilizar a opção "Tomei".
3. Consultar a próxima consulta médica.
4. Localizar a configuração de acompanhamento familiar.

A avaliação busca identificar possíveis dificuldades de navegação, compreensão dos botões e organização das informações, permitindo aprimorar a experiência do usuário.

## 8. Aprendizados durante o desenvolvimento

O desenvolvimento do Hora Certa demonstrou a importância de compreender o problema antes de pensar em uma solução tecnológica.

Um dos principais aprendizados foi perceber que nem sempre um aplicativo precisa ter muitas funcionalidades para ser útil. Em determinadas situações, uma interface simples, com informações claras e ações objetivas, pode proporcionar uma experiência muito melhor.

Também foi possível compreender a importância da acessibilidade no desenvolvimento de produtos digitais, principalmente quando o público possui diferentes níveis de familiaridade com tecnologia.

O processo de Design Thinking ajudou a transformar uma dificuldade cotidiana em uma proposta de solução estruturada, considerando as necessidades dos usuários em cada etapa.

## 9. Conclusão e próximos passos

O Hora Certa apresenta uma proposta de solução para um problema cotidiano que pode afetar a organização e a tranquilidade de pessoas idosas e seus familiares.

Através de uma interface simplificada, lembretes de medicamentos, organização de consultas e possibilidade de acompanhamento familiar, o projeto busca promover mais autonomia e facilitar os cuidados com a saúde.

Como possibilidades de evolução, foram identificadas:
- Inclusão de lembretes por ligação telefônica.
- Leitura de receitas médicas utilizando a câmera.
- Cadastro de fotografias dos medicamentos.
- Integração com farmácias e serviços de saúde.
- Desenvolvimento de uma versão direcionada a cuidadores.

O projeto também apresenta oportunidades de melhoria relacionadas à ampliação da pesquisa e ao aprimoramento contínuo da experiência de utilização.

**O principal objetivo do Hora Certa é mostrar como a tecnologia pode ser utilizada para resolver problemas reais, tornando atividades importantes do cotidiano mais simples e acessíveis.**

---

## Ferramentas utilizadas

- Google Forms: elaboração e aplicação do questionário.
- Google Sheets: organização das respostas da pesquisa.
- HTML, CSS e JavaScript: desenvolvimento do protótipo.
- Atkinson Hyperlegible: tipografia com foco em legibilidade.
- Design Thinking: metodologia utilizada durante o desenvolvimento.

---

**Projeto acadêmico individual de Design Thinking.**

Desenvolvido por Thiago Jesus — [GitHub](https://github.com/thiagooliveira260308-byte).
