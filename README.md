# Agent Skills — IgorUchoasCODE

Coleção centralizada de **Skills customizadas para Agentes de IA (Antigravity / Gemini)**, prontas para reutilização em qualquer projeto ou máquina.

## Skills Disponíveis

| Skill | Pasta | Descrição |
|---|---|---|
| **Roteiro de Estudo de Linguagem** | [`roteiro-estudo-linguagem/`](./roteiro-estudo-linguagem/SKILL.md) | Cria trilhas e módulos completos de estudo para qualquer linguagem de programação (do extremo básico ao extremo avançado + uso real no mercado), com progressão linear estrita sem pré-requisitos invertidos, código simples comentado linha a linha / componente por componente e desafios graduados. |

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
