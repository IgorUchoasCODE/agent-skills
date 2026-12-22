# Agent Skills — IgorUchoasCODE

Coleção centralizada de **Skills customizadas para Agentes de IA (Antigravity / Gemini)**, prontas para reutilização em qualquer projeto ou máquina.

## Skills Disponíveis

| Skill | Pasta | Descrição |
|---|---|---|
| **Roteiro de Estudo Atômico (Linguagens, Frameworks e Tecnologias)** | [`roteiro-estudo-linguagem/`](./roteiro-estudo-linguagem/SKILL.md) | Cria trilhas e módulos completos de estudo para **linguagens de programação, frameworks aplicados no mercado e tecnologias/plataformas de deploy, infra e CLIs** (ex.: Spring Boot/AI, React/Next.js, FastAPI, Docker, Kubernetes, Git, SQL) na **versão estável mais atual**, com embasamento obrigatório em **documentação oficial**, extremo básico no Módulo `00`, **mapas mentais em árvore ASCII**, **código e comandos anotados com setas em ASCII**, **árvores de decisão visual**, mini-programas práticos, sistema avaliador/quiz e curadoria de links oficiais, web e YouTube. |

---

## Estrutura da Skill `roteiro-estudo-linguagem/`

```text
roteiro-estudo-linguagem/
├── SKILL.md                                           # Regras pedagógicas, anti-alucinação e fluxo em 6 etapas
├── examples/
│   └── modelo-modulo-comentado.md                     # Templates visuais (ASCII + setas) para Linguagem, Framework e Tecnologia/CLI
└── references/
    ├── guia-visual-mapas-e-setas-ascii.md             # Padrões de Mapa Mental ASCII, Setas token-a-token, Árvores de Decisão e Fluxos
    ├── curriculo-universal-linguagens.md              # Camadas atômicas 00..08 para linguagens puras
    ├── curriculo-frameworks-mercado.md                # Camadas atômicas 00..11 para frameworks de mercado + equivalências
    ├── curriculo-tecnologias-plataformas.md           # Camadas atômicas 00..09 para deploy, infra, bancos e CLIs + avaliador
    └── checklist-auditoria-e-referencias.md           # Auditoria pós-criação para iniciantes + curadoria Docs/Web/YouTube
```

---

## Como Instalar e Usar

### Opção 1 — Instalação Global na Máquina (Recomendado)
Clona todas as skills diretamente na pasta global de descoberta do Antigravity (disponível automaticamente em todos os projetos):

```bash
git clone git@github.com:IgorUchoasCODE/agent-skills.git ~/.gemini/config/skills
```

### Opção 2 — Usar em um Projeto Específico
Copie a pasta da skill desejada para `.agents/skills/` na raiz do projeto:

```bash
mkdir -p .agents/skills
cp -r ~/.gemini/config/skills/roteiro-estudo-linguagem .agents/skills/
```

Ou referencie este diretório via `.agents/skills.json`:

```json
{
  "entries": [
    { "path": "~/.gemini/config/skills" }
  ]
}
```
