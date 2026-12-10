# StreamTube: projeto prático de desenvolvimento com IA

O StreamTube é uma plataforma de compartilhamento de vídeos. Neste projeto prático, ele serve para comparar duas formas de desenvolver com IA: começar direto pelos prompts ou preparar o contexto, os padrões e as ferramentas antes de gerar código.

## 1. Arquitetura do StreamTube

Visitantes podem assistir a vídeos sem fazer login. Usuários autenticados também podem publicar vídeos, comentar e se inscrever em canais.

O diagrama C4 mostra os contêineres da aplicação e suas integrações. No fluxo de publicação, a API salva o arquivo no armazenamento de objetos e envia uma tarefa à fila. O worker processa o vídeo em segundo plano com FFmpeg, salva o resultado e atualiza o banco de dados. A tecnologia da fila ainda está a definir.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "22px"}}}%%
C4Container
    title Container diagram for StreamTube

    Person(anonUser, "Anonymous User", "Watches videos without login")
    Person(authUser, "Authenticated User", "Watches, uploads, comments and subscribes")

    Container_Boundary(c1, "StreamTube") {
        Container(frontend, "Frontend", "Next.js", "Platform interface")
        Container(api, "API", "Nest.js", "Business rules and authentication")
        Container(worker, "Video Worker", "FFmpeg", "Processes videos in background")
        ContainerDb(db, "Database", "PostgreSQL", "Users, channels, videos, comments, likes")
        ContainerDb(storage, "Object Storage", "S3 or MinIO", "Video files and thumbnails")
        ContainerQueue(queue, "Message Queue", "TBD", "Enqueues video processing jobs")
    }

    System_Ext(email, "Email Service", "Account confirmation and password recovery")

    Rel(anonUser, frontend, "Uses", "HTTPS")
    Rel(authUser, frontend, "Uses", "HTTPS")
    Rel(frontend, api, "Calls", "REST")
    Rel(frontend, storage, "Streams", "HTTPS")

    Rel(api, db, "Reads/Writes")
    Rel(api, storage, "Uploads")
    Rel(api, queue, "Publishes job")
    Rel(api, email, "Sends email", "SMTP")

    Rel(queue, worker, "Delivers job")
    Rel(worker, storage, "Reads/Saves")
    Rel(worker, db, "Updates")

    UpdateElementStyle(anonUser, $bgColor="#37474F", $fontColor="#ECEFF1", $borderColor="#78909C")
    UpdateElementStyle(authUser, $bgColor="#37474F", $fontColor="#ECEFF1", $borderColor="#78909C")
    UpdateElementStyle(frontend, $bgColor="#00BCD4", $fontColor="#FFFFFF", $borderColor="#0097A7")
    UpdateElementStyle(api, $bgColor="#FF7043", $fontColor="#FFFFFF", $borderColor="#E64A19")
    UpdateElementStyle(worker, $bgColor="#AB47BC", $fontColor="#FFFFFF", $borderColor="#8E24AA")
    UpdateElementStyle(db, $bgColor="#42A5F5", $fontColor="#FFFFFF", $borderColor="#1E88E5")
    UpdateElementStyle(storage, $bgColor="#66BB6A", $fontColor="#FFFFFF", $borderColor="#43A047")
    UpdateElementStyle(queue, $bgColor="#FFA726", $fontColor="#FFFFFF", $borderColor="#FB8C00")
    UpdateElementStyle(email, $bgColor="#78909C", $fontColor="#FFFFFF", $borderColor="#546E7A")

    UpdateRelStyle(anonUser, frontend, $textColor="#B0BEC5", $lineColor="#B0BEC5")
    UpdateRelStyle(authUser, frontend, $textColor="#B0BEC5", $lineColor="#B0BEC5")
    UpdateRelStyle(frontend, api, $textColor="#B0BEC5", $lineColor="#B0BEC5", $offsetY="-10")
    UpdateRelStyle(frontend, storage, $textColor="#B0BEC5", $lineColor="#B0BEC5", $offsetX="-60", $offsetY="10")
    UpdateRelStyle(api, db, $textColor="#B0BEC5", $lineColor="#B0BEC5", $offsetX="-40")
    UpdateRelStyle(api, storage, $textColor="#B0BEC5", $lineColor="#B0BEC5", $offsetY="10")
    UpdateRelStyle(api, queue, $textColor="#B0BEC5", $lineColor="#B0BEC5", $offsetX="40")
    UpdateRelStyle(api, email, $textColor="#B0BEC5", $lineColor="#B0BEC5")
    UpdateRelStyle(queue, worker, $textColor="#B0BEC5", $lineColor="#B0BEC5", $offsetX="40")
    UpdateRelStyle(worker, storage, $textColor="#B0BEC5", $lineColor="#B0BEC5", $offsetX="40", $offsetY="10")
    UpdateRelStyle(worker, db, $textColor="#B0BEC5", $lineColor="#B0BEC5", $offsetX="40")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

