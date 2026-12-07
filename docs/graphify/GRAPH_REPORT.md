# Graph Report - Windows-developer-platform-agent  (2026-12-07)

## Corpus Check
- 159 files · ~197,424 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 11 file(s) not represented in the graph (top: (none) 4, .example 2, .log 1)

## Summary
- 1836 nodes · 3446 edges · 152 communities (86 shown, 66 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 232 edges (avg confidence: 0.91)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- backend/security/secrets.py
- get_session()
- init_db()
- frontend/package.json
- IronClawClient
- webhooks/server.py
- KnowledgeGraph
- .upsert_node()
- test_knowledge_tools.py
- test_api_endpoints.py
- embeddings.py
- set_event_bus()
- ToolRegistry
- backend/main.py
- get_session()
- WorkflowEngine
- ConversationMemory
- pytest
- Planner
- test_workflow_engine.py
- backend/webhooks/server.py
- EventBus
- database/models.py
- test_event_gateway.py
- TestEnvironment
- test_redis_event_bus.py
- _register_tools()
- AgentEvent
- api.ts
- EventSource
- integrations/gmail.py
- integrations/slack.py
- test_integrations_mock.py
- test_platform_e2e.py
- EventBus
- compilerOptions
- integrations/jira_integration.py
- args
- TestChatSend
- integrations/jenkins.py
- backend/integrations/gmail.py
- backend/workflows/build_failed.yaml
- api_chat_send()
- feeds/page.tsx
- markets/page.tsx
- os
- test_backend_tool_registry.py
- LLMClient
- main()
- backend/integrations/jira_integration.py
- ToolSchema
- get_engine()
- react
- ToolRegistry
- backend/integrations/confluence.py
- backend/integrations/jenkins.py
- httpx
- create_app()
- app/page.tsx
- conftest.py
- TestWindowsPaths
- load_workflow()
- workflows/loader.py
- workflow_engine.py
- backend/database/models.py
- ToolRegistry
- backend/workflows/engine.py
- WorkflowEngine
- backend/workflows/jira_created.yaml
- test_service_health.py
- asyncio
- TestConversationMemory
- pathlib
- ChatSession
- endpoints
- api_model_config_post()
- workflows/pr_opened.yaml
- index()
- SlackCommandGateway
- WorkflowRun
- chat.py
- config.yaml
- integrations
- ModelSelector.tsx
- test_backend_orchestrator.py
- workflows/build_failed.yaml
- workflows/jira_created.yaml
- Event
- test_workflow_loader.py
- ConversationMemory
- package.json
- TestMarketsEndpoint
- full_app()
- TestToolRegistry
- .get_tool_definitions()
- agent
- embeddings
- jenkins
- jira
- server
- conversations/page.tsx
- events/page.tsx
- workflow-runs/page.tsx
- confluence
- database
- slack
- GitHubClient
- JiraClient
- TestDashboardReadsWebhookData
- TestToolCallPattern
- agent/tools.py
- AgentConversation
- redis
- _load_yaml()
- next.config.js
- TestChatMessages
- TestChatNewSession
- TestChatSessions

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
- `TestDatabaseConnectivity` --uses--> `Event`  [INFERRED]
  tests/deployment/test_database_connectivity.py → backend/database/models.py
- `TestDatabaseIntegration` --uses--> `Event`  [INFERRED]
  tests/integration/test_database_operations.py → backend/database/models.py

## Import Cycles
- None detected.

## Communities (152 total, 66 thin omitted)

### Community 0 - "backend/security/secrets.py"
Cohesion: 0.06
Nodes (13): AppSecrets, get_secrets(), redact(), RedactingFilter, AppSecrets, get_secrets(), redact(), RedactingFilter (+5 more)

### Community 1 - "get_session()"
Cohesion: 0.07
Nodes (28): ChatMessage, get_session(), create_app(), api_chat_delete(), api_chat_messages(), api_chat_new(), api_chat_send(), api_chat_sessions() (+20 more)

### Community 2 - "init_db()"
Cohesion: 0.09
Nodes (15): Base, Document, Embedding, init_db(), KnowledgeEdge, KnowledgeNode, EmbeddingStore, _upsert_document() (+7 more)

### Community 3 - "frontend/package.json"
Cohesion: 0.06
Nodes (37): dependencies, next@^14.1.0, react@^18.2.0, react-dom@^18.2.0, recharts@^3.8.0, devDependencies, autoprefixer@^10.4.17, postcss@^8.4.33 (+29 more)

### Community 4 - "IronClawClient"
Cohesion: 0.10
Nodes (7): IronClawClient, client(), TestHealth, TestInterpret, TestPlan, TestSelectTools, TestSummarize

### Community 5 - "webhooks/server.py"
Cohesion: 0.09
Nodes (20): api_chat_messages(), api_conversations(), api_events(), api_feeds_linkedin(), api_feeds_x(), api_integrations_config(), api_logs(), api_markets() (+12 more)

### Community 6 - "KnowledgeGraph"
Cohesion: 0.11
Nodes (7): KnowledgeGraph, ConfluenceIndexer, _github_headers(), GitHubIndexer, JenkinsIndexer, JiraIndexer, RepositoryIntelligenceIndexer

### Community 7 - ".upsert_node()"
Cohesion: 0.11
Nodes (5): graph(), _sqlite_in_memory(), TestEdgeOperations, TestGraphQueries, TestNodeOperations

### Community 8 - "test_knowledge_tools.py"
Cohesion: 0.09
Nodes (8): KnowledgeTools, _sqlite_in_memory(), TestExplainSystem, TestFindRelatedDocs, TestFindRepo, TestSearch, TestTraceCommit, tools()

### Community 9 - "test_api_endpoints.py"
Cohesion: 0.07
Nodes (8): client(), TestGitHubWebhook, TestHealthEndpoint, TestJenkinsWebhook, TestJiraWebhook, TestModelConfigAPI, TestSlackWebhook, _wire_event_bus()

### Community 10 - "embeddings.py"
Cohesion: 0.10
Nodes (8): _chunk_text(), _cosine_similarity(), get_embeddings(), _get_embeddings_ollama(), _get_embeddings_openai(), _sqlite_in_memory(), TestChunking, TestCosineSimilarity

### Community 11 - "set_event_bus()"
Cohesion: 0.07
Nodes (12): TestEventBusNotConfigured, client(), _wire_event_bus(), client(), TestIntegrationsConfigEndpoint, TestLinkedInFeedEndpoint, TestOutlookEndpoint, TestStatusIncludesNewIntegrations (+4 more)

### Community 12 - "ToolRegistry"
Cohesion: 0.14
Nodes (5): Orchestrator, ToolRegistry, _db_persist(), TestOrchestratorDatabasePipeline, TestOrchestrator

### Community 13 - "backend/main.py"
Cohesion: 0.13
Nodes (9): _build_ironclaw(), cli(), main(), run(), _start_cloudflared(), _start_ironclaw(), _stop_all_children(), _stop_child() (+1 more)

### Community 14 - "get_session()"
Cohesion: 0.13
Nodes (7): Event, get_session(), persist_tool_output(), cb(), TestDatabaseIntegration, _use_sqlite(), TestPersistToolOutput

### Community 15 - "WorkflowEngine"
Cohesion: 0.13
Nodes (8): TestEventWorkflowPipeline, mock_tool_resolver(), mock_tool_resolver(), handler(), mock_tool_resolver(), mock_tool_resolver(), mock_tool_resolver(), WorkflowEngine

### Community 16 - "ConversationMemory"
Cohesion: 0.11
Nodes (3): ConversationMemory, Message, TestMessage

### Community 17 - "pytest"
Cohesion: 0.13
Nodes (3): ToolOutput, _use_sqlite(), TestToolOutput

### Community 18 - "Planner"
Cohesion: 0.17
Nodes (6): ActionPlan, Planner, PlanStep, TestActionPlan, TestPlanner, TestPlanStep

### Community 19 - "test_workflow_engine.py"
Cohesion: 0.13
Nodes (8): load_all_workflows(), load_workflow(), _parse_actions(), _parse_trigger(), WorkflowAction, WorkflowDefinition, _sqlite_in_memory(), TestWorkflowLoader

### Community 20 - "backend/webhooks/server.py"
Cohesion: 0.15
Nodes (13): AgentLog, verify_webhook_signature(), github_webhook(), gmail_webhook(), health(), jenkins_webhook(), jira_webhook(), slack_webhook() (+5 more)

### Community 22 - "database/models.py"
Cohesion: 0.12
Nodes (6): CachedSummary, ToolOutputModel, WorkflowRun, _use_sqlite(), sqlite_in_memory(), TestModels

### Community 23 - "test_event_gateway.py"
Cohesion: 0.09
Nodes (8): client(), _sqlite_in_memory(), TestDashboardAPI, TestGmailWebhook, TestHealthEndpoint, TestJenkinsWebhook, TestJiraWebhook, TestSlackWebhook

### Community 25 - "test_redis_event_bus.py"
Cohesion: 0.13
Nodes (4): bus(), _no_redis(), TestEventBusFallback, handler()

### Community 26 - "_register_tools()"
Cohesion: 0.19
Nodes (9): _api(), comment_on_pr(), create_branch(), create_issue(), get_repo_activity(), _get_token(), search_repos(), summarize_pull_request() (+1 more)

### Community 27 - "AgentEvent"
Cohesion: 0.17
Nodes (3): AgentEvent, EventSource, TestAgentEvent

### Community 28 - "api.ts"
Cohesion: 0.22
Nodes (17): ChatPage(), MessageBubble(), WorkflowsPage(), ChatMessageItem, ChatSessionSummary, createChatSession(), deleteChatSession(), fetchApi() (+9 more)

### Community 29 - "EventSource"
Cohesion: 0.16
Nodes (4): EventSource, _make_event(), TestEventBus, TestEventSource

### Community 30 - "integrations/gmail.py"
Cohesion: 0.14
Nodes (5): extract_action_items(), _get_service(), read_emails(), send_email(), summarize_thread()

### Community 31 - "integrations/slack.py"
Cohesion: 0.15
Nodes (5): _get_client(), read_channel_history(), respond_to_command(), send_message(), TestSlackIntegration

### Community 32 - "test_integrations_mock.py"
Cohesion: 0.16
Nodes (5): create_page(), _get_client(), search_docs(), summarize_page(), TestConfluenceIntegration

### Community 34 - "test_platform_e2e.py"
Cohesion: 0.18
Nodes (3): Orchestrator, ToolOutput, TestOrchestratorPipeline

### Community 35 - "EventBus"
Cohesion: 0.15
Nodes (4): AgentEvent, EventBus, main(), _setup_packaged_env()

### Community 36 - "compilerOptions"
Cohesion: 0.11
Nodes (17): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+9 more)

