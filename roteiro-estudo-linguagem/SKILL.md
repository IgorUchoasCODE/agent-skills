---
name: roteiro-estudo-linguagem
description: >-
  Cria roteiros e módulos completos de estudo para qualquer linguagem de programação,
  framework de mercado (ex.: Spring Boot/AI, React/Next.js, NestJS, FastAPI, .NET) e
  tecnologias ou plataformas de deploy/infra/CLIs/bancos (ex.: Docker, Kubernetes, Git,
  Linux, SQL, Terraform), sempre na versão estável mais atual. Segue o modelo atômico
  progressivo do extremo básico ao extremo avançado, embasamento obrigatório em
  documentação oficial via ferramentas, mapas mentais em árvore ASCII, código e comandos
  anotados com setas em ASCII, árvores de decisão visual, mini-programas práticos,
  sistema avaliador/quiz e curadoria verificada de Docs, Web e YouTube. Use sempre que o
  usuário pedir para criar ou melhorar material de estudo, curso, trilha, guia ou módulo
  didático de programação, frameworks ou tecnologias/plataformas.
---

# Roteiro de Estudo Atômico: Linguagens, Frameworks e Tecnologias (Extremo Básico → Extremo Avançado)

Siga este procedimento sempre que criar ou aperfeiçoar uma trilha completa ou um módulo de estudo de **linguagem de programação**, **framework de mercado** ou **tecnologia/plataforma de deploy, infra e CLI**.

---

## 1. Regras Pedagógicas e Técnicas Inegociáveis

1. **Modelo Atômico Progressivo (Dependência Linear Estrita — Zero Pré-Requisito Invertido):**
   - Organize os módulos em ordem numérica (`00`, `01`, `02`... até o projeto integrador final).
   - **Proibição absoluta:** o módulo `N` (teoria, exemplo, configuração ou desafio) **nunca** pode exigir sintaxe, API, comando, anotação ou conceito que só será introduzido no módulo `N + 1` ou posterior.
   - **Extremo Básico Real no Módulo `00`:** comece pela dor real do aluno, uma analogia cotidiana e um **Glossário de Termos Novos** traduzindo cada sigla. Empurre detalhes internos pesados (kernel, internals, GC, bytecode) para módulos posteriores após o aluno já ter praticado o básico.
   - **Separação entre Linguagem Core e Frameworks:** mantenha a trilha da linguagem pura (`trilha-<linguagem>/`) isolada de frameworks externos; crie frameworks de mercado em uma pasta dedicada (ex.: `guia-frameworks-separado/`) declarando explicitamente os módulos da linguagem que são pré-requisitos.

2. **Embasamento Obrigatório na Documentação Oficial (Regra Anti-Alucinação):**
   - **Antes** de escrever qualquer módulo, consulte documentação oficial usando ferramentas (MCP de documentação como Context7, busca web em domínios oficiais, release notes, BOMs, JEPs/PEPs/RFCs) para confirmar a **versão estável (GA/LTS) mais recente**, nomes exatos de pacotes/starters/artefatos, flags vigentes e defaults reais.
   - **Proibido** ensinar APIs ou comandos depreciados como solução principal (ex.: `RestTemplate` legado, `docker-compose` V1 com hífen, `version:` obsoleto em `compose.yml`, tags `:latest` em Dockerfiles). Quando citar legado para contexto de migração, rotule explicitamente como legado e mostre o substituto atual.
   - Recursos em *preview*, *incubator* ou *experimental* devem ser marcados explicitamente como tal, informando flags necessárias.

3. **Preparação Completa do Ambiente de Desenvolvimento (Módulo `00` Obrigatório):**
   - Toda trilha começa no módulo `00` ensinando a preparar o ambiente na **versão estável mais atual**:
     - Instalação / gerenciador de versões (`sdkman`, `mise`, `asdf`, `nvm`, `pyenv`, `rustup`, `winget`, WSL2/Docker Desktop, etc.) e verificação no terminal;
     - Estrutura do manifesto/build (`pom.xml`, `build.gradle`, `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`) e variáveis de ambiente para segredos (nunca credenciais hardcoded);
     - Comando único de execução/teste.

