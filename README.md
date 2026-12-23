#####

<div align="center">
<br><br>

<img src="https://user-images.githubusercontent.com/40738499/168456236-ce8aac11-ddb7-4dbb-a540-00c39e10927b.png" width="220" alt="Instituto Federal do Maranhão">

<br><br><br>

**INSTITUTO FEDERAL DE EDUCAÇÃO, CIÊNCIA E TECNOLOGIA DO MARANHÃO**

**DEPARTAMENTO DE COMPUTAÇÃO**

**BACHARELADO EM SISTEMAS DE INFORMAÇÃO**

<br><br><br><br>

#### DOCUMENTO DE ARQUITETURA E PESQUISA TECNOLÓGICA

# SGTI AI PLATFORM

### INTELLIGENT IT MANAGEMENT SYSTEMS

**From IT Operations to Intelligent IT Management.**

Data Engineering • Generative AI • RAG • Reliable Data Pipelines • Python

<br><br><br><br>

<img src="assets/daniel-lima.jpg" width="120" alt="Prof. Dr. Daniel Lima Gomes Jr.">
<br>
<a href="https://br.linkedin.com/in/danieljr"><strong>Prof. Dr. Daniel Lima Gomes Jr.</strong></a>
<br>
<sub>Professor orientador</sub>

<br><br>

<img src="https://avatars.githubusercontent.com/u/166453436?v=4" width="120" alt="Yullano Santos">
<br>
<a href="https://www.linkedin.com/in/yullano90/"><strong>Yullano Santos</strong></a>
<br>
<sub>Acadêmico</sub>

<br><br><br>

##### VERSÃO 0.0.2 • DEZEMBRO 2026

**SÃO LUÍS, MARANHÃO – BRASIL**

</div>

* * *

### FICHA TÉCNICA

## Identificação do Projeto

**Nome:** SGTI AI Platform (Sistema de Gestão de Tecnologia da Informação)

**Denominação:** Intelligent IT Management Systems

**Natureza:** Projeto independente de pesquisa, desenvolvimento e experimentação tecnológica, base prática da monografia de graduação.

**Área principal:** Sistemas de Informação.

**Domínios tecnológicos:**

- Data Engineering
- Generative AI e RAG
- Confiabilidade e Alta Disponibilidade de Dados
- Streaming e Mensageria
- Agentic Systems (fase posterior)

**Linguagem principal:** Python.

## Equipe e Referência Acadêmica

**Responsável pelo desenvolvimento:**

Yullano Santos • AI Data Engineering

**Professor orientador:**

Prof. Dr. Daniel Lima Gomes Jr. • Departamento de Computação / IFMA

## Controle de Versões

| Release/Versão | Local | Data |
|---|---|---|
| v0.0.1 | São Luís - MA | Novembro de 2026 |
| v0.0.2 | São Luís - MA | Dezembro de 2026 |

## Público-Alvo

Este documento apresenta a proposta tecnológica, os objetivos, os fundamentos arquiteturais e as linhas de pesquisa do SGTI AI Platform.

A iniciativa contempla estudos e experimentações em Engenharia de Dados e Inteligência Artificial, com a gestão de TI corporativa (incluindo data centers, software, hardware e documentação técnica) como contexto de aplicação.

* * *

### SUMÁRIO

1. INTRODUÇÃO
2. OBJETIVOS DO PROJETO
3. PILARES TECNOLÓGICOS
4. ARQUITETURA CONCEITUAL
5. CONTEXTO E CONHECIMENTO DE TI CORPORATIVA
6. ADAPTABILIDADE E ESCALABILIDADE
7. ENGENHARIA DE DADOS, QUALIDADE E CONFIABILIDADE
8. TECNOLOGIAS E ECOSSISTEMAS
9. ROADMAP
10. RESULTADOS ESPERADOS
11. NATUREZA E INDEPENDÊNCIA DO PROJETO
12. CONSIDERAÇÕES FINAIS

