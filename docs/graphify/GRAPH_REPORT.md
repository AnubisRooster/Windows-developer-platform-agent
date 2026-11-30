# Graph Report - Windows-developer-platform-agent  (2026-11-30)

## Corpus Check
- 159 files · ~196,736 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 11 file(s) not represented in the graph (top: (none) 4, .example 2, .log 1)

## Summary
- 1836 nodes · 3447 edges · 146 communities (86 shown, 60 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 233 edges (avg confidence: 0.91)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- backend/security/secrets.py
- conftest.py
- get_session()
- frontend/package.json
- webhooks/server.py
- test_knowledge_tools.py
- IronClawClient
- get_session()
- set_event_bus()
- ToolRegistry
- test_backend_orchestrator.py
- embeddings.py
- test_platform_e2e.py
- init_db()
- ToolRegistry
- EventBus
- backend/main.py
- test_event_gateway.py
- json
- EmbeddingStore
- WorkflowEngine
- test_api_endpoints.py
- TestEnvironment
- test_redis_event_bus.py
- _register_tools()
- backend/webhooks/server.py
- Event
- api.ts
- KnowledgeGraph
- .upsert_node()
- integrations/gmail.py
- main.py
- AgentEvent
- compilerOptions
- integrations/slack.py
- args
- pytest
- TestChatSend
- LLMClient
- integrations/jenkins.py
- AgentEvent
- backend/integrations/gmail.py
- backend/workflows/build_failed.yaml
- feeds/page.tsx
- markets/page.tsx
- integrations/jira_integration.py
- pathlib
- api_chat_send()
- backend/workflows/engine.py
- Base
- RepositoryIntelligenceIndexer
- EventBus
- TestWindowsPaths
- integrations/confluence.py
- backend/integrations/jira_integration.py
- WorkflowEngine
- react
- asyncio
- _make_event()
- ToolOutput
- backend/integrations/confluence.py
- backend/integrations/jenkins.py
- httpx
- test_workflow_engine.py
- create_app()
- app/page.tsx
- sys
- load_workflow()
- workflow_engine.py
- index()
- backend/workflows/jira_created.yaml
- os
- Event
- backend/workflows/loader.py
- endpoints
- workflows/pr_opened.yaml
- SlackCommandGateway
- config.yaml
- integrations
- ModelSelector.tsx
- TestModelConfigAPI
- TestToolRegistry
- workflows/build_failed.yaml
- workflows/jira_created.yaml
- package.json
- patch
- TestMarketsEndpoint
- full_app()
- agent
- embeddings
- jenkins
- jira
- server
- conversations/page.tsx
- events/page.tsx
- workflow-runs/page.tsx
- load_all_workflows()
- confluence
- database
- slack
- GitHubClient
- JiraClient
- TestDashboardReadsWebhookData
- test_knowledge_graph.py
- TestToolCallPattern
- _get_model_config_path()
- agent/tools.py
- redis
- _load_yaml()
- next.config.js

## God Nodes (most connected - your core abstractions)
1. `get_session()` - 64 edges
2. `create_app()` - 64 edges
3. `EventBus` - 42 edges
4. `init_db()` - 40 edges
5. `KnowledgeGraph` - 38 edges
6. `EventBus` - 35 edges
7. `get_session()` - 34 edges
8. `_register_tools()` - 28 edges
9. `ToolRegistry` - 27 edges
10. `Orchestrator` - 24 edges

## Surprising Connections (you probably didn't know these)
- `_make_persist_callback()` --uses--> `ToolOutput`  [INFERRED]
  main.py → agent/orchestrator.py
- `_db_persist()` --uses--> `ToolOutput`  [INFERRED]
  tests/integration/test_orchestrator_pipeline.py → agent/orchestrator.py
- `TestDatabaseSession` --uses--> `Base`  [INFERRED]
  tests/unit/test_database.py → backend/database/models.py
- `TestAllTablesCreated` --uses--> `Base`  [INFERRED]
  tests/unit/test_platform_models.py → backend/database/models.py
- `TestDatabaseConnectivity` --uses--> `Event`  [INFERRED]
  tests/deployment/test_database_connectivity.py → backend/database/models.py

## Import Cycles
- None detected.

## Communities (146 total, 60 thin omitted)

### Community 0 - "backend/security/secrets.py"
Cohesion: 0.06
Nodes (13): AppSecrets, get_secrets(), redact(), RedactingFilter, AppSecrets, get_secrets(), redact(), RedactingFilter (+5 more)

### Community 1 - "conftest.py"
Cohesion: 0.06
Nodes (11): ConversationMemory, Message, env_secrets(), event_bus(), memory(), _reset_db_globals(), _reset_secrets_cache(), tmp_workflow_dir() (+3 more)

### Community 2 - "get_session()"
Cohesion: 0.07
Nodes (28): ChatMessage, get_session(), create_app(), api_chat_delete(), api_chat_messages(), api_chat_new(), api_chat_send(), api_chat_sessions() (+20 more)

### Community 3 - "frontend/package.json"
Cohesion: 0.06
Nodes (37): dependencies, next@^14.1.0, react@^18.2.0, react-dom@^18.2.0, recharts@^3.8.0, devDependencies, autoprefixer@^10.4.17, postcss@^8.4.33 (+29 more)

### Community 4 - "webhooks/server.py"
Cohesion: 0.08
Nodes (23): api_chat_messages(), api_chat_sessions(), api_conversations(), api_events(), api_feeds_linkedin(), api_feeds_x(), api_integrations_config(), api_logs() (+15 more)

### Community 5 - "test_knowledge_tools.py"
Cohesion: 0.08
Nodes (10): KnowledgeTools, _register_knowledge_tools(), _sqlite_in_memory(), TestExplainSystem, TestFindRelatedDocs, TestFindRepo, TestKnowledgeToolDefinitions, TestSearch (+2 more)

### Community 6 - "IronClawClient"
Cohesion: 0.10
Nodes (7): IronClawClient, client(), TestHealth, TestInterpret, TestPlan, TestSelectTools, TestSummarize

### Community 7 - "get_session()"
Cohesion: 0.10
Nodes (11): CachedSummary, get_session(), persist_tool_output(), ToolOutputModel, WorkflowRun, cb(), TestDatabaseIntegration, _use_sqlite() (+3 more)

### Community 8 - "set_event_bus()"
Cohesion: 0.07
Nodes (10): TestServiceHealth, client(), TestIntegrationsConfigEndpoint, TestLinkedInFeedEndpoint, TestOutlookEndpoint, TestStatusIncludesNewIntegrations, TestXFeedEndpoint, TestZohoEndpoint (+2 more)

### Community 9 - "ToolRegistry"
Cohesion: 0.12
Nodes (6): Orchestrator, ToolRegistry, _db_persist(), TestOrchestratorDatabasePipeline, _use_sqlite(), TestOrchestrator

### Community 10 - "test_backend_orchestrator.py"
Cohesion: 0.10
Nodes (8): ToolEntry, ToolRegistry, ToolSchema, api_tools(), ironclaw_mock(), orchestrator(), registry(), _sqlite_in_memory()

### Community 11 - "embeddings.py"
Cohesion: 0.10
Nodes (8): _chunk_text(), _cosine_similarity(), get_embeddings(), _get_embeddings_ollama(), _get_embeddings_openai(), _sqlite_in_memory(), TestChunking, TestCosineSimilarity

### Community 12 - "test_platform_e2e.py"
Cohesion: 0.12
Nodes (5): ConversationMemory, Orchestrator, AgentConversation, ToolOutput, TestOrchestratorPipeline

### Community 13 - "init_db()"
Cohesion: 0.12
Nodes (11): AgentMemory, _get_database_url(), get_engine(), init_db(), KnowledgeEdge, KnowledgeNode, WorkflowRun, _sqlite_in_memory() (+3 more)

### Community 14 - "ToolRegistry"
Cohesion: 0.11
Nodes (6): TestBackendToolRegistry, TestToolEntry, TestToolSchema, ToolEntry, ToolRegistry, ToolSchema

### Community 15 - "EventBus"
Cohesion: 0.11
Nodes (3): EventBus, _consume(), TestWorkflowEngine

### Community 16 - "backend/main.py"
Cohesion: 0.13
Nodes (9): _build_ironclaw(), cli(), main(), run(), _start_cloudflared(), _start_ironclaw(), _stop_all_children(), _stop_child() (+1 more)

### Community 17 - "test_event_gateway.py"
Cohesion: 0.08
Nodes (9): client(), _sqlite_in_memory(), TestDashboardAPI, TestGitHubWebhook, TestGmailWebhook, TestHealthEndpoint, TestJenkinsWebhook, TestJiraWebhook (+1 more)

### Community 18 - "json"
Cohesion: 0.16
Nodes (6): ActionPlan, Planner, PlanStep, TestActionPlan, TestPlanner, TestPlanStep

### Community 19 - "EmbeddingStore"
Cohesion: 0.13
Nodes (8): Document, Embedding, EmbeddingStore, _upsert_document(), TestKnowledgePipeline, TestEmbeddingStore, TestDocumentModel, TestEmbeddingModel

### Community 20 - "WorkflowEngine"
Cohesion: 0.13
Nodes (8): TestEventWorkflowPipeline, mock_tool_resolver(), mock_tool_resolver(), handler(), mock_tool_resolver(), mock_tool_resolver(), mock_tool_resolver(), WorkflowEngine

### Community 21 - "test_api_endpoints.py"
Cohesion: 0.09
Nodes (8): client(), TestEventBusNotConfigured, TestGitHubWebhook, TestHealthEndpoint, TestJenkinsWebhook, TestJiraWebhook, TestSlackWebhook, _wire_event_bus()

### Community 23 - "test_redis_event_bus.py"
Cohesion: 0.13
Nodes (4): bus(), _no_redis(), TestEventBusFallback, handler()

### Community 24 - "_register_tools()"
Cohesion: 0.19
Nodes (9): _api(), comment_on_pr(), create_branch(), create_issue(), get_repo_activity(), _get_token(), search_repos(), summarize_pull_request() (+1 more)

### Community 25 - "backend/webhooks/server.py"
Cohesion: 0.18
Nodes (11): verify_webhook_signature(), github_webhook(), gmail_webhook(), health(), jenkins_webhook(), jira_webhook(), slack_webhook(), _log_event() (+3 more)

### Community 26 - "Event"
Cohesion: 0.13
Nodes (5): Event, _get_data_dir(), get_engine(), TestDatabaseConnectivity, _use_sqlite()

### Community 27 - "api.ts"
Cohesion: 0.22
Nodes (17): ChatPage(), MessageBubble(), WorkflowsPage(), ChatMessageItem, ChatSessionSummary, createChatSession(), deleteChatSession(), fetchApi() (+9 more)

### Community 28 - "KnowledgeGraph"
Cohesion: 0.18
Nodes (6): KnowledgeGraph, ConfluenceIndexer, _github_headers(), GitHubIndexer, JenkinsIndexer, JiraIndexer

### Community 29 - ".upsert_node()"
Cohesion: 0.17
Nodes (3): TestEdgeOperations, TestGraphQueries, TestNodeOperations

### Community 30 - "integrations/gmail.py"
Cohesion: 0.14
Nodes (5): extract_action_items(), _get_service(), read_emails(), send_email(), summarize_thread()

### Community 31 - "main.py"
Cohesion: 0.16
Nodes (6): start_chat(), main(), _make_persist_callback(), test_main_module_imports(), test_main_wires_orchestrator(), test_make_persist_callback()

### Community 32 - "AgentEvent"
Cohesion: 0.18
Nodes (3): AgentEvent, EventSource, TestAgentEvent

### Community 33 - "compilerOptions"
Cohesion: 0.11
Nodes (17): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+9 more)

