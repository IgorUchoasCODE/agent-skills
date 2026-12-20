# Agent Skills — IgorUchoasCODE

Coleção centralizada de **Skills customizadas para Agentes de IA (Antigravity / Gemini)**, prontas para reutilização em qualquer projeto ou máquina.

## Skills Disponíveis

| Skill | Pasta | Descrição |
|---|---|---|
| **Roteiro de Estudo Atômico (Linguagens e Frameworks)** | [`roteiro-estudo-linguagem/`](./roteiro-estudo-linguagem/SKILL.md) | Cria trilhas e módulos completos de estudo para **linguagens de programação e frameworks aplicados no mercado** (ex.: Spring Boot/Security/AI, React/Next.js, FastAPI, NestJS, .NET) na **versão estável mais atual**, com embasamento obrigatório em **documentação oficial**, preparação completa de ambiente (Módulo `00`), progressão linear atômica sem pré-requisitos invertidos, teoria profunda (*o quê, como, onde, quando e quando não usar*), código extremamente comentado componente a componente, auditoria de coerência para iniciantes e curadoria de links oficiais, web e YouTube. |

---

## Estrutura da Skill `roteiro-estudo-linguagem/`

```text
roteiro-estudo-linguagem/
├── SKILL.md                                           # Regras pedagógicas, anti-alucinação e fluxo em 6 etapas
├── examples/
│   └── modelo-modulo-comentado.md                     # Templates comentados para Linguagem e para Framework de Mercado
└── references/
    ├── curriculo-universal-linguagens.md              # Camadas atômicas 00..08 para linguagens puras
    ├── curriculo-frameworks-mercado.md                # Camadas atômicas 00..11 para frameworks de mercado + equivalências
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