4. **Teoria Profunda + Métodos Visuais Obrigatórios (Mapas Mentais e Setas em ASCII):**
   - Em todo `teoria/README.md`, vá além da definição superficial e inclua obrigatoriamente (seguindo [guia-visual-mapas-e-setas-ascii.md](./references/guia-visual-mapas-e-setas-ascii.md)):
     1. **Objetivo, Versão Alvo, Pré-requisitos Exatos e Glossário de Termos Novos** (traduzir jargões no primeiro contato);
     2. **Mapa Mental em Árvore ASCII:** visão panorâmica conectando *por que existe*, *peças centrais* e *armadilhas*;
     3. **Código / Comando Anotado com Setas em ASCII:** dissecação visual token a token (`───`, `│`, `└─`) de sintaxes, assinaturas, anotações ou comandos CLI centrais do módulo;
     4. **Dissecação Detalhada (O QUÊ, COMO, POR QUÊ)** de cada componente, flag, objeto, método ou configuração;
     5. **Diagrama de Fluxo / Estado / Memória em ASCII** (stack/heap, ciclo de vida, pipeline HTTP, camadas de disco ou arquitetura; `mermaid` opcional apenas como complemento);
     6. **Árvore de Decisão Visual ASCII + Matriz "Como, Onde e Quando Usar (e Quando NÃO Usar)"** com trade-offs reais;
     7. **Armadilhas Clássicas e Evolução de Versões** (legado vs estável atual);
     8. **Referências Oficiais e Materiais Complementares (Docs, Web e YouTube):** URLs reais verificadas para aprofundamento.

5. **Código, Comandos em `.md` e Mini-Programas Extremamente Comentados:**
   - **Linguagens e Frameworks:** comente cada bloco, linha e componente relevante (`O QUÊ`, `COMO`, `POR QUÊ`) tanto no código (`<Tema>Comentado.<ext>`) quanto em manifestos/configs (`pom.xml`, `application.yml`, `Dockerfile`).
   - **Tecnologias / Plataformas / CLIs (Docker, K8s, Git, SQL, etc.):**
     - Coloque os comandos passo a passo em arquivos **`.md`** (`exemplos/comandos-comentados.md`) com suporte a Bash e PowerShell, setas ASCII, **saída esperada comentada** e seção *"Se der erro"*;
     - Crie **pequenos programas reais** (autocontidos, ex.: Python/Node/Go stdlib) tanto em `exemplos/` quanto em `desafios/` para o aluno praticar empacotamento, deploy, redes e persistência na prática.

6. **Desafios Progressivos, Gabarito Separado e Sistema Avaliador:**
   - Crie sempre 3 níveis graduados em `desafios/README.md`: Fixação Direta, Casos de Borda/Resiliência e Cenário Real de Mercado, com critérios objetivos de aceite.
   - Nunca repita exatamente o mesmo problema já resolvido em `exemplos/` e nunca cobre APIs/comandos ausentes dos módulos `00..N` (use um item opcional rotulado **Bônus de Pesquisa** se quiser estimular busca externa).
   - Em trilhas de Tecnologias/Plataformas (ou quando solicitado), crie `desafios/gabarito-comentado.md` separado e um **sistema avaliador local** (`sistema-teste/avaliador.py`) com `quiz` por módulo, `validar` estático/live de artefatos criados nos desafios e `anatomia` ASCII no terminal.

7. **Auditoria de Coerência para Iniciantes + Curadoria Web/YouTube/Docs Oficiais:**
   - Após gerar ou atualizar a trilha, execute obrigatoriamente a auditoria completa de qualidade e a curadoria de links reais descritas em [checklist-auditoria-e-referencias.md](./references/checklist-auditoria-e-referencias.md).

---

## 2. Estruturas Obrigatórias de Diretórios

Use nomes em `kebab-case`, sem espaços.

### 2.1 Trilha de Linguagem de Programação Core

```text
<nome-da-trilha>/
├── README.md                              # Mapa da trilha, versão estável alvo, setup rápido, comandos e referências
├── <manifesto-ou-runner>                  # pom.xml / package.json / pyproject.toml / run.ps1 / run.sh
├── 00-preparacao-ambiente-e-execucao/
│   ├── teoria/README.md                   # Glossário, Mapa Mental ASCII, Setas ASCII, O quê/Como/Onde/Quando, docs & YouTube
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
│   ├── teoria/README.md                   # Setup do ecossistema, Mapa Mental + Setas ASCII, O quê/Como/Onde/Quando, docs & YouTube
│   ├── exemplos/
│   │   ├── <manifesto-comentado>          # Ex.: pom.xml / package.json comentado linha a linha
│   │   ├── <config-comentada>             # Ex.: application.yml / .env.example comentado
│   │   └── .../<Tema>Comentado.<ext>      # Código comentado explicando cada anotação, objeto e método
│   └── desafios/README.md
├── 01-<core-ioc-di-config>/
...
└── NN-projeto-final-integrador-framework/ # Arquitetura completa pronta para produção
```

### 2.3 Trilha de Tecnologia, Plataforma de Deploy, Infra ou CLI

