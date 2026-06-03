# teachMe! — Documento de Construção (Building / Design)

> Documento-norte do projeto. Registra **a visão, o que queremos atender, as ideias e as decisões**.
> É um documento vivo: vamos evoluindo conforme decidimos cada peça.
>
> **Status:** 🟢 **MVP construído** — todas as 6 skills criadas (learn, study, practice, review, note, setup). Próximo: testar na prática.
> **Idioma:** 🇬🇧 Casca em inglês (nomes de skills, docs, estrutura — padrão do ecossistema) · 🌐 experiência poliglota (o aluno usa em qualquer idioma; o sistema se adapta)
> **Última atualização:** 2026-06-02

---

## 0. A estrela-guia 🌟

> **APRENDER.** O ponto é o usuário *aprender* — de verdade. (É o nome do projeto: *teach me*.)

Esse é o propósito que governa **todas** as decisões. Notas, retenção, organização, conexão — são
*ferramentas a serviço de aprender*. Só existem se ajudarem nisso; se atrapalharem, saem. O sucesso
do teachMe! se mede em **quanto o usuário aprendeu**, não em quantas notas ele acumulou.

> ⚖️ **Pergunta-teste de toda decisão:** *"isso ajuda a pessoa a APRENDER, ou só gera mais notas/trabalho?"*
> Se não ajuda a aprender, está errado. Evitar o "cemitério de anotações" (bonito, organizado, inútil).

### 🌍 É um produto, não só pra mim
Construo isso primeiro pra **mim**, mas o objetivo é **disponibilizar pra qualquer pessoa que queira aprender**.
Consequência de design: o sistema **não assume** como o usuário aprende — ele **pergunta** (na entrevista
`/setup`) e se adapta. O que seria fixo "pro Vinícius" vira *parâmetro do usuário*.

### 📚 Princípio inegociável: CONTEÚDO FUNDAMENTADO (não achismo)
O teachMe! **não inventa nem ensina "achismo".** O conhecimento real é feito de **conceitos estabelecidos,
com nome próprio, que existem na literatura** — e o sistema os apresenta **pelo nome, com a referência de onde vêm**.

- Escrita → *jornada do herói* (Campbell), *show don't tell*, técnica da empatia…
- Arquitetura de software → *arquitetura hexagonal* (Cockburn), *SOLID*, *DDD*…
- Toda área tem seus frameworks, técnicas, autores e escolas — ensinar é conectar o usuário a eles.

**Por que é inegociável:**
1. **Combate o "entendo raso" na raiz** — um conceito nomeado é um *gancho* pra aprofundar (pesquisar, achar na literatura).
2. **Dá o vocabulário da área** — aprender de verdade é aprender a *falar a língua* do campo.
3. **Confiabilidade / anti-alucinação** — com referência o usuário pode **verificar**; sem ela, confia cego (e LLM erra).

> Implicação de design: o sistema **ancora o conteúdo em fontes reais** (usa deep-research / WebSearch),
> cita os conceitos pelo nome e a origem. A diferença entre **afirmar** e **fundamentar**.

---

## 1. Visão

**teachMe!** é um conjunto de *skills* e *agents* para o Claude Code cujo fim é **fazer a pessoa aprender**
qualquer assunto — entender de verdade, reter, e se tornar autônoma pra aprender.

Ele cobre o **ciclo de aprendizado inteiro** (ver seção 1.1), e assume papéis diferentes conforme o momento:
**professor** (guia e explica), **parceiro** (estuda junto e desafia) e **treinador** (cobra prática e revisão).

As **ferramentas** a serviço de aprender:
- **Notas** pra processar e estruturar o que se aprende (o Claude ajuda *e ensina* a anotar).
- **Retenção** (revisão espaçada + prática ativa) → não adianta aprender e esquecer.
- **Conexão** entre conceitos → aprender de verdade é uma teia que se entende, não fatos soltos.
- **Autonomia** → aprender a aprender é, em si, aprender; os andaimes do Claude vão saindo com o tempo.

