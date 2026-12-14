# Modelo de Referência de um Módulo Didático

Use este modelo como régua de clareza, simplicidade e detalhamento ao redigir cada módulo.

---

## 1. Modelo de `teoria/README.md`

```markdown
# Módulo 02 — Funções e Escopo

Pré-requisitos: módulos 00 e 01 concluídos.

## 1. Objetivo
Compreender como encapsular lógica reutilizável em funções sem vazar variáveis para o restante do programa.

## 2. Dissecando cada componente da sintaxe

| Componente | Exemplo | Papel exato |
|---|---|---|
| Palavra-chave | `function` / `def` / `fn` | Avisa ao motor que estamos declarando um bloco invocável |
| Identificador | `calcularTotal` | Nome em verbo que descreve a ação |
| Parâmetros | `(preco, taxa = 0.1)` | Variáveis locais que recebem os dados de entrada (com padrão opcional) |
| Corpo e `return` | `return preco * (1 + taxa)` | Encerra a função imediatamente e devolve o valor calculado a quem chamou |

## 3. Modelo Mental na Memória (Call Stack)

Código principal chama calcularTotal(100)
  └──► [Frame criado na Stack: { preco: 100, taxa: 0.1 }]
         └── calcula 110
  ◄── [Retorna 110 e destrói variáveis locais da memória]

## 4. Armadilhas Comuns
- Esquecer o `return` (devolve `undefined`/`None` silenciosamente).
- Alterar objetos/arrays recebidos por parâmetro sem intenção (efeito colateral).

## 5. Uso no Mercado
No mercado, funções pequenas e puras (mesma entrada → mesma saída, sem alterar estado global) são a base de sistemas fáceis de testar.
```

---

## 2. Modelo de `exemplos/<tema>.comentado.<ext>`

Regras para os comentários no código:
- Comente **cada etapa e cada componente da linha**, não apenas resumos vagos.
- Mantenha o código curto, limpo e 100% executável.

```js
// [Declaração] "function" define a função; "aplicarDesconto" é o nome pelo qual ela será chamada.
// [Parâmetros] "preco" é obrigatório; "percentual = 10" assume 10 automaticamente se omitido na chamada.
function aplicarDesconto(preco, percentual = 10) {
  // [Guarda de validação] Verifica tipo e faixa ANTES de calcular para falhar cedo e com mensagem clara.
  if (typeof preco !== "number" || preco < 0) {
    // [throw + RangeError] Interrompe a execução atual e sobe um erro semântico para quem chamou.
    throw new RangeError("O preço deve ser um número maior ou igual a zero.");
  }

  // [Constante local] "fator" vive apenas dentro desta execução da função (escopo de bloco) e não pode ser reatribuída.
  // Dividimos por 100 para transformar 10% em 0.10 e subtraímos de 1 (sobrando 0.90 do valor).
  const fator = 1 - percentual / 100;

  // [return] Devolve o resultado numérico final para a linha que invocou a função e libera o frame da pilha.
  return preco * fator;
}

// [Invocação 1] Passamos os dois argumentos explicitamente: preco = 200, percentual = 25.
const precoPromocional = aplicarDesconto(200, 25);
console.log("Com 25% de desconto:", precoPromocional); // Saída esperada: 150

// [Invocação 2] Omitimos o segundo argumento; o motor aplica o valor padrão (percentual = 10).
const precoPadrao = aplicarDesconto(200);
console.log("Com desconto padrão (10%):", precoPadrao); // Saída esperada: 180
```

---

## 3. Modelo de `desafios/README.md`

```markdown
# Desafios — Funções e Escopo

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