### Community 34 - "integrations/slack.py"
Cohesion: 0.14
Nodes (5): _get_client(), read_channel_history(), respond_to_command(), send_message(), TestSlackIntegration

### Community 35 - "args"
Cohesion: 0.12
Nodes (16): actions, args, description, on_failure, tool, channel, github_url, owner (+8 more)

### Community 36 - "pytest"
Cohesion: 0.13
Nodes (3): TestChatMessages, TestChatNewSession, TestChatSessions

### Community 39 - "integrations/jenkins.py"
Cohesion: 0.18
Nodes (5): fetch_build_logs(), get_build_status(), _get_client(), trigger_build(), TestJenkinsIntegration

### Community 40 - "AgentEvent"
Cohesion: 0.14
Nodes (3): AgentEvent, EventSource, TestEventSource

### Community 41 - "backend/integrations/gmail.py"
Cohesion: 0.20
Nodes (7): extract_action_items(), _get_credentials_path(), _get_service(), _get_token_path(), read_emails(), send_email(), summarize_thread()

### Community 42 - "backend/workflows/build_failed.yaml"
Cohesion: 0.13
Nodes (14): actions, args, description, on_failure, tool, build_number, channel, job (+6 more)

### Community 43 - "feeds/page.tsx"
Cohesion: 0.21
Nodes (14): EmailRow(), FeedsPage(), LinkedInPost(), NotConfigured(), Tab, XPost(), EmailMessage, FeedPost (+6 more)

