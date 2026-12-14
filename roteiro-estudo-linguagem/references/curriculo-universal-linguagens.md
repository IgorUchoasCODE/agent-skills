# Currículo Universal para Estudo de Linguagens de Programação

Adapte estas camadas às características idiomáticas da linguagem solicitada (ex.: *ownership/borrowing* em Rust, *goroutines/channels* em Go, *event loop/prototypes* em JS, *data model/dunders* em Python, *JVM/generics* em Java), mantendo a ordem de dependência estrita.

## Camada 0 — Extremo Básico: Ambiente e Modelo de Execução
- O que é a linguagem (compilada, interpretada, JIT), onde roda e como executar um arquivo pelo terminal.
- Estrutura mínima de entrada (`main`, top-level script), saída padrão (`print`/`console.log`) e leitura de argumentos básicos.
- Variáveis, constantes, imutabilidade padrão vs mutabilidade e regras de escopo léxico.

## Camada 1 — Tipos Primitivos, Operadores e Controle de Fluxo
- Tipos fundamentais (números inteiros vs ponto flutuante, textos/UTF-8, booleanos, ausência de valor `null`/`nil`/`Option`).
- Operadores aritméticos, lógicos, comparação estrita e precedência.
- Condicionais (`if/else`, `switch`/`match`) e laços (`for`, `while`, iteração segura sem loop infinito).

## Camada 2 — Estruturas de Dados e Coleções
- Listas/Arrays/Slices, Dicionários/Maps/Hashes, Sets e Tuplas/Structs básicos.
- Cópia por valor vs referência na memória (stack vs heap explicado com diagrama ASCII simples).
- Operações idiomáticas de transformação, busca e filtragem.

## Camada 3 — Funções, Escopo e Modularização
- Anatomia completa de uma função: assinatura, parâmetros, valores padrão, retorno e pureza.
- Funções de ordem superior / closures (quando aplicável à linguagem).
- Divisão do projeto em múltiplos arquivos/pacotes (`import`/`export`, `mod`, `package`) e gerenciador oficial de pacotes.

## Camada 4 — Modelagem de Dados, Abstrações e Erros
- Structs, Classes, Interfaces, Protocols ou Traits: encapsulamento, visibilidade pública/privada e polimorfismo.
- **Composição vs Herança** aplicada à linguagem.
- Tratamento robusto de falhas (`try/catch` com erros tipados customizados ou `Result<T, E>` / retorno explícito de `error`).

## Camada 5 — I/O, Concorrência e Assincronismo
- Sistema de arquivos, caminhos seguros entre sistemas operacionais, variáveis de ambiente e serialização JSON.
- Concorrência/Assincronismo real da linguagem (`async/await`, `Threads`, `Goroutines`, `Channels`), condições de corrida (*race conditions*), timeouts e cancelamento.
- Comunicação em rede / HTTP cliente e servidor.

## Camada 6 — Padrões de Mercado, Arquitetura e Testes Automatizados
- Separação de responsabilidades ( Domínio / Serviço / Repositório / Adaptadores ) e Injeção de Dependência idiomática.
- Testes unitários usando o test runner nativo ou padrão de mercado (com *fakes/mocks* simples sem acoplamento externo).
- Segurança básica (validação de entrada, prevenção de injeção, não exposição de segredos).

## Camada 7 — Extremo Avançado: Internals, Performance e Metaprogramação
- Como a linguagem funciona por baixo dos panos (gerenciamento de memória, Garbage Collector / Borrow Checker / V8 / Bytecode).
- Iteradores customizados, Generics avançados, Macros, Decorators, Reflection ou Proxies.
- Benchmarking real, complexidade algorítmica prática e armadilhas de performance em produção.

## Camada 8 — Projeto Final Integrador
- Aplicação realista e autocontida que conecta todas as camadas anteriores, acompanhada de checklist de qualidade profissional e desafios evolutivos em níveis.
