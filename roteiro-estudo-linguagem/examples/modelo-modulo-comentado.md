# Modelos de Referência de Módulos Didáticos

Use estes **3 modelos** como régua de clareza, recursos visuais (Mapa Mental em ASCII, Código/Comando Anotado com Setas em ASCII, Árvore de Decisão Visual), profundidade teórica, comentários linha a linha e curadoria de referências verificadas.

Consulte sempre [guia-visual-mapas-e-setas-ascii.md](../references/guia-visual-mapas-e-setas-ascii.md) para as regras de alinhamento monoespaçado.

---

# PARTE A — Modelo de Módulo de Linguagem de Programação

## 1. Modelo de `teoria/README.md` (Linguagem)

```markdown
# Módulo 02 — Funções, Escopo e Retorno Seguro

- **Versão alvo:** `<Linguagem + Versão Estável/LTS verificada na doc oficial>`
- **Pré-requisitos:** módulos 00 e 01 concluídos.

## 1. Objetivo e Explicação Intuitiva (Do Zero)
Compreender como encapsular lógica reutilizável em funções puras sem vazar variáveis para o restante do programa.

### Glossário de Termos Novos
- **Call Stack (Pilha de Chamadas):** Caderno temporário onde a linguagem anota quem chamou qual função e apaga a folha quando a função termina.
- **Efeito Colateral:** Quando uma função altera algo fora dela sem avisar (ex.: modificar uma lista global).

## 2. Mapa Mental do Módulo (Visão Panorâmica)

```text
                        [ FUNÇÕES & ESCOPO ]
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        ▼                         ▼                         ▼
  [ POR QUE EXISTE ]       [ PEÇAS CENTRAIS ]        [ ARMADILHAS ]
  ├── Evitar repetição     ├── Parâmetros + Padrão   ├── Esquecer return
  ├── Testar isolado       ├── Validação Fail-Fast   ├── Mutar parâmetro
  └── Nomes com sentido    └── Escopo Local (Stack)  └── Misturar I/O + cálculo
```

## 3. Anatomia Visual da Sintaxe (Setas em ASCII)

```text
function   aplicarDesconto ( preco , percentual = 10 ) { return preco * (1 - percentual / 100); }
────────   ───────────────   ─────   ───────────────     ─────────────────────────────────────
   │              │            │            │                              │
   │              │            │            │                              └─ RETORNO: encerra o frame e devolve valor
   │              │            │            └─ PARÂMETRO OPCIONAL: assume 10 se omitido na chamada
   │              │            └─ PARÂMETRO OBRIGATÓRIO: variável local criada na Stack
   │              └─ IDENTIFICADOR: verbo claro que aparece no Stack Trace
   └─ PALAVRA-CHAVE: declara bloco invocável reutilizável
```

## 4. Dissecação Completa de Cada Elemento

| Componente | O QUÊ faz | COMO funciona na Stack | POR QUE usamos |
|---|---|---|---|
| `function` / `def` / `fn` | Declara função | Registra referência invocável no escopo | Reaproveitar lógica com nome claro |
| Parâmetros `(a, b = 10)` | Recebe entradas | Aloca variáveis locais no novo frame | Evitar depender de variáveis globais |
| `return` | Devolve saída | Destrói o frame atual e entrega o valor ao chamador | Permitir composição e testes unitários |

## 5. Modelo Mental na Memória (Call Stack)

```text
Código principal chama aplicarDesconto(200, 25)
  └──► [Frame criado na Stack: { preco: 200, percentual: 25, fator: 0.75 }]
         └── calcula 150
  ◄── [Retorna 150 e destrói variáveis locais da memória]
```

## 6. Como, Onde e Quando Usar (Árvore de Decisão + Matriz)

```text
Devo extrair este trecho para uma função separada?
 ├── Tem uma responsabilidade única clara ou será reutilizado/testado?
 │     └── SIM ──► Crie uma função pura pequena com early return
 └── São apenas 2 linhas triviais usadas 1 única vez sem ganho de legibilidade?
       └── SIM ──► Mantenha inline (evite fragmentação excessiva)