### Princípio orientador
> Aprender é o fim. Tudo o mais — anotar, lembrar, conectar, praticar — são ferramentas que
> transformam informação em entendimento e tornam a pessoa capaz de aprender sozinha.

---

## 1.1. As 4 dores do aprendizado (e como o sistema ataca cada uma)

O ciclo de aprendizado quebra em 4 pontos — o teachMe! precisa cobrir os 4, em sequência:

| Etapa | Dor | Como o sistema ataca |
|-------|-----|----------------------|
| 🧭 **Começar** | "Não sei por onde começar" | Dá direção: avalia onde você está, monta um caminho/sequência pro objetivo. |
| 🎯 **Manter foco** | "Não termino / disperso" | Mantém o fio: lembra onde você parou, segura o escopo, evita pular de assunto. |
| 🔬 **Aprofundar** | "Entendo raso" | Força profundidade: Feynman, socrático, "explica de novo", aplicar de verdade. |
| 🔁 **Reter** | "Esqueço o que aprendo" | Garante retenção: revisão espaçada + prática ativa sobre o que já foi aprendido. |

> Antes eu centrava demais em **Reter**. Mas as 4 dores são do mesmo usuário ao mesmo tempo —
> o sistema tem que cobrir o caminho da largada à retenção, não só o final.

---

## 1.1.0. Dois níveis: a JORNADA e a SESSÃO 🛤️

O usuário chega de duas formas, e o sistema atende as duas:

1. **🛤️ Nível JORNADA (objetivo de longo prazo)** — *"quero fazer A-Life"*, *"quero construir um jogo"*,
   *"quero entender IA a fundo"*. Aqui o usuário não quer uma aula — quer um **caminho completo do zero ao
   objetivo**: *"pra chegar lá, estude isso → isso → isso, nessa ordem, com essas referências, um passo de
   cada vez."* É um **roadmap de aprendizado personalizado** (tipo roadmap.sh, mas feito *pra ele*, do nível
   atual até o objetivo específico).

2. **📖 Nível SESSÃO (aprender algo pontual)** — *"me ensina derivada"*. Um tópico específico, ensinado com
   panorama → processo → exemplo → prática (ver 1.1.1 e 1.2).

> A jornada é o **mapa da viagem**; cada sessão é **um trecho percorrido**. A jornada dá sentido e
> direção às sessões — cada sessão é um passo visível rumo ao sonho.

### Por que a jornada é tão poderosa (ataca 3 coisas de uma vez)
- 🧭 **"Não sei por onde começar"** → o path dá o primeiro passo, óbvio e concreto.
- 🎯 **"Disperso / não termino"** → o caminho segura no trilho, um passo de cada vez.
- 💪 **Motivação** → cada passo é uma vitória visível rumo ao objetivo → não desiste.

### Como a jornada reaproveita o que já temos
- **deep-research** (skill já existente) → acha as melhores **referências** de cada etapa.
- **mapeamento + ordem** (1.1.1) → sequencia o caminho.
- **4 tipos de conhecimento** (1.2) → cada etapa do path tem seu modo de estudo.
- **retenção** → revisão ao longo de toda a jornada.

> Implicação de design: o sistema guarda a **jornada ativa** no perfil (objetivo, etapas, onde o usuário está)
> e, a cada sessão, sabe "qual o próximo passo rumo ao objetivo".

---

## 1.1.1. Mapeamento, ordem e apresentação — o sistema ARQUITETA o aprendizado 🗺️

> Antes de *ensinar*, o sistema **estrutura o assunto**. Isso eleva o teachMe! de "responde perguntas"
> para "arquiteta o aprendizado". É o que acontece **primeiro** quando o usuário diz "quero aprender X".

São três camadas distintas, cada uma atacando uma dor:

| Camada | O que é | Dor que ataca | Técnica (evidência) |
|--------|---------|---------------|---------------------|
| 🗺️ **Mapeamento** | *O que* existe e como as peças se conectam (conceitos, pré-requisitos, o todo) | "entendo raso" — vejo o mapa, não pedaços soltos | *Knowledge / curriculum mapping* |
| 📊 **Ordem** | *Em que sequência* aprender, respeitando pré-requisitos (fundamento → avançado) | "não sei começar" + "disperso" — dá trilho | *Sequenciamento por pré-requisitos* |
| 🎨 **Apresentação** | *Como* o conteúdo é mostrado (passo a passo, tabela, diagrama, analogia, simples→técnico) | "entendo raso" — faz a ficha cair | *Dual coding, do concreto ao abstrato* |

