# Currículo Universal para Estudo de Linguagens de Programação

Adapte estas camadas às características idiomáticas da linguagem solicitada (ex.: *ownership/borrowing* em Rust, *goroutines/channels* em Go, *event loop/prototypes* em JS/TS, *data model/dunders* em Python, *JVM/generics/records/virtual threads* em Java), mantendo a ordem de dependência estrita e **validando cada versão e API na documentação oficial**.

> **Separação Limpa:** Este currículo cobre exclusivamente a **linguagem pura (core + biblioteca padrão)**. Quando o objetivo incluir frameworks de mercado (Spring Boot, React/Next, FastAPI, NestJS, etc.), crie uma trilha separada usando [curriculo-frameworks-mercado.md](./curriculo-frameworks-mercado.md) após consolidar as camadas abaixo.

---

## Camada 0 — Extremo Básico: Preparação do Ambiente e Modelo de Execução
- Instalação completa do toolchain na **versão estável (LTS/GA) mais atual**, verificação pelo terminal e configuração de editor/LSP.
- O que é a linguagem (compilada, interpretada, JIT, VM/bytecode), ciclo de build/execução e mapa de evolução de versões recentes.
- Estrutura mínima de entrada (`main`, *top-level script*, *compact source files* quando aplicável), saída padrão/erro (`stdout`/`stderr`) e leitura de argumentos básicos.
- Variáveis, constantes, imutabilidade padrão vs mutabilidade e regras de escopo léxico.

## Camada 1 — Tipos Primitivos, Operadores e Controle de Fluxo
- Tipos fundamentais (inteiros vs ponto flutuante e armadilhas IEEE 754 em dinheiro, textos/UTF-8, booleanos, ausência de valor `null`/`nil`/`Option`).
- Operadores aritméticos, lógicos, *bitwise*, comparação estrita e precedência.
- Condicionais (`if/else`, `switch`/`match` exaustivo) e laços (`for`, `while`, iteração segura sem loop infinito).

## Camada 2 — Estruturas de Dados e Coleções
- Listas/Arrays/Slices, Dicionários/Maps/Hashes, Sets e Tuplas/Structs básicos.
- Cópia por valor vs referência na memória (**Stack vs Heap** explicado com diagrama ASCII simples).
- Operações idiomáticas de transformação, busca, ordenação e filtragem sem efeitos colaterais acidentais.

## Camada 3 — Funções, Escopo e Modularização
- Anatomia completa de uma função/método: assinatura, parâmetros, valores padrão, retorno, recursão e pureza.
- Funções de ordem superior / lambdas / closures.
- Divisão do projeto em múltiplos arquivos/pacotes (`import`/`export`, `mod`, `package`) e gerenciador oficial de dependências/build.

## Camada 4 — Modelagem de Dados, Abstrações e Tratamento de Erros
- Structs, Classes, Records, Interfaces, Protocols ou Traits: encapsulamento, cópia defensiva, visibilidade, `equals`/`hashCode` e polimorfismo.
- **Composição vs Herança** aplicada à linguagem, tipos algébricos / *sealed types* e *pattern matching*.
- Tratamento robusto de falhas (`try/catch/finally` com exceções tipadas, `try-with-resources`, encadeamento de causa ou `Result<T, E>` / retorno explícito de `error`).

## Camada 5 — I/O, Redes, Concorrência e Assincronismo
- Sistema de arquivos, caminhos portáveis entre SOs, escrita atômica, variáveis de ambiente e serialização JSON.
- Concorrência/Assincronismo real da linguagem (`async/await`, `Threads`/`Virtual Threads`, `Goroutines`, `Channels`, `ScopedValue`), condições de corrida (*race conditions*), locks, timeouts e cancelamento.
- Comunicação em rede / HTTP cliente e servidor nativos da biblioteca padrão.

## Camada 6 — Padrões de Mercado, Arquitetura, Testes e Fundamentos de IA via HTTP
- Separação de responsabilidades (Domínio / Serviço / Repositório / Adaptadores) e Injeção de Dependência manual idiomática.
- Testes automatizados usando o test runner nativo ou padrão leve (com *fakes/stubs/spies* sem acoplamento externo).
- Segurança básica (validação de entrada, prevenção de injeção, *path traversal*, não exposição de segredos).
- Consumo direto de APIs modernas (ex.: APIs de LLMs via HTTP/SSE, *Structured Outputs*, *Function Calling* e protocolos abertos como MCP usando apenas a biblioteca padrão).

## Camada 7 — Extremo Avançado: Internals, Performance e Metaprogramação
- Como a linguagem funciona por baixo dos panos (gerenciamento de memória, Garbage Collector / Borrow Checker / V8 / JIT / Bytecode / FFM off-heap).
- Iteradores/pipelines customizados, Generics avançados, Macros, Decorators, Reflection, `MethodHandles` ou Proxies.
- Benchmarking real, profiling, complexidade algorítmica prática e armadilhas de performance em produção.

## Camada 8 — Projeto Final Integrador
- Aplicação realista e autocontida (sem frameworks externos) que conecta todas as camadas anteriores, com testes automatizados, checklist de qualidade profissional e desafios evolutivos.