```

| Dimensão | Orientação prática |
|---|---|
| **Como usar** | Prefira funções pequenas, com validação de entrada logo no início (*early return*) e sem alterar estado externo. |
| **Onde usar** | Regras de cálculo, transformações de dados, validações e orquestração de etapas de negócio. |
| **Quando usar** | Sempre que um trecho tiver responsabilidade única clara ou precisar ser testado isoladamente. |
| **Quando NÃO usar** | Não quebre 2 linhas triviais em dezenas de microfunções que só dificultam a leitura; evite funções que misturam I/O com cálculo puro. |

## 7. Armadilhas Comuns e Evolução de Versões
- Esquecer o `return` (devolve `undefined`/`None` silenciosamente em linguagens dinâmicas).
- Alterar objetos/arrays recebidos por parâmetro sem cópia defensiva (efeito colateral oculto).
- **Legado vs Atual:** explique caso versões antigas exigissem sintaxe verbosa substituída na versão atual.

## 8. Referências Oficiais e Materiais Complementares (Docs, Web e YouTube)

| Tipo | Título / Recurso | Fonte / Canal | Nível | Para que consultar | URL |
|---|---|---|---|---|---|
| Documentação Oficial | `<Página oficial verificada>` | `<Site oficial>` | Referência | Conferir regras de escopo e parâmetros | `<URL verificada via busca>` |
| Artigo Web | `<Guia verificado>` | `<Portal técnico>` | Iniciante | Ver exemplos visuais de Call Stack | `<URL verificada via busca>` |
| Vídeo YouTube | `<Vídeo/Playlist verificado>` | `<Canal>` | Iniciante | Consolidar visualmente chamadas e escopo | `<URL verificada via busca>` |
```

## 2. Modelo de `exemplos/<tema>.comentado.<ext>` (Linguagem)

Regras para os comentários no código:
- Comente **cada componente relevante** (palavra-chave, parâmetro, guarda, expressão, retorno e chamada): **O QUÊ**, **COMO** e **POR QUÊ**.
- Mantenha o código curto, limpo e **100% executável**.

```js
// [Declaração] "function" cria um bloco reutilizável; "aplicarDesconto" identifica a função na Call Stack.
// [Parâmetros] "preco" é obrigatório; "percentual = 10" recebe valor padrão se o chamador omitir o 2º argumento.
function aplicarDesconto(preco, percentual = 10) {
  // [Guarda / Fail-Fast] Valida tipo e faixa ANTES de calcular, evitando propagar NaN ou desconto negativo.
  if (typeof preco !== "number" || Number.isNaN(preco) || preco < 0) {
    // [throw + RangeError] Interrompe o frame atual imediatamente e sinaliza erro semântico ao chamador.
    throw new RangeError("O preço deve ser um número válido maior ou igual a zero.");
  }

  // [Constante local] "fator" existe apenas dentro desta invocação (escopo de bloco) e não pode ser reatribuída.
  // [Cálculo] Converte percentual (ex.: 10 -> 0.10) e subtrai de 1 para obter a fração a pagar (0.90).
  const fator = 1 - percentual / 100;

  // [return] Devolve o resultado numérico para quem chamou e libera as variáveis locais desta chamada na Stack.
  return preco * fator;
}

// [Invocação 1] Passa ambos os argumentos: preco = 200, percentual = 25.
const precoPromocional = aplicarDesconto(200, 25);
console.log("Com 25% de desconto:", precoPromocional); // Saída esperada: 150

// [Invocação 2] Omite o segundo argumento; o runtime aplica o padrão percentual = 10.
const precoPadrao = aplicarDesconto(200);
console.log("Com desconto padrão (10%):", precoPadrao); // Saída esperada: 180
```

## 3. Modelo de `desafios/README.md`

```markdown
# Desafios — Funções, Escopo e Retorno Seguro

Pré-requisitos: apenas conceitos dos módulos 00, 01 e 02.

## Desafio 2.1 — Fixação Direta (Conversor de Temperatura)
Crie funções puras `celsiusParaFahrenheit(c)` e `fahrenheitParaCelsius(f)`.
- **Critério de aceite:** `fahrenheitParaCelsius(celsiusParaFahrenheit(25))` deve resultar em `25`.

## Desafio 2.2 — Aplicação e Casos de Borda (Frete por Faixa)
Crie `calcularFrete(pesoKg, distanciaKm)`:
- rejeite valores negativos ou zero lançando erro;
- aplique taxa fixa + custo por km;
- conceda frete grátis apenas quando `distanciaKm <= 15` e `pesoKg <= 2`.

## Desafio 2.3 — Cenário de Mercado (Composição de Regras)
Sem usar variáveis globais, crie três funções pequenas (`calcularSubtotal`, `calcularImposto`, `gerarResumoPedido`) onde a última orquestra as duas primeiras e devolve um resumo pronto para exibição.
```

---

# PARTE B — Modelo de Módulo de Framework de Mercado

Ao ensinar frameworks (Spring Boot, FastAPI, NestJS, Next.js, etc.), **tanto o manifesto/configuração quanto o código** devem ser comentados linha a linha explicando anotações, objetos gerenciados pelo container, validações e fluxo completo, além de incluir **Mapa Mental ASCII** e **Anatomia com Setas em ASCII**.

## 1. Modelo de `teoria/README.md` (Framework)