### Exemplo (cálculo)
- 🗺️ **Mapa**: limites ↔ derivadas ↔ integrais, e como se conectam.
- 📊 **Ordem**: limites → derivadas → integrais (não dá pra derivar sem entender limite).
- 🎨 **Apresentação**: cada conceito do concreto (gráfico, analogia) ao abstrato (a definição formal).

### Conexão com referência
O **education-agent-skills** já tem "Backwards Design Unit Planner" e "Spaced Practice Scheduler" =
mapeamento + ordem com evidência. **Backwards design**: define o objetivo final → mapeia o que é preciso →
sequencia de trás pra frente. Não inventamos do zero; adotamos a técnica.

---

## 1.2. Tipos de conhecimento — cada um se aprende de um jeito 🧠

> **Insight central da arquitetura:** o conteúdo NÃO é uniforme. Estudar matemática com flashcards de
> revisão espaçada seria péssimo; estudar geografia com "resolva 30 exercícios" não faz sentido; escrita
> nem tem "resposta certa". **Uma skill genérica de "estudar" não serve pra todos.** O sistema reconhece
> o *tipo* de conhecimento e adapta o método.

| Tipo | Exemplos | Como se aprende | Modo do sistema |
|------|----------|-----------------|-----------------|
| 🔢 **Procedimental / exatas** | Matemática, estrutura de dados, algoritmos | Entender o processo → **praticar muito** até automatizar. Resposta certa definitiva. | **Prática**: ensina o processo + bateria de exercícios + correção rigorosa. |
| 🌍 **Factual / teórico** | Geologia, geografia, biologia | Muita info a **reter e conectar** + entender os "porquês". | **Retenção**: notas conectadas + revisão espaçada + elaboração. |
| 🏗️ **Conceitual / tech** | IA, arquitetura de software | Entender **modelos mentais e trade-offs**. Raramente há "a" resposta. | **Conceitual**: discussão, comparação, Feynman, aplicar em casos. |
| ✍️ **Criativo / ofício** | Escrita, game design | Aprende-se **fazendo e recebendo crítica**. Subjetivo. | **Ofício**: você produz → eu critico → itera. |

### Como isso resolve a tensão "genérico vs. útil"
Ser genérico ("aprender qualquer coisa") sem virar genérico demais (não servir bem pra nada):
o sistema **identifica o tipo** (pergunta ou infere) e **escolhe a abordagem certa**. Não é uma skill
`/estudar` que faz tudo igual — é o método se moldando ao conteúdo.

### Anatomia do "modo prática" (tipo procedimental) 🔢
Não é só "toma 30 exercícios". A profundidade vem de **mostrar o panorama e o processo ANTES de praticar**
— é o que separa decorar uma fórmula de *entender de verdade*. Combate direto à dor "entendo raso".

1. **🗺️ Panorama** — *"existem N maneiras de resolver isso"*. Mostra o leque de abordagens
   (ex.: derivada → regra da cadeia / do produto / do quociente) e **quando usar cada uma**.
2. **📋 Processo** — passo a passo organizado de cada abordagem (*"pra derivar isso: passo 1… 2… 3…"*).
   Um método claro e replicável, não um truque solto.
3. **👁️ Exemplo resolvido** — o Claude resolve um na sua frente **narrando o porquê de cada passo**
   (técnica de *worked examples* + modelagem do especialista — alta evidência pra procedimental).
4. **✍️ Prática** — aí sim você resolve vários, com correção rigorosa e dificuldade adaptativa.
5. **🔁 Retenção** — volta dias depois (revisão espaçada) pra não esquecer o processo.

> Os passos 1–2 (panorama + processo) são a diferença entre "sei fazer um caso específico" e
> "entendo o terreno e sei escolher o caminho". Aplicável além de exatas: qualquer coisa com método tem
> um panorama de abordagens e um passo a passo a explicitar.

