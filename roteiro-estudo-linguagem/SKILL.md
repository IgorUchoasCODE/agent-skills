---
name: roteiro-estudo-linguagem
description: >-
  Cria roteiros e módulos completos de estudo para qualquer linguagem de programação,
  runtime, paradigma e frameworks ou ecossistemas aplicados no mercado (ex.: Spring Boot,
  Spring Security, Spring AI, React, Next.js, NestJS, FastAPI, .NET), sempre na versão
  estável mais atual. Segue o modelo atômico progressivo (dependência linear estrita),
  embasamento obrigatório em documentação oficial via ferramentas, preparação completa
  do ambiente de desenvolvimento, teoria profunda (o quê, como, onde, quando e quando não
  usar), código extremamente comentado componente a componente, auditoria de coerência
  para iniciantes e curadoria de referências oficiais, web e YouTube. Use sempre que o
  usuário pedir para criar material de estudo, curso, trilha, guia ou módulo didático de
  programação ou frameworks.
---

# Roteiro de Estudo Atômico: Linguagens e Frameworks de Mercado (Extremo Básico → Extremo Avançado)

Siga este procedimento sempre que criar uma trilha completa ou um módulo de estudo de linguagem de programação ou framework de mercado.

---

## 1. Regras Pedagógicas e Técnicas Inegociáveis

1. **Modelo Atômico Progressivo (Dependência Linear Estrita — Zero Pré-Requisito Invertido):**
   - Organize os módulos em ordem numérica (`00`, `01`, `02`... até o projeto integrador final).
   - **Proibição absoluta:** o módulo `N` (teoria, exemplo, configuração ou desafio) **nunca** pode exigir sintaxe, API, anotação, assincronismo ou conceito que só será introduzido no módulo `N + 1` ou posterior.
   - **Separação entre Linguagem Core e Frameworks:** mantenha a trilha da linguagem pura (`trilha-<linguagem>/`) isolada de frameworks externos; crie frameworks de mercado em uma pasta dedicada (ex.: `guia-frameworks-separado/`) declarando explicitamente os módulos da linguagem que são pré-requisitos.

2. **Embasamento Obrigatório na Documentação Oficial (Regra Anti-Alucinação):**
   - **Antes** de escrever qualquer módulo, consulte documentação oficial usando ferramentas (MCP de documentação como Context7, busca web em domínios oficiais, release notes, BOMs, JEPs/PEPs/RFCs) para confirmar a **versão estável (GA/LTS) mais recente**, nomes exatos de pacotes/starters/artefatos, assinaturas vigentes e defaults reais.
   - **Proibido** ensinar APIs depreciadas ou removidas como solução principal (ex.: `RestTemplate` legado ou `WebSecurityConfigurerAdapter` no Spring moderno). Quando citar legado para contexto de migração, rotule explicitamente como legado e mostre o substituto atual.
   - Recursos em *preview*, *incubator* ou *experimental* devem ser marcados explicitamente como tal, informando flags de compilação/runtime necessárias.

3. **Preparação Completa do Ambiente de Desenvolvimento (Módulo `00` Obrigatório):**
   - Toda trilha (linguagem ou framework) começa no módulo `00` ensinando a preparar o ambiente na **versão estável mais atual**:
     - Instalação / gerenciador de versões (`sdkman`, `mise`, `asdf`, `nvm`, `pyenv`, `rustup`, `winget`, etc.) e verificação no terminal (`java -version`, `node -v`, `python --version`, etc.);
     - Estrutura do manifesto/build (`pom.xml`, `build.gradle`, `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`) e variáveis de ambiente para segredos (nunca credenciais hardcoded);
     - Dependências auxiliares de execução local (ex.: Docker / Testcontainers, banco local ou em memória quando aplicável) e comando único de execução/teste.