### Community 44 - "markets/page.tsx"
Cohesion: 0.23
Nodes (13): ASSET_ORDER, ChartTooltip(), formatLargeNumber(), formatPrice(), MarketsPage(), PriceCard(), PriceChart(), PriceChartProps (+5 more)

### Community 45 - "integrations/jira_integration.py"
Cohesion: 0.20
Nodes (5): create_ticket(), _get_client(), get_ticket_details(), link_github_issue(), update_ticket()

### Community 46 - "pathlib"
Cohesion: 0.20
Nodes (4): TestWorkflowAction, TestWorkflowDefinition, WorkflowAction, WorkflowDefinition

### Community 47 - "api_chat_send()"
Cohesion: 0.21
Nodes (7): api_chat_send(), api_model_config_post(), github_webhook(), jenkins_webhook(), jira_webhook(), _save_model_config(), slack_webhook()

### Community 49 - "backend/workflows/engine.py"
Cohesion: 0.25
Nodes (7): AgentLog, _get_nested(), _log_to_db(), _render_template(), repl(), _resolve_args(), handler()

### Community 50 - "Base"
Cohesion: 0.15
Nodes (7): Base, CachedSummary, ChatSession, ChatMessage, ChatSession, api_chat_delete(), api_chat_new()

### Community 52 - "EventBus"
Cohesion: 0.18
Nodes (5): EventBus, main(), _setup_packaged_env(), client(), _wire_event_bus()