## 2. Workflow de desenvolvimento com IA

Começar direto pelos prompts pode gerar código rapidamente, mas, sem contexto do projeto, o resultado pode fugir dos padrões e exigir retrabalho. A abordagem da aula é preparar a base de contexto e regras, explicitar a arquitetura e o plano da tarefa e só então escrever prompts estruturados.

![Comparação entre começar pelos prompts e preparar contexto, padrões e planejamento antes de gerar código](./resources/workflow-desenvolvimento-ai.svg)

Na prática, o trabalho tem duas frentes: **back-end (NestJS)** e **front-end (Next.js)**. Cada uma tem sua própria fundação de IA. Na modalidade full stack, as duas frentes avançam em paralelo.

## 3. Fundação de IA no Claude Code

A **fundação de IA** reúne modelos, contexto, prompts, agentes e automações que apoiam o desenvolvimento. Ela complementa a arquitetura e as decisões de engenharia da aplicação, sem substituí-las.

![Relação entre fundação de IA, aplicação e decisões de engenharia do projeto](./resources/fundacao-da-ia.svg)

### Artefatos e quando usar

| Artefato | Papel no workflow |
| --- | --- |
| `CLAUDE.md` | Fornece contexto e instruções do projeto ou do subprojeto. |
| Regras em `.claude/rules` | Registram convenções de código e podem ter escopo específico. |
| Skills sob demanda | Oferecem guias reutilizáveis que o agente carrega quando são relevantes para a tarefa. |
| Skills invocadas por comando | Permitem que a pessoa desenvolvedora inicie um procedimento explicitamente. |
| Servidores MCP | Conectam a aplicação de IA a ferramentas e fontes externas. |

![Como instruções, regras, skills e integrações MCP chegam ao agente](./resources/artefatos-claude-code.svg)

### Aplicação no StreamTube

O exemplo do back-end combina um `CLAUDE.md` geral com instruções específicas do subprojeto NestJS. Skills cobrem temas como testes, boas práticas de NestJS e TypeORM. Comandos como `/plan-phase` e `/research` ilustram tarefas disparadas pela pessoa desenvolvedora. O diagrama também apresenta o PostgreSQL e a documentação de bibliotecas como exemplos de contexto externo.

![Fundação de IA proposta para o back-end do StreamTube, com contexto, skills, comandos e integrações externas](./resources/fundacao-ia-implementacao.svg)

## 4. Checklist para avaliar skills

Use este checklist para avaliar skills próprias ou de terceiros antes de adotá-las:

- [ ] Li o `SKILL.md` e todos os arquivos auxiliares. Sei quem mantém a skill e se ela ainda recebe manutenção.
- [ ] A `description` explica quando usar a skill e evita acionamentos em tarefas fora do escopo.
- [ ] Se a skill é extensa, o `SKILL.md` mantém as instruções essenciais e aponta para referências lidas sob demanda. O impacto na janela de contexto é aceitável.
- [ ] Revisei instruções, scripts e chamadas externas em busca de comportamentos inesperados, incluindo tentativas de injeção de prompt.
- [ ] A skill é compatível com a stack e as convenções do projeto e não conflita com outras skills ativas.
- [ ] Testei cenários reais em que a skill deve e não deve ser acionada. Quando relevante, repeti os testes em mais de um modelo.

## 5. Integrações com Model Context Protocol (MCP)

MCP é um protocolo aberto que padroniza como aplicações de IA acessam ferramentas e dados externos, como APIs e bancos de dados. O protocolo define como descobrir e acessar essas capacidades; permissões e validações ainda precisam ser aplicadas.

### Quem faz o quê

- **Aplicação hospedeira (host):** o Claude Code coordena a interação com o modelo e gerencia os clientes MCP.
- **Cliente MCP:** conecta-se a um servidor e descobre ou solicita os recursos que ele oferece.
- **Servidor MCP:** expõe capacidades por uma interface padronizada e interage com os sistemas externos quando necessário.
- **LLM:** interpreta o pedido, pode sugerir uma chamada de ferramenta e usa o resultado para formular a resposta. Não chama o servidor diretamente.