4. **Teoria Profunda ("O QUÊ, COMO, ONDE, QUANDO e QUANDO NÃO USAR"):**
   - Em todo `teoria/README.md`, vá além da definição superficial e inclua obrigatoriamente:
     1. **Objetivo, Versão Alvo e Pré-requisitos Exatos** (`módulos 00..N-1`);
     2. **Dissecação Detalhada** de cada componente sintático, objeto, classe, anotação, método, propriedade de configuração e fluxo de execução;
     3. **Diagrama ASCII** do modelo mental (memória stack/heap, ciclo de vida, pipeline HTTP/filtros, fluxo de dados ou arquitetura);
     4. **Como, Onde e Quando Usar (e Quando NÃO Usar):** matriz objetiva de cenários reais de mercado e trade-offs (performance, acoplamento, memória, complexidade operacional);
     5. **Armadilhas Clássicas e Evolução de Versões:** erros comuns de iniciantes/produção e o que mudou da versão legada para a versão estável atual;
     6. **Referências Oficiais e Materiais Complementares (Docs, Web e YouTube):** URLs reais verificadas para aprofundamento.

5. **Código Extremamente Comentado (Linha a Linha e Componente a Componente):**
   - Prefira exemplos focados, limpos, autocontidos e executáveis (sem código morto).
   - **Comente cada bloco, linha e componente relevante** — tanto no código da aplicação (`<Tema>Comentado.<ext>`) quanto nos arquivos de manifesto/configuração (`pom.xml`, `application.yml`, `Dockerfile`, scripts de execução):
     - **O QUÊ** cada classe, interface, `record`/`struct`, anotação, campo, construtor, método, parâmetro, retorno e configuração faz;
     - **COMO** o compilador, runtime ou container do framework processa aquilo internamente;
     - **POR QUE** é escrito assim e **QUANDO/ONDE** aplicar ou evitar em produção.

6. **Desafios Progressivos e Honestos:**
   - Crie sempre 3 níveis graduados em `desafios/README.md`: Fixação Direta, Casos de Borda/Resiliência e Cenário Real de Mercado, com critérios objetivos de aceite.
   - Nunca repita exatamente o mesmo problema já resolvido em `exemplos/` e nunca cobre APIs ausentes dos módulos `00..N` (use um item opcional rotulado **Bônus de Pesquisa** se quiser estimular busca externa).

7. **Auditoria de Coerência para Iniciantes + Curadoria Web/YouTube/Docs Oficiais:**
   - Após gerar a trilha, execute obrigatoriamente a auditoria completa de qualidade e a curadoria de links reais descritas em [checklist-auditoria-e-referencias.md](./references/checklist-auditoria-e-referencias.md).

---

## 2. Estruturas Obrigatórias de Diretórios

Use nomes em `kebab-case`, sem espaços.

### 2.1 Trilha de Linguagem de Programação Core

```text
<nome-da-trilha>/
├── README.md                              # Mapa da trilha, versão estável alvo, setup rápido, comandos e referências
├── <manifesto-ou-runner>                  # pom.xml / package.json / pyproject.toml / run.ps1 / run.sh
├── 00-preparacao-ambiente-e-execucao/
│   ├── teoria/README.md                   # Ambiente, modelo de execução, O quê/Como/Onde/Quando, docs & YouTube
│   ├── exemplos/<Tema>Comentado.<ext>     # Código executável comentado componente a componente
│   └── desafios/README.md                 # 3 desafios graduados + critérios objetivos
├── 01-<proximo-tema>/
│   ├── teoria/README.md
│   ├── exemplos/...
│   └── desafios/README.md
...
└── NN-projeto-final-integrador/           # Consolida toda a trilha sem depender de frameworks externos
```

### 2.2 Trilha de Frameworks de Mercado (Pasta Separada)