* * *

### INTRODUÇÃO

## Apresentação

O **SGTI AI Platform** é uma iniciativa independente de pesquisa, desenvolvimento e experimentação tecnológica voltada à convergência entre **Engenharia de Dados** e **Inteligência Artificial** aplicada à gestão de Tecnologia da Informação corporativa.

A proposta é construir uma plataforma modular e escalável que recupere conhecimento com **RAG** sobre uma infraestrutura de dados **confiável, de qualidade e altamente disponível**.

## Motivação

Ambientes de TI corporativa têm grande complexidade: data centers, servidores, redes, softwares, contratos, licenças, chamados, incidentes, manuais de fabricantes, runbooks e muitos sistemas que precisam conversar entre si. Com a expansão da computação em nuvem e da IA, e com o crescimento esperado de data centers no Brasil após o Redata[^redata], sancionado em 2026, esse volume de ativos e de documentação técnica tende a aumentar.

A vivência do autor na gestão de equipes de infraestrutura de TI na Prefeitura de São Luís e no desenvolvimento de sistemas na Vale mostrou, na prática, como o conhecimento sobre equipamentos, processos e documentos tende a ficar espalhado e difícil de encontrar. O projeto estuda como organizá-lo e torná-lo acessível por meio de pipelines de dados bem construídos e IA generativa, considerando não uma organização específica, mas diferentes modelos de operação e infraestrutura de TI, em organizações públicas e privadas, com recursos robustos ou limitados.

[^redata]: Regime Especial de Tributação para Serviços de Datacenter (Redata), instituído pela Lei nº 15.504, de 15 de setembro de 2026, que prevê incentivos fiscais para a instalação, modernização e ampliação de data centers no Brasil. Fontes: BRASIL. Ministério da Fazenda. *Regime Especial de Tributação para Serviços de Datacenter é sancionado*. Brasília, 16 set. 2026. Disponível em: <https://www.gov.br/fazenda/pt-br/assuntos/noticias/2026/setembro/regime-especial-de-tributacao-para-servicos-de-datacenter-e-sancionado>. BRASIL. Câmara dos Deputados. *Nova lei cria incentivo fiscal para instalação de datacenters no Brasil*. Disponível em: <https://www.camara.leg.br/noticias/1304932-nova-lei-cria-incentivo-fiscal-para-instalacao-de-datacenters-no-brasil>. Acesso em: 22 dez. 2026.

* * *

### CAPÍTULO I - OBJETIVOS DO PROJETO

## Objetivo Geral

Projetar, implementar e avaliar uma plataforma experimental de inteligência para gestão de TI, baseada em engenharia de dados e inteligência artificial, com capacidade de adaptação a diferentes contextos e organizações.

## Objetivos Específicos

- Construir pipelines de ingestão e transformação de dados estruturados e não estruturados.
- Aplicar a Arquitetura Medalhão (Bronze, Silver, Gold) em um Data Lakehouse.
- Implementar validação de qualidade, governança e catalogação de dados.
- Experimentar mensageria e streaming (RabbitMQ e Apache Kafka) como espinha dorsal da ingestão.
- Garantir confiabilidade e alta disponibilidade (replicação, failover, RPO/RTO).
- Construir uma base de conhecimento especializada em TI corporativa (data centers, software, hardware e documentação técnica).
- Implementar e avaliar soluções RAG, com embeddings e bancos de dados vetoriais.
- Expor a plataforma por APIs em Python.
- Implementar observabilidade de pipelines e de aplicações de IA.
- Documentar decisões arquiteturais, experimentos e resultados.

**Fase posterior:** exploração de sistemas agênticos sobre a base já consolidada.

* * *

### CAPÍTULO II - PILARES TECNOLÓGICOS

## 2.1. DATA ENGINEERING

Responsável por ingestão, transformação, armazenamento e disponibilização dos dados.

**Principais áreas de estudo:**