### Perfil de interesses (info, não limite)
Áreas de interesse do usuário-piloto (Vinícius): forte em **exatas** (onde há resposta certa — mat., EDA),
mas com interesse amplo em **teóricas** (geologia, geografia, biologia), **tech** (IA, arquitetura de software)
e **criativas** (escrita, game design). Isso vira info de perfil pra **calibrar**, não pra restringir — ex.:
sabendo que tende a exatas, o sistema pode reforçar o rigor onde ele é forte e dar mais andaime nos teóricos.

---

## 1.3. Exercícios — o motor do aprendizado 🏋️

> Exercícios são a ferramenta mais poderosa do sistema porque atacam **três dores de uma vez**.
> Não são uma etapa isolada — são o **motor** que liga prática, retenção e diagnóstico.

### Por que são tão centrais
- 🔁 **Retenção** — resolver é *active recall* puro (recuperar da memória > reler). A forma mais forte de não esquecer.
- 🔬 **Profundidade** — só fazendo se descobre se *entendeu* ou só *achou que entendeu*. Expõe o "entendo raso" na hora.
- 📊 **Diagnóstico** — onde o usuário erra mostra o que revisar. **O erro vira informação** que realimenta o sistema.

### O tipo de exercício depende do tipo de conhecimento (ver 1.2)
| Tipo | Que "exercício" faz sentido |
|------|------------------------------|
| 🔢 Procedimental | Problemas com resposta certa, dificuldade crescente |
| 🌍 Factual | Recall ("o que é X?"), associação, "explique com suas palavras" |
| 🏗️ Conceitual | "Qual abordagem nesse cenário e por quê?", comparar trade-offs |
| ✍️ Criativo | Produzir algo + receber crítica (o exercício *é* criar) |

### O que faz um BOM exercício (com evidência)
- **Dificuldade desejável**: nem fácil (tédio) nem difícil demais (frustração). Adaptativo: <60% acerto facilita, >70% dificulta.
- **Feedback que ensina**: não só "errou" — *por que* errou e como pensar certo.
- **Interleaving**: misturar tipos pra aprender a *escolher* a abordagem, não só executar.
- **Hint ladder** (andaimes que somem): começa com dicas, vai tirando o apoio até o usuário fazer sozinho.

> Implicação de design: erros não são descartados — viram entrada pra revisão espaçada e pro diagnóstico de lacunas.

---

## 2. O que queremos atender (objetivos)

> Ordenados por prioridade. **Retenção é a dor #1** — tudo serve a ela.

