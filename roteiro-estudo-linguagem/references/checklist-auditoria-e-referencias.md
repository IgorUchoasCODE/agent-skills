# Checklist de Auditoria de Qualidade, Coerência para Iniciantes e Curadoria de Referências

Execute este checklist **obrigatoriamente** após gerar ou atualizar qualquer trilha de estudo (linguagem ou framework) e corrija todas as pendências encontradas antes de entregar ao usuário.

---

## Bloco 1 — Coerência Didática para Iniciantes

- [ ] **Curva progressiva real:** o Módulo `00` começa no extremo básico (dor real, analogia, instalação, comando de teste) e empurra internals pesados para módulos posteriores após a prática inicial.
- [ ] **Zero pré-requisito invertido:** nenhum módulo `N` usa sintaxe, API, comando, anotação, estrutura de dados ou padrão que só será explicado em `N + 1` ou depois.
- [ ] **Glossário no primeiro contato:** siglas e termos técnicos (`CLI`, `Daemon`, `JVM`, `Heap`, `IoC`, `DTO`, `RAG`, `MCP`, `Race Condition`, `N+1`) são traduzidos em linguagem simples na primeira aparição.
- [ ] **Exemplos simples antes de complexos:** cada módulo começa resolvendo um problema pequeno e claro antes de evoluir para o caso completo.
- [ ] **Desafios alinhados e honestos:** os desafios não copiam a solução do exemplo e só exigem conceitos presentes em `00..N` (ou marcam claramente `Bônus de Pesquisa`).

---

## Bloco 2 — Rigor Técnico e Documentação Oficial

- [ ] **Versão estável mais atual verificada:** a trilha declara explicitamente a versão estável (GA/LTS) confirmada em ferramentas/documentação oficial durante a sessão.
- [ ] **Zero APIs ou comandos depreciados como padrão:** nenhum exemplo ensina métodos/classes/flags obsoletas ou removidas como prática recomendada (ex.: `version:` em `compose.yml`, `:latest` em Dockerfiles).
- [ ] **Preview/Experimental sinalizado:** qualquer recurso *preview*, *incubator* ou *experimental* possui aviso explícito e flags necessárias.
- [ ] **Casos de borda e segurança tratados:** validações de entrada (`null`/negativos/vazios), fechamento de recursos (`try-with-resources`/`using`/`with`), prevenção de injeção, usuário não-root e segredos fora do código-fonte/imagens.

---

## Bloco 3 — Profundidade Visual, Teoria e Comentários no Código

- [ ] **Mapa Mental em Árvore ASCII:** cada `teoria/README.md` abre a visão panorâmica do módulo conectando *por que existe*, *peças centrais* e *armadilhas*.
- [ ] **Código / Comandos Anotados com Setas em ASCII:** os comandos e sintaxes centrais são dissecados token a token com sublinhados (`───`) e setas (`│`, `└─`) alinhados em bloco ````text```` sem linhas cruzadas.
- [ ] **Teoria completa (`teoria/README.md`):** contém Objetivo, Glossário, Dissecação detalhada (`O QUÊ / COMO / POR QUÊ`), Diagrama de Fluxo/Estado/Memória ASCII, **Árvore de Decisão Visual + Como/Onde/Quando Usar e Quando NÃO Usar**, Armadilhas Comuns e Evolução de Versões.
- [ ] **Código extremamente comentado (`exemplos/`):** cada classe, interface, `record`/`struct`, anotação, campo, construtor, método, parâmetro, retorno e configuração relevante explica **O QUÊ**, **COMO** e **POR QUÊ**.
- [ ] **Tecnologias / Plataformas / CLIs:** comandos entregues em `exemplos/comandos-comentados.md` (Bash/PowerShell + saída esperada + troubleshooting), mini-programas práticos em exemplos e desafios, `gabarito-comentado.md` separado e sistema avaliador (`quiz` + `validar` + `anatomia`).
- [ ] **Manifestos e configurações comentados:** arquivos como `pom.xml`, `application.yml`, `package.json`, `pyproject.toml`, `Dockerfile` ou `compose.yml` explicam o papel de cada dependência/propriedade.

---

## Bloco 4 — Validação Executável e Estática

- [ ] **Execução real:** todos os exemplos e suítes de testes foram executados com sucesso quando o runtime/compilador/build tool está presente na máquina.
- [ ] **Validação estática transparente:** caso alguma ferramenta externa (ex.: `mvn`, `gradle`, `docker`) não esteja instalada no ambiente, o XML/YAML/JSON e as APIs foram validados estaticamente contra a documentação oficial e a limitação é informada claramente no relatório final.
- [ ] **Workspace limpo:** diretórios temporários de compilação/teste (`.build/`, `target/` temporário, `.pyc`, etc.) foram limpos ao final.

---

## Bloco 5 — Protocolo de Busca e Curadoria (Documentação Oficial + Web + YouTube)

Para cada módulo (ou por bloco temático no `README.md` raiz + links específicos em cada `teoria/README.md`), execute buscas reais usando as ferramentas de pesquisa disponíveis:

1. **Documentação Oficial (obrigatório em 100% dos módulos):**
   - Busque a página exata da documentação oficial da tecnologia para o assunto do módulo (ex.: `docs.oracle.com`, `dev.java`, `docs.spring.io`, `developer.mozilla.org`, `docs.python.org`, `doc.rust-lang.org`, `go.dev/doc`).
2. **Conteúdo Web Complementar (artigos/guias confiáveis):**
   - Busque guias técnicos atualizados para a versão estável que reforcem o entendimento visual ou casos práticos do módulo.
3. **Vídeos e Playlists do YouTube:**
   - Pesquise no YouTube (via busca web com `site:youtube.com` ou termos do tema + canal oficial/educador reconhecido) vídeos **diretamente relacionados ao módulo**, preferindo conteúdo didático para quem está começando naquele tópico e atualizado para a geração atual da tecnologia.
   - Prefira canais oficiais da tecnologia (ex.: Java/Inside Java, SpringDeveloper, Go, Rust, Python) e canais educacionais reconhecidos com boa didática no idioma do aluno (PT-BR e/ou EN).

### Regra Inegociável de Integridade de Links
- **NUNCA invente, deduza ou complete URLs de memória** (especialmente IDs de vídeo do YouTube `watch?v=...`).
- Só inclua um link se ele tiver sido **retornado e verificado em uma busca/ferramenta nesta sessão**. Se a busca não retornar um vídeo específico confiável, linke apenas o canal/documentação oficial verificada ou informe que não foi possível verificar um vídeo específico naquele ambiente.

### Formato Padrão para Inserir no Final de Cada `teoria/README.md` (e no `README.md` Raiz)

```markdown
## Referências Oficiais e Materiais Complementares (Docs, Web e YouTube)

| Tipo | Título / Recurso | Fonte / Canal | Nível | Para que consultar | URL |
|---|---|---|---|---|---|
| Documentação Oficial | <Título da página oficial> | <Site oficial> | Base / Referência | Conferir assinatura oficial, defaults e regras da versão atual | `<URL verificada via busca>` |
| Artigo / Guia Web | <Título do guia técnico> | <Autor / Portal> | Iniciante / Intermediário | Ver explicação alternativa e exemplos visuais | `<URL verificada via busca>` |
| Vídeo / Playlist YouTube | <Título do vídeo ou playlist> | <Nome do Canal> | Iniciante / Prático | Acompanhar passo a passo visual e consolidar o modelo mental | `<URL verificada via busca>` |
```
