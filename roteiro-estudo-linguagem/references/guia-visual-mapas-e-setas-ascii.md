# Guia Visual: Mapas Mentais, Setas em ASCII, Árvores de Decisão e Fluxos

Este guia define os **4 métodos visuais obrigatórios** para todas as trilhas criadas com a skill `roteiro-estudo-linguagem` (Linguagens de Programação, Frameworks de Mercado e Tecnologias/Plataformas).

> **Por que ASCII como padrão universal?**
> Diagramas em texto monoespaçado (`text`) funcionam em **100%** dos ambientes: terminal CLI, VS Code, GitHub, GitLab, Obsidian e leitores de tela, sem depender de plugins ou renderizadores externos. Quando o material for visualizado em GitHub/Obsidian, diagramas `mermaid` podem ser adicionados como **complemento opcional**.

---

## Regras de Ouro de Alinhamento Monoespaçado

1. **Sempre use blocos ````text````** (nunca código sem tag ou fonte proporcional).
2. **Sublinhe cada token** exatamente pela sua largura com `─` (`───`).
3. **Desça hastes verticais (`│`)** em coluna fixa a partir do centro de cada sublinhado.
4. **Ordene as explicações da direita para a esquerda** usando `└─` na linha mais baixa de cada coluna — assim as linhas nunca se cruzam!
5. **Nunca deixe uma seta atravessar outra** ou quebrar a linha no meio.

---

## 1. Anatomia com Setas em ASCII (Token a Token)

### 1.1 Cenário: Linguagem de Programação (ex.: Python / TypeScript / Java)

```text
def   calcular_total ( preco: float , taxa: float = 0.10 ) -> float :
───   ──────────────   ────────────   ──────────────────    ────────
 │          │               │                 │                 │
 │          │               │                 │                 └─ TIPO DE RETORNO: avisa que devolve decimal (type hint)
 │          │               │                 └─ PARÂMETRO OPCIONAL: se quem chamou omitir, assume 0.10 (10%)
 │          │               └─ PARÂMETRO OBRIGATÓRIO: recebe o valor de entrada
 │          └─ IDENTIFICADOR: nome em verbo claro (aparece na Call Stack)
 └─ PALAVRA-CHAVE: declara uma nova função reutilizável
```

### 1.2 Cenário: Framework de Mercado (ex.: Spring Boot / FastAPI / NestJS)

```text
@PostMapping("/pedidos")   ResponseEntity<PedidoDTO>   criar( @Valid @RequestBody NovoPedidoReq req )
────────────────────────   ─────────────────────────   ─────  ────── ──────────── ─────────────────
           │                           │                 │      │         │               │
           │                           │                 │      │         │               └─ DTO IMUTÁVEL: contrato de entrada
           │                           │                 │      │         └─ DESERIALIZAÇÃO: converte JSON do body
           │                           │                 │      └─ VALIDAÇÃO: barra payload inválido (HTTP 400 RFC 9457)
           │                           │                 └─ MÉTODO HANDLER: recebe o pedido validado
           │                           └─ ENVELOPE HTTP: controla status code (201) + corpo JSON
           └─ ROTA + VERBO: aceita apenas HTTP POST em /pedidos
```

### 1.3 Cenário: Tecnologia / Plataforma / CLI (ex.: Docker, Kubernetes, Git, SQL)

```text
docker   run   --rm   -d   --name meu-site   -p 8080:80   nginx:1.27-alpine
──────   ───   ────   ──   ───────────────   ──────────   ─────────────────
  │       │      │     │           │               │               │
  │       │      │     │           │               │               └─ IMAGEM:TAG -> molde oficial + versão fixa (nunca :latest!)
  │       │      │     │           │               └─ PORTA (HOST:CONTAINER) -> seu PC :8080 aponta para :80 lá dentro
  │       │      │     │           └─ NOME ÚNICO -> apelido legível para parar/ver logs depois
  │       │      │     └─ DETACHED -> roda em segundo plano sem travar o terminal
  │       │      └─ AUTO-LIMPEZA -> apaga o container ao encerrar (não use em servidor contínuo)
  │       └─ SUBCOMANDO -> baixa a imagem (se faltar), cria e inicia o container
  └─ BINÁRIO CLI -> envia o pedido para o motor Docker (daemon)
```