### Community 37 - "integrations/jira_integration.py"
Cohesion: 0.16
Nodes (6): create_ticket(), _get_client(), get_ticket_details(), link_github_issue(), update_ticket(), TestJiraIntegration

### Community 38 - "args"
Cohesion: 0.12
Nodes (16): actions, args, description, on_failure, tool, channel, github_url, owner (+8 more)

### Community 40 - "integrations/jenkins.py"
Cohesion: 0.18
Nodes (5): fetch_build_logs(), get_build_status(), _get_client(), trigger_build(), TestJenkinsIntegration

### Community 41 - "backend/integrations/gmail.py"
Cohesion: 0.20
Nodes (7): extract_action_items(), _get_credentials_path(), _get_service(), _get_token_path(), read_emails(), send_email(), summarize_thread()

### Community 42 - "backend/workflows/build_failed.yaml"
Cohesion: 0.13
Nodes (14): actions, args, description, on_failure, tool, build_number, channel, job (+6 more)

### Community 43 - "api_chat_send()"
Cohesion: 0.20
Nodes (6): ChatMessage, api_chat_send(), github_webhook(), jenkins_webhook(), jira_webhook(), slack_webhook()

### Community 44 - "feeds/page.tsx"
Cohesion: 0.21
Nodes (14): EmailRow(), FeedsPage(), LinkedInPost(), NotConfigured(), Tab, XPost(), EmailMessage, FeedPost (+6 more)

