# Miniguia de Estudos: Hackathons

Esse repositório é o resultado do desafio de projeto da DIO, onde a proposta era usar o NotebookLM como ferramenta de aprendizagem ativa. Escolhi o tema **Hackathons** e usei esse espaço pra documentar todo o processo — desde as fontes que escolhi até o miniguia final.

---

## Por que Hackathons?

Fui a um meetup da CodeCon recentemente e uma das palestrantes era organizadora de hackathons. A palestra me deixou curiosa sobre como esses eventos realmente funcionam por trás dos bastidores — não só o "hackathon é legal e tem prêmio", mas como uma equipe se organiza, o que os jurados olham, como estruturar um pitch. Então resolvi juntar tudo isso aqui.

O que eu queria entender melhor:

- Como um hackathon é estruturado na prática, na visão de quem organiza;
- Os diferentes formatos (presencial, remoto, corporativo, universitário) e quando cada um faz sentido;
- Como equipes se organizam durante o evento;
- O que pesa na avaliação de jurados e organizadores;
- E, no fim, me sentir mais preparado pra participar (quem sabe até organizar) de um hackathon.

---

## Fontes usadas

Essas foram as fontes que carreguei no NotebookLM:

| # | Fonte | Tipo | Link |
|---|-------|------|------|
| 1 | Como Organizar um Hackathon — Guia (UFPR) | PDF acadêmico | [link](https://acervodigital.ufpr.br/xmlui/bitstream/handle/1884/87565/REA-EXT-003%20(2024)%20Como%20organizar%20um%20Hackathon.pdf?sequence=2&isAllowed=y) |
| 2 | Hackathon Organizer Guide — Major League Hacking | Guia online | [link](https://guide.mlh.com/) |
| 3 | What To Expect At A Hackathon — MLH | Artigo | [link](https://news.mlh.io/what-to-expect-at-a-hackathon-01-06-2026) |
| 4 | 5 Dicas para seu primeiro Hackathon | Artigo (Medium) | [link](https://medium.com/orangejuicefc/05-dicas-para-seu-primeiro-hackathon-1877f2a5cfeb) |
| 5 | Guía: qué es un hackathon y cómo organizar uno | Guia online | [link](https://hackathonspain.com/guia-hackathon/) |

Peguei uma mistura de guias de organizadores conhecidos (MLH principalmente) com artigos mais soltos, pra não ficar só na visão "oficial".

---

## Testando prompts no NotebookLM

Aqui vai o processo real — o que perguntei, o que voltou e onde precisei ajustar.

**1. Conceito e formatos**

Perguntei pra explicar o que é um hackathon e listar os formatos principais (presencial, remoto, corporativo, universitário), com as diferenças entre eles.

A resposta veio bem redonda: definiu hackathon como um evento intensivo de 24-48h onde equipes multidisciplinares criam protótipos funcionais, e separou bem duas coisas que eu tava confundindo — modalidade de execução (presencial/remoto/híbrido, com os prós e contras logísticos de cada) e contexto de aplicação (corporativo, focado em inovação interna; universitário, focado em aprendizado e recrutamento). Usou as 5 fontes combinadas. Não precisei reformular nada, já saiu organizado o suficiente pra copiar direto.

**2. Organização de equipe**

Pedi pra IA listar, em formato de checklist, o que as fontes recomendam sobre formar e organizar uma equipe boa.

Voltou dividido em 4 blocos: formação da equipe (multidisciplinaridade, times de 2 a 5 pessoas, matchmaking pra quem chega sem grupo), alinhamento inicial (brainwriting, definição de escopo), divisão de tarefas por ponto forte, e execução (comunicação, mentorias, mentalidade ágil). Baseou principalmente no guia da UFPR e no da MLH. O que percebi aqui: pedir "em formato de checklist" faz toda diferença — sem isso a resposta tende a vir em texto corrido e mais difícil de aproveitar.

**3. Estrutura do pitch final**

Perguntei como deve ser estruturado o pitch final e quais elementos não podem faltar.

Saiu um pitch de 2 a 5 minutos estruturado assim: problema/público-alvo → solução e proposta de valor → demo ao vivo → impacto/viabilidade → diferenciação. E como obrigatórios: clareza no problema, explicação técnica curta, foco no protótipo (não em teoria), e boa gestão de tempo. Usou bastante o guia da Hackathon Spain e o da UFPR. Sem dificuldades nessa aqui, já separou bem "estrutura" de "checklist de elementos".

**4. Critérios de avaliação**

Pedi os critérios de avaliação usados por jurados, organizados em tabela.

Voltaram 6 critérios: inovação/criatividade, execução técnica, viabilidade/aplicabilidade, impacto, design/UX e apresentação. Complementou com detalhes do processo — uso de rubrica pública com pontuação, júri diverso (técnico + negócio + especialista) e a demo ao vivo como praticamente obrigatória. De novo, pedir "organize em tabela" ajudou bastante a deixar escaneável — virou meu prompt-padrão pra qualquer coisa com itens comparáveis.

**5. Juntando tudo**

Por último pedi um resumo estruturado dividido em conceito, formatos, organização de equipe, pitch e avaliação — juntando o que já tinha saído nos prompts anteriores.

Esse prompt funcionou bem justamente por vir por último. Se eu tivesse pedido a síntese logo de cara, sem ter "aquecido" com os 4 anteriores, provavelmente cada bloco teria saído mais raso.

**O que aprendi de mais geral com isso:** especificar o formato de saída (checklist, tabela, tópicos) rende respostas muito mais organizadas do que só fazer uma pergunta aberta.

---

## O miniguia

### Resumo

**O que é um hackathon**
O nome vem de juntar "hack" (resolver problema de forma criativa) com "marathon". É um evento intensivo, geralmente de 24 a 48 horas, onde equipes multidisciplinares tentam criar protótipos funcionais em cima de um desafio proposto. O foco é execução prática, não teoria ou slide bonito.

**Formatos**
Tem três jeitos de rodar o evento: presencial (mais networking, mas custo logístico maior e limitado geograficamente), remoto (sem barreira geográfica e mais barato, mas menos interação) e híbrido (o melhor dos dois mundos, só que o mais chato de organizar). E tem dois contextos comuns: corporativo (inovação interna, employer branding, grupos menores de 20-50 pessoas) e universitário (aprendizado acelerado e recrutamento).

**Organização de equipe**
Equipes boas costumam ser multidisciplinares — dev, design, alguém de negócio, alguém mais criativo — e pequenas, entre 2 e 5 pessoas. O caminho recomendado: alinhar sobre o desafio, ideação (brainwriting ajuda a não deixar quem é mais tímido de fora), dividir tarefas pelo ponto forte de cada um, e usar as mentorias disponíveis durante o evento.

**Pitch final**
Dura entre 2 e 5 minutos. Estrutura: problema/público → solução/proposta de valor → demo ao vivo → impacto/viabilidade → diferenciação. A demo é a parte que mais pesa — o júri quer ver o que foi construído de verdade, não só ouvir sobre a ideia.

**Avaliação**
Jurados olham pra seis frentes: inovação, execução técnica, viabilidade de negócio, impacto, design/UX e a apresentação em si. Organização boa costuma ter rubrica pública com nota e um júri variado (técnico + negócio + especialista no tema).

### Glossário

| Termo | O que significa |
|-------|------------------|
| Hackathon | Evento intensivo (24-48h) onde equipes multidisciplinares criam uma solução funcional em cima de um desafio. |
| Pitch | Apresentação final curta (2-5 min) com demo ao vivo do protótipo pro júri. |
| Squad | A equipe formada pro hackathon, geralmente 2 a 5 pessoas. |
| Brainwriting | Técnica de ideação onde todo mundo escreve ideias de forma anônima, pra ninguém ficar de fora. |
| Matchmaking | Dinâmica no início do evento pra juntar quem chegou sem equipe formada. |
| Rubrica de avaliação | Critérios e notas públicas usados pelo júri pra avaliar de forma transparente. |
| Employer branding | Fortalecer a marca da empresa como empregadora — objetivo comum em hackathons corporativos/universitários. |
| Formato híbrido | Mistura presencial + remoto — mais alcance, mas mais trabalho de organizar. |

### Prompts pra revisar isso no futuro

1. `Resuma em 5 tópicos os principais critérios de avaliação de um hackathon, com base nas fontes carregadas.`
2. `Crie um checklist de preparação para uma equipe que vai participar de um hackathon pela primeira vez.`
3. `Explique a diferença entre hackathons corporativos e universitários, citando exemplos das fontes.`
4. `Gere 10 perguntas de revisão sobre o conteúdo deste caderno temático, no estilo quiz.`
5. `Com base nas fontes, monte um roteiro de pitch de 3 minutos para apresentação final de hackathon.`

---

## Ferramentas

- [NotebookLM](https://notebooklm.google.com/)
- GitHub, pra versionar e deixar no portfólio

---

Feito por **Jack** pro desafio de projeto da [DIO](https://www.dio.me/).