![](./resources/mcp-diagrama-de-sequencia.svg)

### O que um servidor pode oferecer

| Capacidade | Função | Exemplo em uma integração com GitHub |
| --- | --- | --- |
| Tools | Executar uma operação com entradas definidas. | Consultar ou criar uma issue. |
| Resources | Disponibilizar informações para leitura. | Ler um documento do repositório. |
| Prompts | Fornecer modelos de instruções reutilizáveis. | Usar um modelo para preparar a descrição de um pull request. |

**Regra prática:** tools executam ações; resources fornecem informações; prompts trazem instruções reutilizáveis.

### Descoberta e janela de contexto

O cliente descobre o que o servidor oferece. Isso não significa que todas as capacidades precisam ser apresentadas ao modelo em toda tarefa. Selecionar ferramentas e dados relevantes reduz o volume de contexto e ajuda a manter o foco.

### Como isso se aplica ao StreamTube

Em um cenário ilustrativo, o Claude Code pode usar uma ferramenta de consulta para verificar o esquema do PostgreSQL antes de planejar uma mudança no back-end:

1. A pessoa desenvolvedora pede ao Claude Code que verifique quais campos estão disponíveis para planejar a mudança.
2. O modelo sugere a consulta. O Claude Code verifica se a chamada é permitida e, se for, a encaminha pelo cliente MCP.
3. O servidor consulta o banco e devolve o resultado. O Claude Code repassa os dados ao modelo para embasar o plano.

O exemplo ilustra o fluxo, não uma configuração pronta: estas notas ainda não especificam o servidor, a configuração nem as permissões do projeto. Outras aplicações possíveis incluem consultar issues e pull requests no GitHub, acessar APIs corporativas e usar integrações com DevTools ou Playwright para inspecionar interfaces e apoiar testes.

## Workflow dos servidores MCP no projeto

### Conceito central

O Claude Code usa servidores MCP para consultar capacidades externas especializadas durante o planejamento e a implementação. Em vez de depender apenas do conhecimento paramétrico da LLM, o fluxo incorpora documentação e dados reais do projeto.

![](./resources/mcp-workflow-servidores-vscode.svg)

### Servidores e responsabilidades

| Servidor | Responsabilidade | Problema que resolve |
| --- | --- | --- |
| Context7 MCP | Consultar documentação de bibliotecas e frameworks. | Conhecimento desatualizado e incompatibilidade entre versões. |
| PostgreSQL MCP | Inspecionar o schema e executar consultas de leitura no banco. | Falta de contexto sobre a estrutura e os dados reais do sistema. |

#### Context7: documentação atualizada

1. `resolve-library-id`: identifica a biblioteca.
2. `query-docs`: consulta a documentação relevante.
3. A LLM utiliza o conteúdo retornado para orientar a implementação.

Exemplo: consultar as APIs de NestJS, TypeORM, Next.js ou Jest antes de gerar código compatível com a versão adotada pelo projeto.

Skills e rules orientam o comportamento e as convenções do projeto; o Context7 complementa esse contexto com documentação externa.

#### PostgreSQL MCP: contexto do banco de dados

O servidor read-only apresentado na aula permite inspecionar o schema e executar consultas SQL de leitura no PostgreSQL executado em Docker.

Exemplo: perguntar quais tabelas e colunas existem ou consultar registros de usuários antes de implementar uma funcionalidade.

Distinção técnica: na integração MCP convencional, a LLM pode formular o SQL e o servidor executa a operação disponibilizada pela tool. O protocolo, por si só, não traduz linguagem natural em SQL. Read-only limita mutações, mas não elimina riscos de exposição de dados.

### Fluxo de implementação

Developer → Claude Code → Context7 MCP (documentação) e PostgreSQL MCP (schema/dados) → Claude Code gera código informado pelas fontes → Entities, Services, Migrations e DTOs.

Os servidores são complementares: o Context7 informa como implementar; o PostgreSQL MCP informa qual é o estado do banco. O Claude Code utiliza o contexto retornado para gerar código.

**Conceito-chave:** MCP amplia o contexto operacional da IA por meio de capacidades especializadas. Documentação e banco de dados são fontes distintas, não ferramentas concorrentes.