### Community 45 - "markets/page.tsx"
Cohesion: 0.23
Nodes (13): ASSET_ORDER, ChartTooltip(), formatLargeNumber(), formatPrice(), MarketsPage(), PriceCard(), PriceChart(), PriceChartProps (+5 more)

### Community 46 - "os"
Cohesion: 0.15
Nodes (3): memory(), _sqlite_in_memory(), TestConversationMemory

### Community 47 - "test_backend_tool_registry.py"
Cohesion: 0.20
Nodes (4): TestToolEntry, TestToolSchema, ToolEntry, ToolSchema

### Community 49 - "main()"
Cohesion: 0.21
Nodes (5): main(), _make_persist_callback(), test_main_module_imports(), test_main_wires_orchestrator(), test_make_persist_callback()

### Community 50 - "backend/integrations/jira_integration.py"
Cohesion: 0.28
Nodes (6): _api(), create_ticket(), _get_config(), get_ticket_details(), link_github_issue(), update_ticket()

### Community 52 - "get_engine()"
Cohesion: 0.17
Nodes (4): _get_data_dir(), get_engine(), TestDatabaseConnectivity, TestDatabaseSession

### Community 53 - "react"
Cohesion: 0.19
Nodes (10): LevelFilter, logLineColor(), LogsPage(), load(), ToolsPage(), fetchLogs(), fetchTools(), LogEntry (+2 more)