### Community 54 - "integrations/confluence.py"
Cohesion: 0.21
Nodes (4): create_page(), _get_client(), search_docs(), summarize_page()

### Community 55 - "backend/integrations/jira_integration.py"
Cohesion: 0.28
Nodes (6): _api(), create_ticket(), _get_config(), get_ticket_details(), link_github_issue(), update_ticket()

### Community 56 - "WorkflowEngine"
Cohesion: 0.21
Nodes (3): WorkflowEngine, WorkflowDefinition, TestWorkflowTriggerPipeline

### Community 57 - "react"
Cohesion: 0.19
Nodes (10): LevelFilter, logLineColor(), LogsPage(), load(), ToolsPage(), fetchLogs(), fetchTools(), LogEntry (+2 more)

### Community 58 - "asyncio"
Cohesion: 0.22
Nodes (3): TestOrchestratorExecuteTool, TestOrchestratorHandleMessage, TestOrchestratorMemory

### Community 61 - "backend/integrations/confluence.py"
Cohesion: 0.26
Nodes (5): _api(), create_page(), _get_config(), search_docs(), summarize_page()

### Community 62 - "backend/integrations/jenkins.py"
Cohesion: 0.26
Nodes (5): _api(), fetch_build_logs(), get_build_status(), _get_config(), trigger_build()

### Community 63 - "httpx"
Cohesion: 0.27
Nodes (5): _api(), _get_token(), read_channel_history(), respond_to_command(), send_message()

### Community 64 - "test_workflow_engine.py"
Cohesion: 0.26
Nodes (4): load_all_workflows(), load_workflow(), _sqlite_in_memory(), TestWorkflowLoader

### Community 66 - "app/page.tsx"
Cohesion: 0.24
Nodes (10): integrationNames, StatusPage(), StatusValue, toStatus(), Status, StatusCard(), StatusCardProps, statusDotClass() (+2 more)

### Community 67 - "sys"
Cohesion: 0.18
Nodes (3): memory(), _sqlite_in_memory(), TestConversationMemory

### Community 68 - "load_workflow()"
Cohesion: 0.24
Nodes (3): TestLoadProjectWorkflows, TestLoadWorkflow, load_workflow()

### Community 70 - "index()"
Cohesion: 0.25
Nodes (3): index(), reindex_embeddings(), webhook_server()

### Community 72 - "backend/workflows/jira_created.yaml"
Cohesion: 0.18
Nodes (10): actions, args, on_failure, tool, channel, text, description, enabled (+2 more)

### Community 75 - "Event"
Cohesion: 0.24
Nodes (3): Event, TestModels, TestEventModel

### Community 76 - "backend/workflows/loader.py"
Cohesion: 0.24
Nodes (3): _parse_actions(), _parse_trigger(), WorkflowAction

### Community 77 - "endpoints"
Cohesion: 0.20
Nodes (10): health, interpret, plan, select_tools, summarize, ironclaw, endpoints, retries (+2 more)

### Community 78 - "workflows/pr_opened.yaml"
Cohesion: 0.20
Nodes (9): actions, args, on_failure, tool, channel, description, enabled, name (+1 more)

### Community 80 - "config.yaml"
Cohesion: 0.22
Nodes (8): edge_types, node_types, knowledge, graph, workflows, auto_load, default_timeout, dir

### Community 81 - "integrations"
Cohesion: 0.22
Nodes (9): enabled, token, webhook_secret, credentials_file, enabled, token_file, integrations, github (+1 more)

