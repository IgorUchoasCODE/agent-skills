# Currículo Universal para Tecnologias, Plataformas de Deploy, Infra e CLIs

Use este guia sempre que construir uma trilha focada em **tecnologias e plataformas operacionais** (que não são linguagens de programação puras nem frameworks web), como **Docker**, **Kubernetes**, **Git & GitHub**, **Linux & Shell**, **PostgreSQL / SQL**, **Terraform / IaC** e **Mensageria (Kafka / RabbitMQ)**.

> **Regra de Ouro do Extremo Básico:** Em plataformas de deploy e infra, **NUNCA** comece o Módulo `00` despejando internals do kernel, protocolos de baixo nível ou jargões de SRE. Comece pela dor real do usuário, uma analogia do cotidiano, tradução de cada sigla nova e o primeiro comando anotado com setas em ASCII.

---

## Camadas Progressivas (`00` a `09` — Dependência Linear Estrita)

### Camada 00 — Extremo Básico: O Problema Real, Instalação e Primeiro Contato
- **Dor real que a tecnologia resolve** (ex.: *"na minha máquina funciona"*, perder histórico de código sem Git, apagar banco sem transação).
- **Analogia intuitiva** + **Glossário de Termos Novos** (ex.: CLI, Daemon, Imagem vs Instância, Repositório vs Commit).
- Instalação passo a passo nos principais SOs (Windows/WSL2, macOS, Linux) + checagem de versão (`--version`).
- Primeiro comando funcionando com **setas em ASCII** + mini-programa local provando o problema antes da ferramenta.

### Camada 01 — Primeiros Passos Práticos e Ciclo de Vida Básico
- Operações essenciais do dia a dia (ex.: subir, listar, parar, religar e apagar; ou `init`, `status`, `add`, `commit`).
- Diferença entre execução pontual e serviço contínuo, modos interativos e flags mais comuns.
- Máquina de estados visual em ASCII (`Created -> Running -> Exited -> Removed`).

### Camada 02 — Inspeção, Diagnóstico e Como Funciona Por Baixo
- Somente agora (após o aluno já ter rodado o básico na prática!) abrir o capô:
  - Logs, execução de comandos internos (`exec`), inspeção de metadados (`inspect`), telemetria (`stats`/`top`), códigos de saída (`0`, `1`, `137`, `143`).
  - Arquitetura interna simplificada com diagrama ASCII (ex.: `CLI -> Daemon -> Runtime -> Kernel`, Namespaces e cgroups).

### Camada 03 — Artefatos, Camadas, Versionamento e Cache
- Como a plataforma armazena, versiona e compartilha artefatos (imagens/camadas OverlayFS, tags vs digests `@sha256:`, registries, branches/hashes SHA, planos de execução).
- Auditoria de espaço em disco e limpeza segura sem destruir dados ativos.

### Camada 04 — Empacotamento / Definição Declarativa do Zero (`Dockerfile` / Manifestos)
- Transformar um **pequeno programa real** (em Python/Node/Go stdlib) em um artefato executável pela plataforma.
- Boas práticas desde o início: cache de dependências, arquivos ignorados (`.dockerignore` / `.gitignore`), usuário sem privilégios (`USER`), e processo principal correto (PID 1).
- **Desafio prático obrigatório:** entregar um mini-programa pronto **sem** o manifesto/Dockerfile para o aluno construir do zero e validar.

### Camada 05 — Persistência de Dados, Estado e Backup
- Separação entre computação efêmera e estado durável (Volumes nomeados vs Bind Mounts vs `tmpfs`, snapshots, migrations, backup e restore testado).
- Resolução de conflitos de permissão e travas `readonly`.

### Camada 06 — Redes, Comunicação Interna e Isolamento
- Service discovery (DNS interno), segmentação de redes (pública vs `--internal`), publicação segura de portas (`127.0.0.1:` vs `0.0.0.0`) e firewall.
- **Prática obrigatória:** dois mini-programas reais conversando entre si pela rede isolada.

### Camada 07 — Orquestração Multi-Componente (Compose / Manifestos Compostos)
- Subir múltiplos serviços coordenados por um único arquivo declarativo (`compose.yml`, Helm/Kustomize, Terraform modules).
- Checagens reais de prontidão (`healthcheck` + `service_healthy`), perfis opcionais (`profiles`), variáveis de ambiente e overrides por ambiente.