### Community 55 - "backend/integrations/confluence.py"
Cohesion: 0.26
Nodes (5): _api(), create_page(), _get_config(), search_docs(), summarize_page()

### Community 56 - "backend/integrations/jenkins.py"
Cohesion: 0.26
Nodes (5): _api(), fetch_build_logs(), get_build_status(), _get_config(), trigger_build()

### Community 57 - "httpx"
Cohesion: 0.27
Nodes (5): _api(), _get_token(), read_channel_history(), respond_to_command(), send_message()

### Community 59 - "app/page.tsx"
Cohesion: 0.24
Nodes (10): integrationNames, StatusPage(), StatusValue, toStatus(), Status, StatusCard(), StatusCardProps, statusDotClass() (+2 more)

### Community 60 - "conftest.py"
Cohesion: 0.26
Nodes (7): env_secrets(), event_bus(), memory(), _reset_db_globals(), _reset_secrets_cache(), tmp_workflow_dir(), tool_registry()

### Community 62 - "load_workflow()"
Cohesion: 0.24
Nodes (3): TestLoadProjectWorkflows, TestLoadWorkflow, load_workflow()

### Community 63 - "workflows/loader.py"
Cohesion: 0.24
Nodes (3): TestLoadAllWorkflows, load_all_workflows(), WorkflowDefinition

### Community 65 - "backend/database/models.py"
Cohesion: 0.20
Nodes (4): AgentMemory, CachedSummary, _get_database_url(), get_engine()

### Community 67 - "backend/workflows/engine.py"
Cohesion: 0.33
Nodes (5): _get_nested(), _render_template(), repl(), _resolve_args(), handler()

### Community 69 - "backend/workflows/jira_created.yaml"
Cohesion: 0.18
Nodes (10): actions, args, on_failure, tool, channel, text, description, enabled (+2 more)

### Community 75 - "ChatSession"
Cohesion: 0.20
Nodes (5): ChatSession, ChatSession, api_chat_delete(), api_chat_new(), api_chat_sessions()

### Community 76 - "endpoints"
Cohesion: 0.20
Nodes (10): health, interpret, plan, select_tools, summarize, ironclaw, endpoints, retries (+2 more)

### Community 77 - "api_model_config_post()"
Cohesion: 0.24
Nodes (7): api_model_config_post(), _get_dashboard_dir(), _get_data_dir(), _get_model_config_path(), _llm_chat(), _load_model_config(), _save_model_config()

### Community 78 - "workflows/pr_opened.yaml"
Cohesion: 0.20
Nodes (9): actions, args, on_failure, tool, channel, description, enabled, name (+1 more)

### Community 79 - "index()"
Cohesion: 0.31
Nodes (3): index(), reindex_embeddings(), webhook_server()

### Community 81 - "WorkflowRun"
Cohesion: 0.28
Nodes (3): WorkflowRun, TestWorkflowRunModel, TestWorkflowEngine

### Community 83 - "config.yaml"
Cohesion: 0.22
Nodes (8): edge_types, node_types, knowledge, graph, workflows, auto_load, default_timeout, dir

### Community 84 - "integrations"
Cohesion: 0.22
Nodes (9): enabled, token, webhook_secret, credentials_file, enabled, token_file, integrations, github (+1 more)

### Community 85 - "ModelSelector.tsx"
Cohesion: 0.31
Nodes (7): ModelSelector(), handleSave(), PROVIDERS, AvailableModel, fetchModelConfig(), ModelConfig, updateModelConfig()

### Community 86 - "test_backend_orchestrator.py"
Cohesion: 0.31
Nodes (5): ironclaw_mock(), orchestrator(), registry(), _sqlite_in_memory(), TestOrchestratorMemory

