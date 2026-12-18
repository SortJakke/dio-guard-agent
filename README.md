# 🤖 DIO Agent

> Seu mentor com Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me).

O **DIO Agent** é um agente de IA que acompanha você na sua jornada de estudos. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e ajuda você a estudar, praticar e planejar sua carreira. Também pode apoiar análises defensivas de vulnerabilidades em código, configurações e ambientes autorizados.

- **Agente de IA:** vai além de responder; pode planejar etapas para ajudar você a alcançar um objetivo.
- **Harness:** o programa onde o agente roda e com o qual você conversa.
- **Skill:** um guia passo a passo para uma tarefa específica. O agente usa a skill adequada quando ela se aplica.

Veja outros termos no [Glossário](docs/glossary.md).

## Como executar no harness

O DIO Agent é executado dentro de um harness — o programa que fornece a interface para conversar com o agente. Não é necessário iniciar um servidor nem executar um comando Python para carregar suas instruções: abra a pasta deste repositório no harness. Ele lê o `AGENTS.md` e aplica a identidade, as regras e as skills do agente. No Claude Code, o arquivo `CLAUDE.md` aponta para o `AGENTS.md`.

1. Instale um harness seguindo a documentação oficial. Algumas opções:

   | Harness | Documentação |
   |---------|--------------|
   | Google Antigravity | https://antigravity.google/docs |
   | Claude Code | https://code.claude.com/docs |
   | Codex | https://developers.openai.com/codex |
   | OpenCode | https://opencode.ai/docs |
   | Hermes | https://hermes-agent.nousresearch.com/docs |

2. Baixe este repositório:
   - Com Git: `git clone https://github.com/digitalinnovationone/dio-agent.git`
   - Sem Git: clique em **Code** e **Download ZIP** nesta página e extraia o arquivo.

3. Abra no harness a pasta do projeto — a que contém `AGENTS.md` — e converse naturalmente. Se o harness oferecer uma opção específica para abrir um projeto ou workspace, selecione essa pasta.

## Melhoria implementada: análise defensiva de vulnerabilidades

A melhoria escolhida foi especializar o agente para ajudar estudantes a entender e tratar vulnerabilidades sem transformar um alerta ou hipótese em certeza. A nova skill orienta uma análise baseada em evidências: entender o escopo, avaliar impacto e probabilidade, priorizar correções e definir como validar a remediação.

Essa especialização foi escolhida para aproximar o agente de uma prática importante em tecnologia e cibersegurança, mantendo o foco educacional e seguro. O agente atua apenas com material e ambientes próprios ou autorizados; antes de sugerir testes ativos, deve confirmar autorização e escopo. Também deve distinguir o que foi confirmado do que é indício, hipótese ou ainda não foi verificado.

Para experimentar, peça, por exemplo:

> “Estou analisando este trecho de código do meu projeto. Você pode identificar riscos, explicar o que está confirmado e sugerir correções e formas seguras de validar?”

A skill não substitui uma auditoria independente nem autoriza testes em sistemas de terceiros.

## Skills do agente

| Skill | Para que serve |
|-------|----------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo. |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Ajuda a avançar em desafios sem entregar a resposta pronta. |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos com linguagem simples, analogias e exemplos. |
| [Pesquisa na web](skills/web-search/SKILL.md) | Busca informações atuais e verificáveis. |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre portfólio e GitHub. |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda a escolher o próximo passo na Carreira AI Builder. |
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Orienta identificação, avaliação, priorização e correção defensiva de vulnerabilidades. |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md).

## Arquivos criados e alterados

- `README.md` — reescrito para explicar como abrir o agente no harness e apresentar a nova especialização e os arquivos envolvidos.
- `skills/vulnerability-analysis/SKILL.md` — nova skill com metodologia, limites de autorização, critérios de severidade e formato de relatório.
- `agent/knowledge/security-basics.md` — novo material de referência sobre conceitos, métricas e boas práticas de análise.
- `agent/persona.md` — acrescenta a postura do agente em cibersegurança: foco defensivo, comunicação baseada em evidências e recomendações seguras.
- `AGENTS.md` — registra a nova skill e quando aplicá-la.
- `agent/app.py` — novo arquivo Python incluído no conjunto de alterações.

## Modelos de prompt

**Plano de estudos**

```text
Quero montar um plano de estudos.
- Meu objetivo: [ex: ser dev back-end, concluir um Bootcamp]
- O que quero fazer na DIO: [link ou nome do Bootcamp, Formação, Aceleração ou Carreira]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
```

**Destravar desafio**

```text
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [enunciado ou link do repositório]
- Onde eu travei: [explique a dificuldade]
- Meu código ou repositório: [código ou link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.
```

**Explicar conceito**

```text
Me explica o conceito de [ex: API, laço de repetição, herança].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

**Caminho AI Builder**

```text
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
```

**Análise defensiva de vulnerabilidade**

```text
Quero analisar uma possível vulnerabilidade em um projeto meu/autorizado.
- Escopo: [arquivos, aplicação ou ambiente]
- Evidência disponível: [trecho de código, configuração ou resultado de ferramenta]
- Meu objetivo: [entender, priorizar, corrigir ou validar]
Ajude a separar fatos de hipóteses e proponha correções e validações seguras.
```

## Estrutura do repositório

```text
dio-agent/
├── README.md
├── AGENTS.md                  Instruções principais lidas pelo harness
├── CLAUDE.md                  Atalho para o Claude Code
├── agent/
│   ├── app.py
│   ├── persona.md             Personalidade, tom e postura do agente
│   └── knowledge/
│       ├── dio-platform.md
│       ├── learning-experiences.md
│       └── security-basics.md  Referência de conceitos de segurança
├── skills/                    Uma pasta por skill
└── docs/
    ├── glossary.md
    └── youcom-mcp.md
```

## Mantenha o agente atualizado

Se você clonou o repositório com Git, rode `git pull` dentro da pasta do projeto. Se baixou o ZIP, baixe a versão mais recente e extraia novamente.

## Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

O DIO Agent foi criado para acompanhar você nos Bootcamps e Formações da DIO. Bons estudos! 🚀
