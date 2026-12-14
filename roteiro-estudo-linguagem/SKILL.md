---
name: roteiro-estudo-linguagem
description: >-
  Cria roteiros e módulos completos de estudo para qualquer linguagem de programação,
  runtime ou paradigma, indo do extremo básico ao extremo avançado em progressão linear
  estrita (onde cada módulo depende apenas dos anteriores), com teoria visual, uso real
  de mercado, código simples comentado linha a linha / componente por componente e
  desafios graduados. Use sempre que o usuário pedir para criar material de estudo,
  curso, trilha, aula ou módulo didático de programação.
---

# Roteiro de Estudo de Linguagem de Programação (Básico → Extremo Avançado)

Siga este procedimento sempre que criar uma trilha completa ou um módulo de estudo de programação para o usuário.

## 1. Regras Pedagógicas Inegociáveis

1. **Dependência Linear Estrita (Zero Pré-Requisito Invertido):**
   - Organize os módulos em ordem numérica (`00`, `01`, `02`... até o projeto integrador final).
   - **Proibição absoluta:** o módulo `N` (teoria, exemplo ou desafio) **nunca** pode exigir sintaxe, API, assincronismo, eventos ou conceitos que só serão introduzidos no módulo `N + 1` ou posterior.
   - Se um exemplo precisar de algo ainda não visto, simplifique o exemplo ou antecipe o módulo desse pré-requisito na trilha.

2. **Código Simples, Direto e Comentado Linha a Linha (`*.comentado.<ext>`):**
   - Prefira exemplos curtos, focados em um único problema real por vez, sem código morto nem abstrações desnecessárias.
   - **Explique cada linha e cada componente sintático relevante** (palavra-chave, tipo, parâmetro, operador, retorno, alocação de memória ou fluxo de execução):
     - **O QUÊ** aquela linha/componente faz;
     - **COMO** o compilador/runtime executa aquilo por baixo dos panos;
     - **POR QUE** é feito assim (e qual erro comum evita).

3. **Conexão com o Mercado Real:**
   - Em todo módulo, explique **onde aquele recurso é usado em produção** e **quando ele NÃO deve ser usado** (trade-offs de legibilidade, memória e manutenção).

4. **Desafios Progressivos e Honestos:**
   - Nunca entregue nos desafios exatamente o mesmo problema já resolvido em `exemplos/`.
   - Nunca cobre nos desafios obrigatórios uma API ausente da teoria acumulada até aquele módulo (se quiser estimular pesquisa externa, isole em um item opcional rotulado como **Bônus de Pesquisa** citando o nome exato da API).

---

## 2. Estrutura Obrigatória de Diretórios

Crie sempre uma pasta raiz limpa (nomes em `kebab-case`, sem espaços) com arquivo de configuração/execução nativo da linguagem (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod` ou `Makefile`/`run.sh`):

```text
<nome-da-trilha>/
├── README.md                         # Mapa completo da trilha, pré-requisitos, comandos de execução e matriz de mercado
├── <manifesto-da-linguagem>          # Scripts prontos para rodar cada módulo com 1 comando
├── 00-<extremo-basico-tema>/
│   ├── teoria/README.md              # Conceito, dissecação sintática, diagrama ASCII, armadilhas e mercado
│   ├── exemplos/<tema>.comentado.<ext> # Código executável explicado linha por linha e componente a componente
│   └── desafios/README.md            # 3 desafios graduados + critérios objetivos de validação
├── 01-<proximo-tema>/
│   ├── teoria/README.md
│   ├── exemplos/...
│   └── desafios/README.md
...
└── NN-projeto-final-integrador/      # Une todos os módulos anteriores em uma aplicação real
```

---

## 3. Passo a Passo de Execução

1. **Verifique o Ambiente Local:**
   - Antes de escrever código, cheque a versão instalada do compilador/runtime no sistema (`node -v`, `python3 --version`, `go version`, `rustc --version`, etc.) para usar recursos modernos e compatíveis.

2. **Planeje o Grafo de Módulos (Extremo Básico → Extremo Avançado):**
   - Consulte [curriculo-universal-linguagens.md](./references/curriculo-universal-linguagens.md) para estruturar as camadas sem pular degraus.
   - Valide mentalmente a cadeia de dependências: cada módulo deve listar no topo `Pré-requisitos: módulo(s) X`.

3. **Escreva Cada Módulo Seguindo o Padrão de Qualidade:**
   - Consulte [modelo-modulo-comentado.md](./examples/modelo-modulo-comentado.md) como referência de profundidade para `teoria/README.md`, `exemplos/*.comentado.*` e `desafios/README.md`.
   - Em `teoria/README.md`, inclua sempre:
     1. Objetivo e pré-requisitos;
     2. Dissecação de cada parte/componente da sintaxe;
     3. Diagrama ASCII do modelo mental / memória / fluxo;
     4. Erros clássicos de iniciantes e como evitá-los;
     5. Como o mercado utiliza na prática.

4. **Validação Executável Obrigatória (Não Pule):**
   - Execute **todos** os arquivos de `exemplos/` no terminal usando o runtime/compilador real antes de finalizar.
   - Se houver testes unitários demonstrativos, execute a suíte de testes e garanta 100% de aprovação.
   - Remova quaisquer arquivos temporários gerados durante o teste para entregar o diretório limpo.