```markdown
# Módulo 02 — Camada Web, Validação de Entrada e Erros Padronizados (RFC 9457)

- **Stack alvo:** `<Framework + Versão GA verificada na doc oficial>`
- **Pré-requisitos:** Trilha da linguagem base + módulos 00 e 01 desta trilha.

## 1. Objetivo e Glossário
Construir endpoints HTTP previsíveis, validados na borda de entrada e com respostas de erro padronizadas (RFC 9457 Problem Details), sem vazar detalhes internos para o cliente.

## 2. Mapa Mental do Módulo

```text
                   [ CAMADA WEB & ERROS PADRONIZADOS ]
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        ▼                          ▼                          ▼
 [ ENTRADA SEGURA ]         [ PROCESSAMENTO ]         [ SAÍDA & ERROS ]
 ├── DTO Imutável           ├── Controller fino       ├── 200/201 explícito
 ├── @Valid / Zod /         │   (só traduz HTTP)      └── Advice Global ->
 │   Pydantic na borda      └── Service com regra         ProblemDetail (RFC 9457)
 └── Nunca expor Entidade       de negócio pura           (sem vazar stacktrace!)
```

## 3. Anatomia Visual do Endpoint (Setas em ASCII)

```text
@PostMapping("/pedidos")   ResponseEntity<PedidoDTO>   criar( @Valid @RequestBody NovoPedidoReq req )
────────────────────────   ─────────────────────────   ─────  ────── ──────────── ─────────────────
           │                           │                 │      │         │               │
           │                           │                 │      │         │               └─ DTO IMUTÁVEL: contrato externo
           │                           │                 │      │         └─ DESERIALIZAÇÃO: JSON -> objeto
           │                           │                 │      └─ VALIDAÇÃO: barra payload inválido (HTTP 400)
           │                           │                 └─ HANDLER: executa após validação
           │                           └─ ENVELOPE HTTP: status code (201) + corpo JSON
           └─ ROTA + VERBO: mapeia HTTP POST /api/pedidos
```

## 4. Dissecação de Anotações, Objetos e Configurações

| Componente | Onde fica | O que faz internamente |
|---|---|---|
| `@RestController` / Router | Classe controladora | Registra a classe no container e serializa retornos diretamente no corpo HTTP |
| `@RequestMapping` + `version` | Classe / método | Mapeia rota e negocia versão de API nativamente antes de invocar o handler |
| DTO imutável (`record` / schema) | Entrada/saída HTTP | Isola o contrato externo das entidades internas de persistência |
| Handler global de exceções | Classe `@RestControllerAdvice` | Intercepta falhas de validação/negócio e traduz para JSON `ProblemDetail` (RFC 9457) |

## 5. Fluxo da Requisição (Diagrama ASCII)

```text
Cliente HTTP ──► Servlet/Router ──► Validação DTO ──► Controller ──► Service
                                         │ (inválido)
                                         ▼
                              Advice Global (HTTP 400 ProblemDetail)
```

## 6. Como, Onde e Quando Usar (Árvore de Decisão + Matriz)
- **Como/Onde usar:** sempre valide DTOs na borda HTTP e mantenha regras de negócio na camada de serviço.
- **Quando NÃO usar:** nunca exponha entidades de banco diretamente no retorno HTTP nem capture exceções genéricas devolvendo `stacktrace` ao usuário final.

## 7. Legado vs Estável Atual
Explique exatamente o que mudou na versão atual (ex.: pacote de serialização, propriedades de versionamento, substituição de classes depreciadas).

## 8. Referências Oficiais e Materiais Complementares (Docs, Web e YouTube)
*(Preencher exclusivamente com URLs reais verificadas via ferramentas de busca nesta sessão.)*
```

## 2. Modelo de Configuração + Código Comentado (Framework)

```yaml
# [application.yml] Arquivo de configuração externa lido na subida da aplicação.
spring:
  mvc:
    problemdetails:
      # [RFC 9457] Faz o framework converter erros HTTP padrão em JSON estruturado (type, title, status, detail).
      enabled: true
```

```java
// [Bean Controller] @RestController combina @Controller + @ResponseBody para devolver JSON automaticamente.
@RestController
// [Rota Base] Define o prefixo comum de todos os endpoints desta classe.
@RequestMapping("/api/pedidos")
public class PedidoController {

    // [Dependência Imutável] Campo final garante que o serviço obrigatório seja injetado no construtor.
    private final CriarPedidoService service;

    // [Injeção por Construtor] O container DI entrega a instância gerenciada de CriarPedidoService sem @Autowired explícito.
    public PedidoController(CriarPedidoService service) {
        this.service = service;
    }

    // [Endpoint POST] Mapeia requisições HTTP POST em /api/pedidos e retorna status 201 Created com corpo DTO.
    @PostMapping
    public ResponseEntity<PedidoResponse> criar(
            // [@Valid] Aciona o Bean Validation antes de entrar no método; se falhar, dispara erro 400 padronizado.
            // [@RequestBody] Desserializa o JSON da requisição para o record imutável CriarPedidoRequest.
            @Valid @RequestBody CriarPedidoRequest request) {

        // [Delegação] O controller apenas repassa dados validados para o serviço e traduz o retorno para HTTP.
        PedidoResponse criado = service.executar(request);

        // [ResponseEntity] Permite controlar explicitamente o código HTTP (201) e o corpo serializado.
        return ResponseEntity.status(HttpStatus.CREATED).body(criado);
    }
}
```

