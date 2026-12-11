<div align="center">

# 🏐 Agenda da Superliga

**Uma skill para o Claude que encontra os jogos da Superliga de vôlei do Brasil, masculina e feminina, com data, horário de Brasília, onde assistir e fonte.**

[![Claude Code](https://img.shields.io/badge/Claude_Code-skill-D97757?style=for-the-badge&logo=anthropic&logoColor=white)](https://docs.claude.com/en/docs/claude-code/skills)
[![Claude Cowork](https://img.shields.io/badge/Claude_Cowork-compatível-CC785C?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-SKILL.md-1F1F1F?style=for-the-badge)](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)

[![Vôlei](https://img.shields.io/badge/esporte-vôlei-FFC107?style=flat-square&logo=volleyball&logoColor=black)](https://cbv.com.br)
[![Superliga](https://img.shields.io/badge/Superliga-masculina_%7C_feminina-009C3B?style=flat-square)](https://cbv.com.br)
[![Idioma](https://img.shields.io/badge/idioma-pt--BR-002776?style=flat-square)](#)
[![Fuso](https://img.shields.io/badge/horário-Brasília_(BRT)-informational?style=flat-square)](#)
[![Feedback](https://img.shields.io/badge/feedback-bem--vindo-brightgreen?style=flat-square&logo=maildotru&logoColor=white)](mailto:alanalencar@me.com)

</div>

---

## 📋 Sumário

- [O que a skill faz](#-o-que-a-skill-faz)
- [Como funciona](#-como-funciona)
- [Instalação](#-instalação)
  - [Claude Code](#claude-code)
  - [Claude Cowork](#claude-cowork)
- [Como usar](#-como-usar)
- [Formato de saída](#-formato-de-saída)
- [Regras de qualidade](#-regras-de-qualidade)
- [Estrutura do projeto](#-estrutura-do-projeto)
- [Autor e feedback](#-autor-e-feedback)

---

## ✨ O que a skill faz

Quando você pergunta ao Claude **quando um time joga** a Superliga, a skill entra em ação e:

- 🔎 **Busca na web** a tabela da temporada atual, com consultas refinadas por naipe (Masculino ou Feminino), time e temporada.
- ✅ **Confere em duas fontes**: a oficial (CBV) e um portal esportivo (ge). Se elas discordarem, mostra a da CBV e avisa, porque a da CBV é considerada a oficial já que a entidade é quem comanda a modalidade no país.
- 🏆 **Indica a fase do campeonato**: classificatória ou playoffs (quartas, semifinal, final), com aviso sobre possível jogo 3.
- 📺 **Descobre onde assistir**, sem chutar o canal, porque as transmissões mudam a cada temporada.
- 🕐 **Mostra o horário de Brasília**, com cuidado extra para cidades em outro fuso, como Manaus.
- 🚫 **Não inventa**: se não encontrar um jogo, horário ou canal, diz que não encontrou.

## ⚙️ Como funciona

```mermaid
flowchart LR
    A[Pergunta do usuário] --> B{Naipe e time<br/>definidos?}
    B -- não --> C[Pergunta antes de buscar]
    B -- sim --> D[Busca refinada<br/>site:cbv.com.br]
    D --> E[Confere na<br/>segunda fonte]
    E --> F[Identifica a fase<br/>do campeonato]
    F --> G[Busca onde assistir]
    G --> H[Tabela de jogos]
```

Se faltar só o período, a skill usa os **próximos 7 dias** e avisa.

## 📦 Instalação

### Claude Code

As skills ficam em uma pasta `skills`. Escolha onde instalar:

| Escopo | Pasta | Quem usa |
|--------|-------|----------|
| Pessoal | `~/.claude/skills/` | Fica visível em todos os projetos |
| Projeto | `.claude/skills/` (na raiz do projeto) | Todos que clonarem o projeto |

**Instalação pessoal:**

```bash
git clone https://github.com/AlanAlencar/skill-claude-agenda-superliga.git \
  ~/.claude/skills/agenda-da-superliga
```

**Instalação em um projeto:**

```bash
git clone https://github.com/AlanAlencar/skill-claude-agenda-superliga.git \
  .claude/skills/agenda-da-superliga
```

Abra (ou reinicie) o Claude Code e confira se a skill aparece:

```text
/skills
```

> [!TIP]
> Você não precisa chamar a skill pelo nome. Basta perguntar sobre jogos da Superliga e o Claude a usa sozinho.

### Claude Cowork

No Cowork (e no app do Claude), as skills são enviadas como um arquivo `.zip`.

1. Gere o `.zip` com a pasta da skill:

   ```bash
   git clone https://github.com/AlanAlencar/skill-claude-agenda-superliga.git agenda-da-superliga
   zip -r agenda-da-superliga.zip agenda-da-superliga -x "*/.git/*"
   ```

   Ou baixe pelo GitHub em **Code → Download ZIP**.
2. No app do Claude, abra **Configurações → Capacidades** e confirme que a **execução de código** está ativada (as skills dependem dela).
3. Na seção **Skills**, clique em **Enviar skill** e escolha o `agenda-da-superliga.zip`.
4. Ative a skill e comece uma tarefa no Cowork perguntando sobre a Superliga.

> [!NOTE]
> Os nomes dos menus podem mudar entre versões do app. Se não encontrar, procure por "Skills" nas configurações.

## 💬 Como usar

Exemplos de perguntas que ativam a skill:

```text
Quando o Sesi Bauru joga na Superliga masculina?
Quais são os jogos da próxima rodada da Superliga feminina?
Que horas é a final da Superliga feminina e onde passa?
O Minas joga esta semana? (feminina)
```

Se a pergunta deixar dúvida sobre o naipe (por exemplo, "quando o Minas joga?", já que o clube tem time masculino e feminino), a skill pergunta antes de buscar.

## 📊 Formato de saída

A resposta é **sempre uma tabela**, nesta ordem:

| Data | Horário (BRT) | Jogo | Onde assistir | Fonte |
|------|---------------|------|---------------|-------|
| sex, 27/11 | 19h | Minas x Praia Clube (feminina) | (canal/streaming) | cbv.com.br |
| sáb, 28/11 | 21h30 | Sesi Bauru x Cruzeiro (masculina) | (canal/streaming) | cbv.com.br |
| dom, 29/11 | — | Osasco x Pinheiros (feminina) **ADIADO** | — | cbv.com.br |

Depois da tabela vêm **no máximo duas linhas**:

> 🔥 Clássico mineiro na sexta: Minas e Praia Clube brigam pela liderança!
> Informação conferida em 26/11.

*Os jogos acima são ilustrativos e servem só para mostrar o formato.*

## 🛡️ Regras de qualidade

| Regra | Por quê |
|-------|---------|
| Nunca inventa jogos, horários ou canais | Informação errada é pior que nenhuma |
| Só Superliga do Brasil | Não mistura com Liga das Nações, Mundial ou ligas de fora |
| Só a temporada atual | A temporada vai de outubro a abril/maio e tem dois anos no nome (ex.: 2026/2027) |
| Naipe sempre indicado | Muitos clubes têm time masculino e feminino |
| Jogos adiados marcados como **ADIADO** | Evita que alguém vá a um jogo que não vai acontecer |
| Tom curto e animado | Como um narrador de vôlei 🎙️ |

## 🗂️ Estrutura do projeto

```text
agenda-da-superliga/
├── SKILL.md                        # Instruções da skill: passo a passo, formato e regras
├── README.md                       # Este arquivo
└── referencia/
    └── fontes-da-superliga.md      # Fontes oficiais, calendário da temporada e fusos
```

## 👤 Autor e feedback

<table>
  <tr>
    <td>
      <strong>Alan Alencar</strong><br/>
      👽 <a href="https://github.com/AlanAlencar">@AlanAlencar</a><br/>
      ✉️ <a href="mailto:alanalencar@me.com">alanalencar@me.com</a>
    </td>
  </tr>
</table>

Encontrou um jogo errado, uma fonte melhor ou tem uma ideia de melhoria? Mande um e-mail para **[alanalencar@me.com](mailto:alanalencar@me.com)** ou abra uma [issue](https://github.com/AlanAlencar/skill-claude-agenda-superliga/issues). Todo feedback é bem-vindo!

---

<div align="center">

Feito com 🏐 e 🧠 por **Alan Alencar**

<sub>Esta skill não tem vínculo com a CBV, o ge ou as emissoras citadas. As informações vêm de fontes públicas e podem mudar.</sub>

</div>