```text
trilha-<tecnologia>/
├── README.md                              # Mapa da trilha, versões alvo, setup rápido, avaliador e referências
├── run.ps1 / run.sh / Makefile            # Atalhos para o sistema avaliador
├── sistema-teste/avaliador.py             # Quiz por módulo + validador estático/live + anatomia ASCII no terminal
├── 00-extremo-basico-<tema>/
│   ├── teoria/README.md                   # Analogia, Glossário, Mapa Mental ASCII, Setas ASCII, Fluxo, Árvore de Decisão
│   ├── exemplos/
│   │   ├── comandos-comentados.md         # Comandos em .md (Bash/PowerShell) + setas ASCII + saída esperada
│   │   └── <mini-programa>/               # Pequeno programa real comentado para testar a tecnologia
│   └── desafios/
│       ├── README.md                      # 3 desafios graduados + comando do avaliador
│       ├── gabarito-comentado.md          # Solução comentada separada
│       └── <mini-programa-desafio>/       # Programa pronto para o aluno empacotar/configurar
...
└── NN-projeto-final-integrador/           # Stack completa production-ready + tabela de transição de escala
```

---

## 3. Passo a Passo de Execução (6 Etapas Obrigatórias)

1. **Pesquisa na Documentação Oficial e Definição da Versão Estável Mais Atual:**
   - Use ferramentas de busca e documentação (MCPs de docs como Context7, busca web nos sites oficiais da tecnologia) para confirmar a **última versão estável (GA/LTS)** da linguagem, framework ou plataforma envolvida.
   - Anote versões exatas de BOMs, starters, flags novas e APIs/comandos depreciados.

2. **Verificação do Ambiente Local e Planejamento do Grafo Atômico:**
   - Inspecione as ferramentas instaladas no sistema (`java -version`, `node -v`, `python --version`, `docker -v`, etc.).
   - Planeje a sequência linear `00..NN` conforme o tipo de trilha:
     - Para linguagens: consulte [curriculo-universal-linguagens.md](./references/curriculo-universal-linguagens.md).
     - Para frameworks de mercado: consulte [curriculo-frameworks-mercado.md](./references/curriculo-frameworks-mercado.md).
     - Para tecnologias, deploy, infra e CLIs: consulte [curriculo-tecnologias-plataformas.md](./references/curriculo-tecnologias-plataformas.md).
   - Valide que cada módulo lista no topo `Pré-requisitos: módulo(s) ...` sem dependências para frente.

3. **Criação do Módulo `00` (Extremo Básico) e dos Módulos `01..NN`:**
   - Siga rigorosamente os recursos visuais de [guia-visual-mapas-e-setas-ascii.md](./references/guia-visual-mapas-e-setas-ascii.md) e os templates de [modelo-modulo-comentado.md](./examples/modelo-modulo-comentado.md).
   - Garanta que todo arquivo de teoria responda **O QUÊ, COMO, ONDE, QUANDO e QUANDO NÃO USAR** com **Mapa Mental ASCII**, **Setas em ASCII** e **Árvore de Decisão Visual**.

4. **Validação Executável e Estática:**
   - Execute **100%** dos exemplos, mini-programas, avaliadores (`--self-test`) e suítes de testes no terminal usando o runtime/compilador real sempre que disponível.
   - Caso alguma ferramenta externa (ex.: `mvn`, `docker`, serviço cloud) não esteja instalada no ambiente local, realize validação estática rigorosa (parsing de XML/YAML/JSON, checagem de imports, Dockerfiles, compose.yml e assinaturas contra a documentação oficial) e **informe com total transparência** ao usuário o que foi executado vs. o que foi validado estaticamente.
   - Remova artefatos temporários de build (`__pycache__`, `target/` temporário, etc.) antes de encerrar.

5. **Auditoria de Qualidade e Coerência para Iniciantes:**
   - Aplique o checklist de [checklist-auditoria-e-referencias.md](./references/checklist-auditoria-e-referencias.md) verificando se um iniciante consegue avançar do `00` ao `NN` sem saltos bruscos, jargões não explicados, pré-requisitos vazados ou desafios incoerentes. Corrija qualquer lacuna encontrada antes de entregar.

6. **Busca e Curadoria de Documentação Oficial, Conteúdos Web e YouTube:**
   - Use ferramenta de busca na web para localizar **URLs reais e verificadas**:
     - Páginas da **documentação oficial** por tema/módulo;
     - Artigos/guias técnicos confiáveis na web;
     - **Vídeos ou playlists no YouTube** (canais oficiais, mantenedores ou educadores reconhecidos) que ajudem iniciantes a visualizar e fixar cada bloco.
   - **Regra estrita:** nunca invente URLs de memória. Insira apenas links verificados em resultados reais de ferramentas nesta sessão.