---

# PARTE C — Modelo de Módulo de Tecnologia / Plataforma / CLI

Ao ensinar plataformas de deploy, infra, bancos ou CLIs (Docker, Kubernetes, Git, Linux, Terraform, SQL), use **comandos comentados em `.md`** (com variantes Bash/PowerShell quando diferirem), **setas em ASCII**, **Mapa Mental**, **Árvore de Decisão**, **mini-programas práticos** e **gabarito separado + sistema avaliador**.

## 1. Modelo de `teoria/README.md` (Tecnologia / Plataforma)

```markdown
# Módulo 01 — Primeiros Containers e Ciclo de Vida

- **Stack / Versão alvo:** Docker Engine v28 / v29
- **Pré-requisitos:** Módulo 00 concluído.

## 1. Objetivo e Explicação Intuitiva (Do Zero)
Explicação com analogia do mundo real + **Glossário de Termos Novos** traduzindo toda sigla antes de usá-la.

## 2. Mapa Mental do Módulo (Visão Panorâmica)

```text
                   [ CICLO DE VIDA DE CONTAINERS ]
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        ▼                         ▼                         ▼
   [ NASCIMENTO ]           [ OPERAÇÃO AO VIVO ]      [ ENCERRAMENTO ]
   ├── docker run           ├── docker ps (-a)        ├── docker stop (SIGTERM)
   ├── -d (2º plano)        ├── docker logs -f        ├── docker kill (SIGKILL)
   └── -p HOST:CONT         └── docker exec -it sh    └── docker rm (-f)
```

## 3. Anatomia Visual dos Comandos (Setas em ASCII)

```text
docker   run   -d   --name meu-site   -p 8080:80   nginx:1.27-alpine
──────   ───   ──   ───────────────   ──────────   ─────────────────
  │       │     │          │               │               │
  │       │     │          │               │               └─ IMAGEM:TAG oficial + versão fixa
  │       │     │          │               └─ PORTA: seu PC :8080 -> container :80
  │       │     │          └─ NOME: apelido humano único
  │       │     └─ DETACHED: roda em segundo plano sem travar o terminal
  │       └─ SUBCOMANDO: cria e inicia um container novo
  └─ CLI Docker
```

## 4. Dissecação Completa (O QUÊ / COMO / POR QUE) + Diagrama de Estados ASCII
Tabela dissecando cada flag/subcomando + máquina de estados `Created -> Running -> Exited -> Removed`.

## 5. Árvore de Decisão Visual + Como/Onde/Quando Usar (e Quando NÃO Usar)

```text
O container já existe (status Exited) e quero ligá-lo de novo?
 ├── SIM ──► docker start <nome>   (NÃO use docker run, senão cria outro!)
 └── NÃO ──► docker run -d --name <nome> ...
```

## 6. Armadilhas Clássicas + Legado vs Estável Atual
Erros reais de iniciantes + evolução das versões atuais.

## 7. Referências Oficiais e Materiais Complementares (Docs, Web e YouTube)
*(Somente URLs reais verificadas nesta sessão.)*
```

## 2. Modelo de `exemplos/comandos-comentados.md` (Tecnologia / Plataforma)

```markdown
## Passo 1 — Subir o serviço em segundo plano

**Bash:**
```bash
docker run -d --name meu-site -p 8080:80 nginx:1.27-alpine
```

- **Saída esperada:** um hash longo do container (ex.: `a1b2c3d4...`).
- **O QUÊ / COMO / POR QUE:** `-d` libera o terminal; `-p 8080:80` expõe no navegador (`http://localhost:8080`).
- **Se der erro (`port is already allocated`):** já existe algo usando a porta `8080`; troque para `-p 8081:80`.
```

## 3. Modelo de `desafios/README.md` + `desafios/gabarito-comentado.md`

- `desafios/README.md`: 3 desafios graduados (Fixação Direta, Casos de Borda, Cenário de Mercado) com critérios de aceite e comando do avaliador local (ex.: `python sistema-teste/avaliador.py validar 04` e `python sistema-teste/avaliador.py quiz 04`).
- `desafios/gabarito-comentado.md`: solução comentada separada com aviso para tentar resolver antes de consultar.