- ETL e ELT.
- Ingestão batch e streaming.
- Data Lake, Data Warehouse e Data Lakehouse.
- Arquitetura Medalhão e formatos de tabela (Delta Lake, Iceberg), Parquet.
- Qualidade, validação, governança e catalogação.
- Orquestração de pipelines e processamento distribuído.
- Mensageria e filas: RabbitMQ, Apache Kafka, idempotência, retries e dead letter queues.
- Monitoramento e observabilidade.

## 2.2. CONFIABILIDADE E ALTA DISPONIBILIDADE

Tratada como parte do sistema, e não como detalhe de infraestrutura.

**Principais áreas de estudo:**

- Eliminação de pontos únicos de falha.
- RPO, RTO, MTTR e MTBF.
- Replicação, failover e failback.
- Testes de falha e recuperação.
- Segurança e governança: controle de acesso, mascaramento de dados sensíveis e auditoria.

## 2.3. GENERATIVE AI E RAG

IA generativa como camada de recuperação de conhecimento e geração de respostas contextualizadas, sempre com fonte.

**Principais áreas de estudo:**

- Pipelines de dados não estruturados para LLMs (carga, limpeza, chunking).
- Embeddings e bancos de dados vetoriais.
- Busca híbrida, reranking e cache semântico.
- Variações de RAG (RAG clássico, GraphRAG, Agentic RAG).
- Avaliação de respostas.
- Guardrails, segurança e governança de aplicações de IA.

## 2.4. SERVING E INTEGRAÇÃO

- APIs em Python (FastAPI), validação de dados e programação assíncrona.
- Model serving, streaming de respostas e controle de custo e latência.
- Processamento em background com filas.

## 2.5. AGENTIC SYSTEMS (fase posterior)

Agentes, tool calling, memória, human-in-the-loop e rastreabilidade de execução. Entram depois que a camada de dados e o RAG estiverem sólidos.

* * *

### CAPÍTULO III - ARQUITETURA CONCEITUAL

## 3.1. Visão Geral

A arquitetura integra fontes de dados, ingestão, plataforma de dados e camadas de IA. Cada componente evolui de forma independente (design "Lego"): componentes em repositórios próprios, com um repositório global de releases e `docker-compose`.

## 3.2. Camadas de Prioridade

| Camada | Papel | Conteúdo |
|--------|-------|----------|
| **L0** | Fundação | Docker Compose, armazenamento de objetos, configuração, segredos |
| **L1** | Dados | Mensageria, ingestão, Medalhão (Bronze/Silver/Gold), qualidade, catálogo |
| **L2** | Recuperação | Embeddings, banco vetorial, pipeline RAG, avaliação |
| **L3** | Consumo | API, interface, observabilidade, (futuro) agentes |

## 3.3. Diagrama da Arquitetura

```mermaid
flowchart TD
    A["IT DATA SOURCES"]
    B["MESSAGING (RabbitMQ / Kafka)"]
    C["INGESTION + QUALITY GATES"]
    D["DATA LAKEHOUSE (Bronze / Silver / Gold)"]
    E["EMBEDDINGS + VECTOR DB"]
    F["RAG PIPELINE"]
    G["API + INTERFACES"]
    H["AGENTS (future phase)"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G -.-> H

    S["SECURITY"]
    GV["GOVERNANCE"]
    O["OBSERVABILITY"]
    R["RELIABILITY / HA"]

    S -.-> D
    S -.-> F
    GV -.-> C
    GV -.-> D
    O -.-> B
    O -.-> C
    O -.-> F
    R -.-> B
    R -.-> D
    R -.-> E
```

## 3.4. Fontes de Dados

- Documentação técnica pública (manuais de fabricantes, documentação de software de código aberto, RFCs e padrões abertos).
- Publicações científicas e estudos de caso de TI e data centers.
- Dados sintéticos de ativos de TI, chamados, incidentes, manutenção e capacidade.
- Bases de conhecimento externas.

