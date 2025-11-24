# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-dwh-builder.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-dwh-builder.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-dwh-builder.state.mcp.create` - Criação de novo MCP
- `mcp-dwh-builder.state.mcp.update` - Atualização de MCP existente
- `mcp-dwh-builder.state.mcp.delete` - Exclusão de MCP
- `mcp-dwh-builder.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-dwh-builder.state.events.>` - Todos os eventos de estado
- `mcp-dwh-builder.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-dwh-builder.state.events.template` - Eventos relacionados a templates
- `mcp-dwh-builder.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-dwh-builder.state.cache.invalidate` - Invalidação de cache
- `mcp-dwh-builder.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-dwh-builder.mcp.generate` - Geração de projeto MCP
- `mcp-dwh-builder.mcp.validate` - Validação de projeto MCP
- `mcp-dwh-builder.mcp.deploy` - Deploy de projeto MCP
- `mcp-dwh-builder.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-dwh-builder.mcp.handlers.>` - Todos os handlers MCP
- `mcp-dwh-builder.mcp.handlers.tools` - Handlers de tools
- `mcp-dwh-builder.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-dwh-builder.ai.chat` - Requisições de chat
- `mcp-dwh-builder.ai.rag` - Operações de RAG
- `mcp-dwh-builder.ai.memory` - Operações de memória
- `mcp-dwh-builder.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-dwh-builder.ai.models.>` - Operações com modelos
- `mcp-dwh-builder.ai.models.load` - Carregamento de modelo
- `mcp-dwh-builder.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-dwh-builder.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-dwh-builder.infrastructure.storage.>` - Operações de storage
- `mcp-dwh-builder.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-dwh-builder.services.orchestration.>` - Operações de orquestração
- `mcp-dwh-builder.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-dwh-builder.monitoring.metrics.>` - Publicação de métricas
- `mcp-dwh-builder.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-dwh-builder.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-dwh-builder.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-dwh-builder.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-dwh-builder.<componente>.<evento>` ou `mcp-dwh-builder.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-dwh-builder-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-dwh-builder.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-dwh-builder.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-dwh-builder.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-dwh-builder.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