### Community 87 - "workflows/build_failed.yaml"
Cohesion: 0.22
Nodes (8): actions, args, tool, channel, description, enabled, name, trigger

### Community 88 - "workflows/jira_created.yaml"
Cohesion: 0.22
Nodes (8): actions, args, tool, channel, description, enabled, name, trigger

### Community 89 - "Event"
Cohesion: 0.32
Nodes (3): Event, TestGitHubWebhook, TestEventModel

### Community 90 - "test_workflow_loader.py"
Cohesion: 0.29
Nodes (3): TestWorkflowAction, TestWorkflowDefinition, WorkflowAction

### Community 93 - "package.json"
Cohesion: 0.29
Nodes (6): description, name, private, scripts, start, version

### Community 95 - "full_app()"
Cohesion: 0.29
Nodes (3): client(), full_app(), _sqlite_in_memory()

### Community 98 - "agent"
Cohesion: 0.33
Nodes (6): agent, max_tokens, name, system_prompt, temperature, version

### Community 99 - "embeddings"
Cohesion: 0.33
Nodes (6): embeddings, chunk_overlap, chunk_size, dimensions, model, provider

### Community 100 - "jenkins"
Cohesion: 0.33
Nodes (6): jenkins, api_token, enabled, url, user, webhook_secret

### Community 101 - "jira"
Cohesion: 0.33
Nodes (6): jira, api_token, enabled, url, user, webhook_secret

### Community 102 - "server"
Cohesion: 0.33
Nodes (6): server, host, log_dir, log_level, port, workers

### Community 103 - "conversations/page.tsx"
Cohesion: 0.47
Nodes (5): ConversationsPage(), MessageBubble(), Conversation, fetchConversations(), Message

### Community 104 - "events/page.tsx"
Cohesion: 0.47
Nodes (5): EventsPage(), load(), payloadPreview(), Event, fetchEvents()

### Community 105 - "workflow-runs/page.tsx"
Cohesion: 0.53
Nodes (5): formatDuration(), statusBadge(), WorkflowRunsPage(), fetchWorkflowRuns(), WorkflowRun

### Community 106 - "confluence"
Cohesion: 0.40
Nodes (5): api_token, enabled, url, user, confluence

### Community 107 - "database"
Cohesion: 0.40
Nodes (5): database, echo, path, pool_size, url

### Community 108 - "slack"
Cohesion: 0.40
Nodes (5): slack, app_token, bot_token, enabled, signing_secret

### Community 115 - "redis"
Cohesion: 0.50
Nodes (4): redis, consumer_group, stream_key, url

## Knowledge Gaps
- **66 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `EventBus` connect `EventBus` to `typing`, `test_platform_e2e.py`, `backend/workflows/engine.py`, `WorkflowEngine`, `EventBus`, `test_service_health.py`, `test_api_endpoints.py`, `set_event_bus()`, `backend/main.py`, `WorkflowEngine`, `WorkflowRun`, `test_workflow_engine.py`, `test_redis_event_bus.py`, `conftest.py`, `EventSource`, `full_app()`?**
  _High betweenness centrality (0.081) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `create_app()` (e.g. with `AgentConversation` and `AgentLog`) actually correct?**
  _`create_app()` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `backend/security/secrets.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06033182503770739 - nodes in this community are weakly interconnected._
- **Why does `create_app()` connect `get_session()` to `backend/security/secrets.py`, `init_db()`, `test_platform_e2e.py`, `ChatSession`, `backend/main.py`, `index()`, `WorkflowRun`, `AgentConversation`, `backend/webhooks/server.py`, `test_event_gateway.py`, `Event`, `full_app()`?**
  _High betweenness centrality (0.033) - this node is a cross-community bridge._
- **Are the 17 inferred relationships involving `EventBus` (e.g. with `WorkflowEngine` and `main()`) actually correct?**
  _`EventBus` has 17 INFERRED edges - model-reasoned connections that need verification._
- **Should `get_session()` be split into smaller, more focused modules?**
  _Cohesion score 0.0673758865248227 - nodes in this community are weakly interconnected._
- **Why does `KnowledgeGraph` connect `KnowledgeGraph` to `typing`, `init_db()`, `get_session()`, `test_platform_e2e.py`, `.upsert_node()`, `test_knowledge_tools.py`, `backend/main.py`?**
  _High betweenness centrality (0.033) - this node is a cross-community bridge._