```text
guia-frameworks-separado/
├── README.md                              # Pré-requisitos da linguagem, matriz de versões GA/BOMs e ordem atômica
├── 00-preparacao-ambiente-e-arquitetura/
│   ├── teoria/README.md                   # Setup do ecossistema, BOM, CLI/Build tool, Docker/env, docs & YouTube
│   ├── exemplos/
│   │   ├── <manifesto-comentado>          # Ex.: pom.xml / package.json comentado linha a linha
│   │   ├── <config-comentada>             # Ex.: application.yml / .env.example comentado
│   │   └── .../<Tema>Comentado.<ext>      # Código comentado explicando cada anotação, objeto e método
│   └── desafios/README.md
├── 01-<core-ioc-di-config>/
...
└── NN-projeto-final-integrador-framework/ # Arquitetura completa pronta para produção
```

---

## 3. Passo a Passo de Execução (6 Etapas Obrigatórias)

1. **Pesquisa na Documentação Oficial e Definição da Versão Estável Mais Atual:**
   - Use ferramentas de busca e documentação (MCPs de docs como Context7, busca web nos sites oficiais da tecnologia) para confirmar a **última versão estável (GA/LTS)** da linguagem e/ou dos frameworks envolvidos.
   - Anote versões exatas de BOMs, starters, APIs novas e APIs depreciadas/removidas.

2. **Verificação do Ambiente Local e Planejamento do Grafo Atômico:**
   - Inspecione as ferramentas instaladas no sistema (`java -version`, `mvn -v`, `node -v`, `python --version`, `docker -v`, etc.).
   - Planeje a sequência linear `00..NN`:
     - Para linguagens: consulte [curriculo-universal-linguagens.md](./references/curriculo-universal-linguagens.md).
     - Para frameworks de mercado: consulte [curriculo-frameworks-mercado.md](./references/curriculo-frameworks-mercado.md).
   - Valide que cada módulo lista no topo `Pré-requisitos: módulo(s) ...` sem dependências para frente.

3. **Criação do Módulo `00` (Ambiente) e dos Módulos `01..NN`:**
   - Siga rigorosamente o padrão de profundidade e comentários de [modelo-modulo-comentado.md](./examples/modelo-modulo-comentado.md).
   - Garanta que todo arquivo de teoria responda **O QUÊ, COMO, ONDE, QUANDO e QUANDO NÃO USAR**, e que todo código/configuração explique **cada objeto, método, anotação e componente**.

4. **Validação Executável e Estática:**
   - Execute **100%** dos exemplos e suítes de testes no terminal usando o runtime/compilador real sempre que disponível.
   - Caso alguma ferramenta externa (ex.: `mvn`, `docker`, serviço cloud) não esteja instalada no ambiente local, realize validação estática rigorosa (parsing de XML/YAML/JSON, checagem de imports, assinaturas e starters contra a documentação oficial) e **informe com total transparência** ao usuário o que foi compilado/executado vs. o que foi validado estaticamente.
   - Remova artefatos temporários de build antes de encerrar.

5. **Auditoria de Qualidade e Coerência para Iniciantes:**
   - Aplique o checklist de [checklist-auditoria-e-referencias.md](./references/checklist-auditoria-e-referencias.md) verificando se um iniciante consegue avançar do `00` ao `NN` sem saltos bruscos, jargões não explicados, pré-requisitos vazados ou desafios incoerentes. Corrija qualquer lacuna encontrada antes de entregar.

6. **Busca e Curadoria de Documentação Oficial, Conteúdos Web e YouTube:**
   - Use ferramenta de busca na web para localizar **URLs reais e verificadas**:
     - Páginas da **documentação oficial** por tema/módulo;
     - Artigos/guias técnicos confiáveis na web;
     - **Vídeos ou playlists no YouTube** (canais oficiais, mantenedores ou educadores reconhecidos) que ajudem iniciantes a visualizar e fixar cada bloco.
   - **Regra estrita:** nunca invente URLs de memória. Insira apenas links verificados em resultados reais de ferramentas nesta sessão.