### Camada 08 — Extremo Avançado: Otimização, Segurança (Hardening) e Tuning
- Redução drástica de superfície de ataque (Multi-stage, Distroless, `--read-only`, `--cap-drop=ALL`, `no-new-privileges`, gestão de segredos fora do histórico).
- Limites de recursos (CPU, RAM, PIDs), rotação de logs, auditoria de vulnerabilidades (CVEs/SBOM) e builds multi-arquitetura.
- **Desafio de auditoria obrigatório:** entregar uma configuração propositalmente vulnerável/ineficiente para o aluno auditar e corrigir.

### Camada 09 — Projeto Final Integrador Production-Ready + Transição de Escala
- Sistema completo de ponta a ponta (Frontend + Reverse Proxy + API 12-Factor + Persistência + Rede `--internal` + Override de Produção).
- Runbook operacional (deploy, smoke test, backup, rollback) e **tabela de transição** para a próxima escala (ex.: Docker Compose → Kubernetes).

---

## Regras Específicas de Entrega para Tecnologias / Plataformas

1. **Comandos em `.md` (`exemplos/comandos-comentados.md`):**
   - Não esconda comandos didáticos dentro de scripts `.sh` gigantes cheios de `if/else` de shell.
   - Use Markdown limpo com blocos copiáveis (mostrando variante **Bash** e **PowerShell** quando houver diferença), setas em ASCII, **saída esperada comentada** e **seção "Se der erro"**.
2. **Mini-Programas Reais para Conteinerizar/Operar:**
   - Tanto em `exemplos/` quanto em `desafios/`, inclua pequenos programas autocontidos (preferencialmente sem dependências pesadas externas) para o aluno testar a plataforma em cenários concretos.
3. **Gabarito Separado (`desafios/gabarito-comentado.md`):**
   - Mantenha `desafios/README.md` limpo com critérios de aceite objetivos e um `gabarito-comentado.md` separado com aviso no topo.
4. **Sistema Avaliador Local (`sistema-teste/avaliador.py`):**
   - Crie um script leve (Python stdlib) com:
     - `quiz <modulo|all>`: banco de questões por módulo com explicação imediata;
     - `validar <modulo|all>`: auditoria estática de `Dockerfile`, `.dockerignore`, `compose.yml` ou manifestos criados pelo aluno nos desafios (e testes reais `--live` se a ferramenta estiver instalada);
     - `anatomia <comando>`: cola rápida no terminal com os diagramas de setas em ASCII.

---

## Tabela Rápida de Equivalência entre Plataformas

| Camada | Docker | Kubernetes | Git & GitHub | PostgreSQL / SQL |
|---|---|---|---|---|
| **00 Extremo Básico** | CLI vs Daemon, `run --rm`, WSL2 | `kubectl`, Cluster, Pod, `minikube`/`kind` | Repo local, `init`, `status`, `add`, `commit` | SGBD vs SQL, `psql`, `CREATE DATABASE` |
| **01–02 Ciclo / Diagnóstico** | `ps`, `stop` vs `kill`, `logs`, `exec`, Namespaces | `get pods`, `logs`, `exec`, `describe`, Events | `log`, `diff`, `restore`, `reset` | `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `EXPLAIN` |
| **04 Definição** | `Dockerfile` + `.dockerignore` + `USER` + PID 1 | `Deployment` + `ConfigMap` + `Probe` | `.gitignore`, hooks, Conventional Commits | `CREATE TABLE`, Constraints, Foreign Keys |
| **05–06 Estado & Rede** | Volumes `--mount`, Redes `--internal`, DNS | `PVC`/`PV`, `Service`, `Ingress`, `NetworkPolicy` | `branch`, `merge`, `rebase`, `remote`, PRs | Transações ACID, Locks, Índices B-Tree |
| **08–09 Produção** | Multi-stage, Hardening, Compose Prod | RBAC, Pod Security, HPA, GitOps | Branch protection, CI/CD, Signed commits | Vacuum, Particionamento, Backup/PITR |