- [ ] **🎯 RETENÇÃO (dor #1)**: garantir que eu lembro do que estudo — revisão espaçada + prática ativa
      em cima das minhas notas. Esse é o coração do sistema.
- [ ] **Captura sem fricção**: anotar tem que ser fácil. Aceitar conhecimento por 3 portas:
      (a) notas cruas que eu jogo, (b) capturado da própria conversa, (c) extraído de material (PDF/link/texto).
- [ ] **Organização automática**: o Claude limpa, estrutura e **conecta** minhas notas bagunçadas
      (links entre conceitos relacionados) — eu não preciso ser bom nisso.
- [ ] **Genérico**: servir para *qualquer* assunto — o domínio é um *parâmetro*, não está embutido
      na arquitetura. Diferente de soluções que só fazem idiomas ou só processam PDFs.
- [ ] **Personalizado e persistente**: o sistema me conhece e evolui comigo — começa com uma
      mini-entrevista e **refina conforme conversa** (não um formulário congelado).
- [ ] **Baseado em métodos com evidência**: spaced repetition, active recall, interleaving, Feynman —
      não "achismo pedagógico".
- [ ] **Automatizado no chato**: backup de progresso, "bem-vindo + onde você parou" no início.

### Não-objetivos (por enquanto)
- Não é um app web/SaaS — vive dentro do Claude Code (arquivos locais).
- Não substitui fontes (livros, cursos) — orquestra o estudo em cima delas.

---

## 3. As 3 peças e o papel de cada uma

| Peça | O que é | Papel no teachMe! |
|------|---------|-------------------|
| **Skills** | Procedimentos reutilizáveis (`SKILL.md` + processo) invocados por `/nome` | Carregam o **método pedagógico** certo para cada modo de estudo. |
| **Agents** (subagentes) | Instâncias focadas que rodam em paralelo e devolvem só o resultado | **Trabalho pesado/paralelo**: pesquisar fontes, avaliação "cega" independente. |
| **Memória** | Arquivos persistentes de perfil + progresso | **Personalização que persiste** entre sessões (quem sou, nível, onde travei). |

### Por que perfil vai na memória, não num prompt
Um "Claude, seja um professor..." jogado no chat é a versão frágil: não persiste, não tem método,
não se adapta ao histórico. A forma boa:
- **Perfil do aluno (eu)** → vai pra **memória** (persiste sempre).
- **Perfil do professor** (socrático, usa analogias, não dá a resposta de cara) → embutido nas **skills**.

---

## 4. O fluxo central (notas → retenção)

As notas são o meio; a retenção é o fim. O sistema é um ciclo:

```
   Eu estudo / converso com o Claude
            │
            ▼
   📝 CAPTURAR   → jogo notas cruas (/anotar), o Claude captura da conversa,
            │       ou extrai de material (PDF/link/texto)
            ▼
   🗂️  ORGANIZAR → o Claude limpa, estrutura e CONECTA com notas antigas
            │       (links [[entre conceitos]])
            ▼
   🔍 REVISAR    → o Claude me mostra as notas, acha buracos (Feynman),
            │       me faz perguntas sobre elas (active recall)
            ▼
   🔁 RELEMBRAR  → revisão espaçada: "faz 5 dias que você anotou X, bora revisar?"
            │       ← este é o objetivo final: RETENÇÃO
            └──────► (volta a alimentar o ciclo)
```

## 4.1. Arquitetura proposta (rascunho)

```
teachMe!/
├── BUILDING.md            ← este documento
├── .claude/
│   ├── skills/
│   │   ├── anotar/         → CAPTURA: recebe nota crua / da conversa / de material
│   │   ├── organizar/      → ORGANIZA: limpa, estrutura e conecta notas
│   │   ├── revisar/        → REVISA + RELEMBRA: active recall + revisão espaçada (coração)
│   │   ├── feynman/        → eu explico uma nota, o sistema acha as lacunas
│   │   └── setup/          → mini-entrevista de onboarding (cria o perfil-aluno)
│   ├── agents/             → subagentes (avaliador "cego", pesquisador de material...)
│   └── hooks/              → automações (backup, "bem-vindo + o que revisar hoje")
├── notas/                  → 📒 o "segundo cérebro": notas em Markdown interligadas ([[links]])
│   └── <tópico>.md         →     cada nota com frontmatter (tags, criada-em, próxima-revisão...)
└── data/
    ├── perfil-aluno.md     → quem sou, como aprendo (começa na entrevista, evolui sozinho)
    └── revisao.json        → fila de revisão espaçada (qual nota revisar e quando)
```

> ⚠️ Rascunho — nomes e divisão das skills ainda a refinar. Formato de notas: **Markdown interligado**
> (legível, portátil, compatível com Obsidian no futuro). Decisão registrada na seção 8.

---

## 5. Ideias de skills (backlog)

> Mapeadas ao fluxo capturar → organizar → revisar → relembrar.

| Skill | Etapa | O que faz | Prioridade |
|-------|-------|-----------|:----------:|
| `/anotar` | 📝 Capturar | Recebe nota crua (minha), da conversa, ou extrai de material | Alta |
| `/organizar` | 🗂️ Organizar | Limpa, estrutura e conecta a nota com as antigas (links) | Alta |
| `/revisar` | 🔍🔁 Revisar+Relembrar | **Coração**: active recall + revisão espaçada das notas | **MÁXIMA** |
| `/feynman` | 🔍 Revisar | Eu explico uma nota, o sistema acha os buracos | Média |
| `/setup` | (base) | Mini-entrevista de onboarding → cria o perfil-aluno | Alta |
| `/progresso` | (apoio) | Dashboard: o que dominei, o que está fraco, o que revisar hoje | Média |
| `/explicar` | (apoio) | Explica um conceito em camadas + analogias (vira nota depois) | Baixa |

---

## 6. Métodos pedagógicos a embutir

- **Spaced Repetition (revisão espaçada)** — revisar em intervalos crescentes pra vencer a curva do esquecimento. Possível algoritmo: SM-2.
- **Active Recall (prática ativa)** — forçar lembrar antes de ver a resposta (vs. reler passivamente).
- **Interleaving** — misturar tópicos relacionados na prática.
- **Método Feynman** — ensinar de volta pra revelar lacunas; "o porquê antes do como".
- **Método Socrático** — guiar por perguntas, sem entregar a resposta de cara.
- **Dificuldade adaptativa** — <60% acerto → facilita; >70% → dificulta.
- **Carga cognitiva** — não sobrecarregar a memória de trabalho.

---

## 7. Referências pesquisadas (2026-06-01)

### Mais próximas da ideia
- **[Fluent](https://github.com/m98/fluent)** — molde quase idêntico, focado em idiomas. 12 skills (aluno + helpers),
  memória em 6 JSONs (`learner-profile`, `mistakes-db`, `mastery-db`, `spaced-repetition`...),
  hooks de backup e boas-vindas, algoritmo SM-2 + dificuldade adaptativa. **Melhor esqueleto a copiar.**
- **[tutor-skills](https://github.com/bevibing/tutor-skills)** — transforma PDFs/docs/código em "StudyVault" (Obsidian)
  com notas de conceito, diagramas ASCII, 8+ perguntas/tópico com resposta escondida, quizzes com badges de proficiência.
- **[education-agent-skills](https://github.com/GarethManning/claude-education-skills)** — biblioteca de 165 skills
  pedagógicas com **rating de evidência** (Strong/Moderate/Emerging); exclui abordagens sem base. **Fonte do método certo.**

### Filosofias / ângulos diferentes
- **[tutor-gpt](https://github.com/plastic-labs/tutor-gpt)** — Theory-of-Mind: raciocina sobre *como* ensinar e
  **reescreve os próprios prompts** conforme entende o aluno.
- **[DeepTutor](https://github.com/HKUDS/DeepTutor)** — tutores persistentes/autônomos com workspace próprio (Telegram/Discord/Slack).
- **[OpenTutor](https://github.com/zijinz456/OpenTutor)** — adapta profundidade por sinais de comportamento (fadiga, padrões de erro).
- **[OATutor](https://github.com/CAHLR/OATutor-LLM-Learner)** — Bayesian Knowledge Tracing pra estimar domínio (alternativa ao SM-2).

### Sobre o método
- [Conversational Spaced Repetition](https://davidbieber.com/snippets/2024-03-04-conversational-spaced-repetition/) — revisão espaçada via conversa, sem flashcards rígidos.
- [Feynman Technique com LLM](https://medium.com/@drjeffchagas/applying-the-feynman-technique-to-ai-e35b1d86041c) — system prompt que força analogias e "o porquê antes do como".

### Índices gerais
- [awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) · [awesome-agent-skills (1000+)](https://github.com/VoltAgent/awesome-agent-skills)

### Lições tiradas das referências
1. Memória = perfil + progresso em arquivos (todos os bons fazem isso).
2. Skills carregam o método pedagógico — não só uma persona.
3. Hooks automatizam o chato (backup, "bem-vindo + onde você parou").
4. Agentes entram pra pesquisa e avaliação independente.
5. **Diferencial do teachMe!**: ser genérico ("qualquer coisa"), combinando o melhor do Fluent (sistema)
   e do tutor-skills (material), sem ficar preso a idiomas ou a PDFs.

---

## 8. Decisões

### ✅ Já decididas
- **Escopo genérico**: estudar "de tudo". O domínio é um *parâmetro* em runtime, não está embutido. Não travar num nicho.
- **Dor #1 = RETENÇÃO**: o coração do sistema é a revisão (active recall + spaced repetition). Notas são meio, não fim.
- **Captura pelas 3 portas**: nota crua, capturada da conversa, e extraída de material (PDF/link/texto).
- **Formato das notas = Markdown interligado** (links `[[...]]`): legível, portátil, futuro-compatível com Obsidian.
- **Perfil = entrevista + evolução**: mini-entrevista de onboarding como ponto de partida, refinada conforme conversa.
- **🆕 Ensinar o método, não só executar**: o sistema também me ENSINA a tomar e organizar minhas próprias notas
  (ex.: como extrair conhecimento de livros) — com andaimes que vão saindo conforme eu aprendo. Ver seção 10.

### ⏳ Ainda em aberto
- [ ] **Algoritmo de revisão**: SM-2 (simples) vs. BKT (sofisticado) vs. conversacional?
- [ ] **Método de anotação a ensinar**: Cornell? Zettelkasten? Mapas mentais? Outline? (provavelmente ensinar mais de um)
- [ ] **Por onde começar a construir**: o perfil-aluno (`/setup`) ou a skill-coração (`/revisar`)?

---

## 9. Log de decisões

| Data | Decisão | Motivo |
|------|---------|--------|
| 2026-06-01 | Criar este BUILDING.md como documento-norte | Registrar visão/ideias antes de codar |
| 2026-06-01 | Pesquisar referências antes de construir | Aprender com o que já existe (Fluent, tutor-skills, etc.) |
| 2026-06-01 | Foco em **notas → retenção** (dor #1) | Usuário não anota bem e quer organizar conhecimento, mas o fim é lembrar |
| 2026-06-01 | Escopo **genérico**, domínio como parâmetro | "Estudar de tudo" — não faz sentido travar num nicho |
| 2026-06-01 | Captura pelas **3 portas** + notas em **Markdown** | Aceitar conhecimento de qualquer fonte; formato legível e portátil |
| 2026-06-01 | Perfil por **entrevista que evolui** | Conhecer o usuário sem formulário congelado (inspirado no tutor-gpt) |
| 2026-06-01 | **Ensinar a anotar**, não só anotar pelo usuário | Usuário quer aprender a tomar/organizar suas próprias notas (ex.: de livros) |
| 2026-06-01 | 🌟 **Estrela-guia: desenvolver conhecimento** (não acumular notas) | Usuário: "eu quero aprender as coisas, desenvolver o meu conhecimento" — é o propósito-raiz |
| 2026-06-01 | 🌟 Estrela-guia refinada para **APRENDER** (notas viram ferramenta, não co-protagonista) | Usuário: "o meu ponto é aprender" — é o nome do projeto (teach me) |
| 2026-06-01 | Cobrir as **4 dores do ciclo** (começar/foco/aprofundar/reter), não só reter | Usuário marcou as 4 dores — o ciclo quebra inteiro, não só no final |
| 2026-06-01 | 🌍 Vira **produto pra qualquer um** → sistema PERGUNTA como o usuário aprende | Usuário: "gostaria de deixar disponível pra qualquer um usar" |
| 2026-06-01 | Papéis flexíveis: **professor / parceiro / treinador** conforme o momento | Usuário escolheu "os três, dependendo do momento" |
| 2026-06-01 | 🧠 **Método se adapta ao TIPO de conhecimento** (procedimental/factual/conceitual/criativo) | Usuário notou: matemática se pratica, geografia se retém, escrita se faz — não dá pra tratar igual |
| 2026-06-01 | 🗺️ Modo prática = **panorama (N maneiras) + processo passo a passo ANTES da prática** | Usuário: "mostra as N maneiras de resolver / um passo a passo organizado pra derivada" — combate o "entendo raso" |
| 2026-06-01 | 🗺️ Sistema **arquiteta o aprendizado**: mapeamento + ordem + apresentação ANTES de ensinar | Usuário: "o mapeamento, a ordem e a apresentação do conteúdo são relevantes" |
| 2026-06-01 | 🛤️ Dois níveis: **JORNADA** (roadmap do zero ao objetivo, com referências) e **SESSÃO** (tópico pontual) | Usuário: "quero fazer A-Life → estude isso, isso e isso, com referências, um path passo a passo" |
| 2026-06-02 | 🏋️ **Exercícios = motor** (retenção + profundidade + diagnóstico); erro vira informação | Usuário: "uma das ferramentas para aprender são exercícios" |
| 2026-06-02 | 📚 **Princípio inegociável: conteúdo fundamentado** — conceitos nomeados + referências reais, não achismo | Usuário: "fundamentar o conteúdo — jornada do herói, arquitetura hexagonal — apresentar os conceitos e trazer referências" |
| 2026-06-02 | 🇬🇧 **Idioma de distribuição = inglês**; conceito FECHADO → partir para estruturação real | Usuário: "o principal método de distribuição é em inglês, e já partir pra estruturação real ao invés de refinar conceito" |
| 2026-06-02 | 🌐 **Casca em inglês** (nomes de skills) + **experiência poliglota** (aluno usa em qualquer idioma) | Usuário: "pode ser usado em qualquer linguagem, mas os nomes das skills em inglês" |
| 2026-06-02 | 🛠️ Estrutura criada + **skill `/learn` construída** (1ª skill, ponta-a-ponta) + README | Conceito fechado → execução; `learn` é a porta de entrada (jornada) |
| 2026-06-02 | ✅ **Todas as 6 skills construídas**: learn, study, practice, review, note, setup | Completar o ciclo de aprendizado inteiro (jornada → sessão → prática → retenção → notas → perfil) |
| 2026-06-02 | 🐛 Corrigido: caminhos das skills agora explícitos a `<project-root>/data/` | `/learn` salvava jornada dentro da pasta da skill (cwd ambíguo); padronizado em todas |
| 2026-06-02 | 📚 Skill **`/reading`** + regra compartilhada de recomendação de livros (reais, em camadas) + `/study` e `/learn` recomendam leituras | Usuário: "queria saber livros que me ajudam a aprofundar no assunto" |
| 2026-06-02 | 🔍 **`/note` ganha "review mode"**: revisa nota existente (path/link, ex. Obsidian), 4 lentes, edita só com aprovação | Usuário: "passar o link/path de uma nota minha pro Claude ler, analisar e dar sugestões" |

---

## 10. Ensinar a anotar (não só anotar pelo usuário)

> Princípio: **o sistema me torna autônomo, não dependente.** O ato de organizar a nota É parte do
> aprender — decidir o que importa, resumir, conectar conceitos é processamento ativo que gera retenção.
> Se o Claude faz 100%, ele rouba justamente o exercício que fixa o conhecimento (a dor #1).

### Andaimes que desaparecem (*fading scaffolding*)
O nível de ajuda diminui conforme eu aprendo o método:

| Nível | O que o Claude faz | O que eu faço |
|-------|--------------------|---------------|
| 🟢 Iniciante | Faz a nota JUNTO comigo e **explica o porquê** de cada escolha | Observo e tento junto |
| 🟡 Praticando | Eu faço a nota; o Claude **revisa e dá feedback** ("faltou conectar com X") | Faço, recebo crítica |
| 🔵 Autônomo | Eu faço sozinho; o Claude só **confere quando eu peço** | Voo sozinho |

### Casos concretos que o sistema deve ensinar
- **Como tirar conhecimento de um livro**: o que sublinhar/ignorar, como transformar um capítulo em poucas
  notas atômicas, como não copiar o texto (e sim reescrever com minhas palavras — que é o que fixa).
- **Como organizar/conectar**: quando criar uma nota nova vs. expandir uma existente, como ligar conceitos
  (`[[links]]`), como dar nomes/títulos úteis.
- **Métodos de anotação** (ensinar e deixar eu escolher): Cornell, Zettelkasten (notas atômicas + links),
  outline, mapas mentais — qual usar pra cada tipo de material.

### Implicação nas skills
- `/anotar` e `/organizar` ganham um **"modo professor"**: além de produzir a nota, mostram o raciocínio
  e me dão a chance de fazer antes (em vez de entregar pronto).
- O **perfil-aluno** registra meu nível em "saber anotar" — pra calibrar quanto andaime oferecer.
