# 🤖 Automation Portfolio — n8n Workflows

Repositório de portfólio com automações e workflows desenvolvidos em **[n8n](https://n8n.io/)**, plataforma de automação de código aberto com 400+ integrações nativas.

&gt; 🔗 Conecte-se comigo no [LinkedIn](https://www.linkedin.com/in/murillo-lima-de-macedo-1420b1415/)) para acompanhar mais projetos de automação e engenharia de integração.

---

## 🚀 Sobre Este Portfólio

Este repositório demonstra aplicações práticas de **automation engineering**, incluindo:

- Integrações entre sistemas e APIs REST
- Automação de processos de negócio (BPA)
- Pipelines de dados e ETL
- Agentes de IA com LLMs e LangChain
- Monitoramento e alertas automatizados

Cada workflow inclui documentação, diagrama lógico e instruções de deploy.

---

## 📂 Estrutura

n8n-automation-portfolio/
├── workflows/              # Workflows exportados (.json)
│   ├── crm-integration/     # Salesforce, HubSpot, Pipedrive
│   ├── data-pipelines/      # ETL, transformação e carga
│   ├── ai-agents/           # Automações com IA generativa
│   ├── notifications/       # Slack, Discord, Email
│   └── devops-monitoring/   # Alertas e health checks
├── docs/                    # Diagramas e documentação
├── screenshots/             # Preview dos workflows
└── README.md


---

## 🛠 Workflows em Destaque

| Workflow | Stack | Gatilho | Descrição |
|----------|-------|---------|-----------|
| `lead-enrichment-pipeline` | HubSpot + Clearbit + OpenAI | Webhook | Recebe lead, enriquece dados e qualifica com IA |
| `ecommerce-order-sync` | Shopify + ERP + Slack | Cron | Sincroniza pedidos e notifica equipe |
| `social-media-analyzer` | X/Twitter + GPT-4 + Google Sheets | Cron | Coleta menções, analisa sentimento e gera relatório |
| `infra-health-check` | AWS + Telegram | Cron | Monitora serviços e envia alertas |

> 💡 Cada pasta em `workflows/` contém o arquivo `.json`, um `README.md` com detalhes e prints do fluxo.

---

## ⚡ Como Executar

### Pré-requisitos
- n8n (self-hosted ou [n8n Cloud](https://n8n.io/cloud/))
- Contas/credenciais dos serviços integrados

### Importar
1. Clone este repositório
2. No editor n8n: **Menu → Importar workflow → Selecionar arquivo .json**
3. Configure as credenciais nos nós correspondentes
4. Ative e teste

---

## 🔐 Segurança & Boas Práticas

- ❌ Nenhuma credencial hardcoded — todas as secrets usam o gerenciador nativo do n8n
- ✅ Workflows revisados antes de commit (sem dados sensíveis)
- ✅ Versionamento semântico para mudanças estruturais

---

## 📬 Contato

- 💼 [LinkedIn](https://www.linkedin.com/in/murillo-lima-de-macedo-1420b1415/)



---

## 📄 Licença

MIT — Livre para estudo e referência. Para uso comercial, entre em contato.