### Community 82 - "ModelSelector.tsx"
Cohesion: 0.31
Nodes (7): ModelSelector(), handleSave(), PROVIDERS, AvailableModel, fetchModelConfig(), ModelConfig, updateModelConfig()

### Community 85 - "workflows/build_failed.yaml"
Cohesion: 0.22
Nodes (8): actions, args, tool, channel, description, enabled, name, trigger

### Community 86 - "workflows/jira_created.yaml"
Cohesion: 0.22
Nodes (8): actions, args, tool, channel, description, enabled, name, trigger

### Community 88 - "package.json"
Cohesion: 0.29
Nodes (6): description, name, private, scripts, start, version

### Community 91 - "full_app()"
Cohesion: 0.29
Nodes (3): client(), full_app(), _sqlite_in_memory()

### Community 92 - "agent"
Cohesion: 0.33
Nodes (6): agent, max_tokens, name, system_prompt, temperature, version

### Community 93 - "embeddings"
Cohesion: 0.33
Nodes (6): embeddings, chunk_overlap, chunk_size, dimensions, model, provider

### Community 94 - "jenkins"
Cohesion: 0.33
Nodes (6): jenkins, api_token, enabled, url, user, webhook_secret

### Community 95 - "jira"
Cohesion: 0.33
Nodes (6): jira, api_token, enabled, url, user, webhook_secret

### Community 96 - "server"
Cohesion: 0.33
Nodes (6): server, host, log_dir, log_level, port, workers

### Community 97 - "conversations/page.tsx"
Cohesion: 0.47
Nodes (5): ConversationsPage(), MessageBubble(), Conversation, fetchConversations(), Message

### Community 98 - "events/page.tsx"
Cohesion: 0.47
Nodes (5): EventsPage(), load(), payloadPreview(), Event, fetchEvents()

### Community 99 - "workflow-runs/page.tsx"
Cohesion: 0.53
Nodes (5): formatDuration(), statusBadge(), WorkflowRunsPage(), fetchWorkflowRuns(), WorkflowRun

### Community 102 - "confluence"
Cohesion: 0.40
Nodes (5): api_token, enabled, url, user, confluence

### Community 103 - "database"
Cohesion: 0.40
Nodes (5): database, echo, path, pool_size, url

### Community 104 - "slack"
Cohesion: 0.40
Nodes (5): slack, app_token, bot_token, enabled, signing_secret

### Community 110 - "_get_model_config_path()"
Cohesion: 0.50
Nodes (3): _get_dashboard_dir(), _get_data_dir(), _get_model_config_path()

### Community 112 - "redis"
Cohesion: 0.50
Nodes (4): redis, consumer_group, stream_key, url

## Knowledge Gaps
- **60 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `EventBus` connect `EventBus` to `test_workflow_engine.py`, `conftest.py`, `set_event_bus()`, `_make_event()`, `test_platform_e2e.py`, `typing`, `backend/main.py`, `backend/workflows/engine.py`, `EventBus`, `test_api_endpoints.py`, `WorkflowEngine`, `test_redis_event_bus.py`, `WorkflowEngine`, `full_app()`?**
  _High betweenness centrality (0.081) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `create_app()` (e.g. with `AgentConversation` and `AgentLog`) actually correct?**
  _`create_app()` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `backend/security/secrets.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06033182503770739 - nodes in this community are weakly interconnected._
- **Why does `create_app()` connect `get_session()` to `backend/security/secrets.py`, `index()`, `test_backend_orchestrator.py`, `Event`, `test_platform_e2e.py`, `init_db()`, `backend/main.py`, `backend/workflows/engine.py`, `Base`, `EmbeddingStore`, `test_event_gateway.py`, `backend/webhooks/server.py`, `full_app()`?**
  _High betweenness centrality (0.033) - this node is a cross-community bridge._
- **Are the 17 inferred relationships involving `EventBus` (e.g. with `WorkflowEngine` and `main()`) actually correct?**
  _`EventBus` has 17 INFERRED edges - model-reasoned connections that need verification._
- **Should `conftest.py` be split into smaller, more focused modules?**
  _Cohesion score 0.05550416281221091 - nodes in this community are weakly interconnected._
- **Why does `KnowledgeGraph` connect `KnowledgeGraph` to `get_session()`, `test_knowledge_tools.py`, `Any`, `test_platform_e2e.py`, `init_db()`, `test_knowledge_graph.py`, `typing`, `backend/main.py`, `RepositoryIntelligenceIndexer`, `EmbeddingStore`, `.upsert_node()`?**
  _High betweenness centrality (0.033) - this node is a cross-community bridge._