---

## 2. Mapa Mental em Árvore ASCII (Visão Panorâmica do Módulo)

Use **um Mapa Mental ASCII logo após o Glossário** em cada `teoria/README.md`. Ele conecta em 10 segundos *por que o assunto existe*, *suas peças*, *armadilhas* e *próximo passo*.

### 2.1 Exemplo — Linguagem de Programação (Funções e Escopo)

```text
                        [ FUNÇÕES & ESCOPO ]
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        ▼                         ▼                         ▼
  [ POR QUE EXISTE ]       [ PEÇAS CENTRAIS ]        [ ARMADILHAS ]
  ├── Evitar repetição     ├── Parâmetros + Padrão   ├── Esquecer return
  ├── Testar isolado       ├── Validação Fail-Fast   ├── Alterar lista/objeto
  └── Nomes com sentido    └── Escopo Local (Stack)  │   recebido sem cópia
                                                     └── Misturar I/O + cálculo
```

### 2.2 Exemplo — Framework de Mercado (Camada Web & RFC 9457)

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

### 2.3 Exemplo — Tecnologia / Plataforma (Ciclo de Vida de Containers)

```text
                   [ CICLO DE VIDA DE CONTAINERS ]
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        ▼                         ▼                         ▼
   [ NASCIMENTO ]           [ OPERAÇÃO AO VIVO ]      [ ENCERRAMENTO ]
   ├── docker run           ├── docker ps (-a)        ├── docker stop (SIGTERM)
   ├── -d (2º plano)        ├── docker logs -f        ├── docker kill (SIGKILL)
   ├── -p HOST:CONT         ├── docker exec -it sh    └── docker rm (-f)
   └── --name apelido       └── docker stats / top        (ou --rm automático)
```

---

## 3. Árvore de Decisão Visual ASCII ("Quando Usar vs Quando NÃO Usar")

Antes ou junto da tabela de trade-offs, inclua uma árvore de perguntas rápidas (`Sim / Não`) para o iniciante saber decidir na vida real:

### 3.1 Exemplo — Persistência em Containers (Docker)

```text
Preciso guardar dados gerados dentro do container?
 ├── NÃO (é temporário / cache descartável) ──► Não monte nada (camada RW efêmera)
 └── SIM
      ├── É código-fonte que estou editando no VS Code agora?
      │     └── SIM ──► Bind Mount (--mount type=bind)
      ├── É senha/chave temporária que NUNCA pode tocar o SSD?
      │     └── SIM ──► tmpfs em RAM (--mount type=tmpfs)
      └── É banco de dados ou arquivo que deve sobreviver em produção?
            └── SIM ──► Named Volume (--mount type=volume)
```

### 3.2 Exemplo — Escolha de Estrutura de Dados (Linguagens)

```text
Preciso guardar uma coleção de itens em memória?
 ├── Preciso buscar rápido por uma chave única (ex.: CPF -> Usuário)?
 │     └── SIM ──► Map / Dict / HashMap (O(1) médio)
 ├── Preciso garantir que NÃO haja elementos duplicados?
 │     └── SIM ──► Set / HashSet
 └── A ordem de inserção ou índice numérico importa (e pode repetir)?
       └── SIM ──► List / Array / Slice
```

---

## 4. Diagramas de Fluxo / Estado / Memória (+ Mermaid Opcional)

Sempre desenhe o fluxo principal do módulo em ASCII (Call Stack/Heap, máquina de estados, pipeline de requisição ou camadas de disco).

**Quando usar Mermaid opcional (`mermaid`):**
Se a trilha for consumida principalmente no GitHub ou Obsidian, você pode incluir um bloco `mermaid` logo abaixo do diagrama ASCII para visualização gráfica rica — **nunca substituindo** o diagrama ASCII, pois no terminal puro o Mermaid aparece apenas como texto bruto.