## 3.5. Mensageria

Fila de trabalho (RabbitMQ) para tarefas de ingestão, com retry e dead letter queue, e log de eventos (Kafka) para reprocessamento e auditoria. Os dois serão estudados e comparados atrás de uma mesma interface.

## 3.6. Data Platform

Data Lakehouse com Arquitetura Medalhão, qualidade validada entre camadas, catálogo de dados e controle de acesso.

## 3.7. Camada de IA

Embeddings, banco vetorial, recuperação (com busca híbrida e reranking) e geração com citação de fonte.

## 3.8. Consumo

API em Python, interface de consulta e dashboard de observabilidade.

## 3.9. Preocupações Transversais

Segurança, governança, observabilidade e confiabilidade acompanham todas as camadas.

* * *

### CAPÍTULO IV - CONTEXTO E CONHECIMENTO DE TI CORPORATIVA

## 4.1. Domínio de Aplicação

A TI corporativa é o contexto de aplicação e experimentação:

- Gestão de ativos de TI (hardware, software, licenças, telecomunicações).
- Data centers: infraestrutura, capacidade, energia, refrigeração e disponibilidade.
- Gestão de incidentes, problemas, mudanças e chamados.
- Manutenção e ciclo de vida de equipamentos.
- Monitoramento e observabilidade de serviços.
- Indicadores de desempenho e de nível de serviço (SLA).
- Gestão de documentação técnica, runbooks e manuais.

## 4.2. Construção da Base de Conhecimento

A base de conhecimento reúne fontes públicas, acadêmicas e devidamente autorizadas:

- Artigos científicos e publicações técnicas.
- Documentação pública de hardware, software e infraestrutura.
- Estudos de caso sobre operação, manutenção e gestão de TI e de data centers.
- Boas práticas e frameworks do setor, usados como referência conceitual, sem reprodução de material protegido.

Esse material é processado pelos pipelines de engenharia de dados e serve de fonte para o RAG.

* * *

### CAPÍTULO V - ADAPTABILIDADE E ESCALABILIDADE

## 5.1. Arquitetura Orientada à Adaptabilidade

A plataforma não deve ficar presa a uma única organização, tecnologia ou modelo operacional. Princípios adotados:

- Arquitetura modular e baixo acoplamento.
- Parametrização de regras e processos.
- Interoperabilidade entre sistemas.
- Separação entre regras de negócio e infraestrutura.
- Escalabilidade de processamento e armazenamento.

**O princípio central é projetar considerando diferentes realidades de TI desde a concepção da arquitetura.**

## 5.2. Escopo

O projeto trabalha com dados públicos, sintéticos ou autorizados. Não há integração operacional prevista com ambientes de produção de qualquer organização.

* * *

### CAPÍTULO VI - ENGENHARIA DE DADOS, QUALIDADE E CONFIABILIDADE

## 6.1. Qualidade de Dados

- Validação entre camadas do Medalhão.
- Pipelines idempotentes.
- Versionamento de dados e time travel.
- Evolução segura de schema.

## 6.2. Segurança e Governança

- Controle de acesso por função (RBAC) e menor privilégio.
- Mascaramento de dados sensíveis.
- Auditoria de acessos.
- Gerenciamento de credenciais.

## 6.3. Observabilidade

- Logging estruturado e auditoria em JSONL.
- Métricas de ingestão e de recuperação.
- Rastreabilidade de operações.
- Dashboard de observabilidade.

## 6.4. Confiabilidade

- Replicação e failover (armazenamento, banco vetorial, mensageria).
- Testes de falha: com nós fora do ar, a leitura e a escrita continuam?
- Circuit breaker e fallback de LLM.
- Medição de RPO, RTO e MTTR.

* * *

### CAPÍTULO VII - TECNOLOGIAS E ECOSSISTEMAS

Os ecossistemas abaixo são candidatos para estudo e experimentação. A escolha final é feita durante o desenvolvimento.

