# Modelos de Referência de Módulos Didáticos

Use estes dois modelos como régua de clareza, profundidade teórica, comentários linha a linha / componente a componente e curadoria de referências verificadas.

---

# PARTE A — Modelo de Módulo de Linguagem de Programação

## 1. Modelo de `teoria/README.md` (Linguagem)

```markdown
# Módulo 02 — Funções, Escopo e Retorno Seguro

- **Versão alvo:** `<Linguagem + Versão Estável/LTS verificada na doc oficial>`
- **Pré-requisitos:** módulos 00 e 01 concluídos.

## 1. Objetivo
Compreender como encapsular lógica reutilizável em funções puras sem vazar variáveis para o restante do programa.

## 2. Dissecando cada componente da sintaxe

| Componente | Exemplo | Papel exato |
|---|---|---|
| Palavra-chave | `function` / `def` / `fn` | Avisa ao motor/compilador que estamos declarando um bloco invocável |
| Identificador | `calcularTotal` | Nome em verbo que descreve a ação |
| Parâmetros | `(preco, taxa = 0.1)` | Variáveis locais que recebem os dados de entrada (com padrão opcional) |
| Corpo e `return` | `return preco * (1 + taxa)` | Encerra a função imediatamente e devolve o valor calculado a quem chamou |

## 3. Modelo Mental na Memória (Call Stack)

Código principal chama calcularTotal(100)
  └──► [Frame criado na Stack: { preco: 100, taxa: 0.1 }]
         └── calcula 110
  ◄── [Retorna 110 e destrói variáveis locais da memória]

## 4. Como, Onde e Quando Usar (e Quando NÃO Usar)

| Dimensão | Orientação prática |
|---|---|
| **Como usar** | Prefira funções pequenas, com validação de entrada logo no início (*early return*) e sem alterar estado externo. |
| **Onde usar** | Regras de cálculo, transformações de dados, validações e orquestração de etapas de negócio. |
| **Quando usar** | Sempre que um trecho tiver responsabilidade única clara ou precisar ser testado isoladamente. |
| **Quando NÃO usar** | Não quebre 2 linhas triviais em dezenas de microfunções que só dificultam a leitura; evite funções que misturam I/O com cálculo puro. |

## 5. Armadilhas Comuns e Evolução de Versões
- Esquecer o `return` (devolve `undefined`/`None` silenciosamente em linguagens dinâmicas).
- Alterar objetos/arrays recebidos por parâmetro sem cópia defensiva (efeito colateral oculto).
- **Legado vs Atual:** explique caso versões antigas exigissem sintaxe verbosa substituída na versão atual.

## 6. Referências Oficiais e Materiais Complementares (Docs, Web e YouTube)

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

Ao ensinar frameworks (Spring Boot, FastAPI, NestJS, Next.js, etc.), **tanto o manifesto/configuração quanto o código** devem ser comentados linha a linha explicando anotações, objetos gerenciados pelo container, validações e fluxo completo.

## 1. Modelo de `teoria/README.md` (Framework)

```markdown
# Módulo 02 — Camada Web, Validação de Entrada e Erros Padronizados (RFC 9457)

- **Stack alvo:** `<Framework + Versão GA verificada na doc oficial>`
- **Pré-requisitos:** Trilha da linguagem base + módulos 00 e 01 desta trilha.

## 1. Objetivo
Construir endpoints HTTP previsíveis, validados na borda de entrada e com respostas de erro padronizadas, sem vazar detalhes internos para o cliente.

## 2. Dissecação de Anotações, Objetos e Configurações

| Componente | Onde fica | O que faz internamente |
|---|---|---|
| `@RestController` / Router | Classe controladora | Registra a classe no container e serializa retornos diretamente no corpo HTTP |
| `@RequestMapping` + `version` | Classe / método | Mapeia rota e negocia versão de API nativamente antes de invocar o handler |
| DTO imutável (`record` / schema) | Entrada/saída HTTP | Isola o contrato externo das entidades internas de persistência |
| Handler global de exceções | Classe `@RestControllerAdvice` | Intercepta falhas de validação/negócio e traduz para JSON `ProblemDetail` (RFC 9457) |

## 3. Fluxo da Requisição (Diagrama ASCII)

Cliente HTTP ──► Servlet/Router ──► Validação DTO ──► Controller ──► Service
                                         │ (inválido)
                                         ▼
                              Advice Global (HTTP 400 ProblemDetail)

## 4. Como, Onde e Quando Usar (e Quando NÃO Usar)
- **Como/Onde usar:** sempre valide DTOs na borda HTTP e mantenha regras de negócio na camada de serviço.
- **Quando NÃO usar:** nunca exponha entidades de banco diretamente no retorno HTTP nem capture exceções genéricas devolvendo `stacktrace` ao usuário final.

## 5. Legado vs Estável Atual
Explique exatamente o que mudou na versão atual (ex.: pacote de serialização, propriedades de versionamento, substituição de classes depreciadas).

## 6. Referências Oficiais e Materiais Complementares (Docs, Web e YouTube)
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