| Domínio | Tecnologias e ecossistemas |
|---|---|
| Linguagem principal | Python |
| Execução local | Docker Compose |
| Mensageria / streaming | RabbitMQ e Apache Kafka |
| Processamento | Apache Spark |
| Armazenamento | MinIO (S3-compatível), Parquet, Delta Lake ou Iceberg |
| Orquestração | A definir |
| Embeddings e banco vetorial | A definir |
| RAG | Busca híbrida, reranking, cache semântico |
| APIs | FastAPI |
| Observabilidade | Logs, métricas e tracing |
| Versionamento | Git e GitHub |

* * *

### CAPÍTULO VIII - ROADMAP

- [ ] Definir corpus e critérios de avaliação
- [ ] **L0:** Docker Compose base com armazenamento de objetos
- [ ] **L1:** ingestão com fila (RabbitMQ) e Medalhão com quality gates
- [ ] **L2:** RAG mínimo funcionando de ponta a ponta (baseline)
- [ ] Avaliação do baseline
- [ ] Melhorias (chunking, busca híbrida, reranking) e nova avaliação
- [ ] Kafka plugado na mesma interface e comparação com RabbitMQ
- [ ] Testes de falha e alta disponibilidade
- [ ] **L3:** API e observabilidade
- [ ] GETTING STARTED
- [ ] Release v0.1
- [ ] (Fase posterior) agentes

* * *

### CAPÍTULO IX - RESULTADOS ESPERADOS

1. Arquitetura de referência para plataformas de dados e IA no contexto da gestão de TI corporativa.
2. Pipelines de Engenharia de Dados com quality gates.
3. Data Lakehouse organizado em Medalhão.
4. Comparação medida entre RabbitMQ e Kafka na ingestão.
5. Base de conhecimento especializada em TI corporativa.
6. Solução RAG avaliada (baseline versus melhorias).
7. Testes de alta disponibilidade e recuperação documentados.
8. Documentação técnica e arquitetural reproduzível.

* * *

### CAPÍTULO X - NATUREZA E INDEPENDÊNCIA DO PROJETO

O SGTI AI Platform é uma iniciativa independente, de caráter educacional, experimental e tecnológico.

O projeto não representa uma plataforma oficial de qualquer empresa, instituição ou organização, nem constitui uma continuação institucional de sistemas corporativos anteriormente desenvolvidos.

Seu desenvolvimento deverá utilizar exclusivamente código original, dados públicos, sintéticos ou devidamente autorizados e tecnologias utilizadas conforme suas respectivas licenças.

Não serão incorporados códigos proprietários, documentos internos, credenciais, informações confidenciais ou ativos intelectuais de ambientes corporativos anteriores sem autorização expressa dos respectivos titulares.

## 10.1. Referência Acadêmica

O Prof. Dr. Daniel Lima Gomes Jr. acompanha este trabalho como professor orientador (orientação técnica da monografia).

A citação de seu nome e imagem tem caráter informativo e de contextualização acadêmica. Ela não implica coautoria nem responsabilidade institucional pelo conteúdo, pelas decisões técnicas ou por eventuais erros do projeto, e não caracteriza vínculo oficial entre o projeto e o Instituto Federal do Maranhão.

A utilização de nomes e imagens deverá respeitar as autorizações e os direitos aplicáveis.

* * *

### CONSIDERAÇÕES FINAIS

O SGTI AI Platform propõe explorar a convergência entre Engenharia de Dados e Inteligência Artificial para investigar soluções aplicadas à gestão de TI corporativa, incluindo data centers, software, hardware e documentação técnica, com foco em dados confiáveis, recuperação de conhecimento com RAG e arquitetura modular.

**From IT Operations to Intelligent IT Management.**

* * *

<div align="center">

**SGTI AI PLATFORM**

**INTELLIGENT IT MANAGEMENT SYSTEMS**

Data Engineering • Generative AI • RAG • Python

**2026**

</div>
