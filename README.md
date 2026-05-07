# 🤖 WhatsApp AI Chatbot

Automação de atendimento via WhatsApp com IA, handoff para humano e retomada automática. Construído com N8N, WAHA, Groq e Redis.

---

## 📋 Descrição

Chatbot de atendimento para a **empresas** que realizam triagem inicial de clientes via WhatsApp, identifica a necessidade, confirma se a empresa atende o serviço solicitado e encaminha para um consultor humano. Quando o atendente humano assume a conversa, a IA silencia automaticamente — e retoma o controle após 5 horas de inatividade.

---

## 🧰 Stack

| Tecnologia | Função |
|---|---|
| [N8N](https://n8n.io) | Orquestração do fluxo de automação |
| [WAHA](https://waha.devlike.pro) | API do WhatsApp (self-hosted) |
| LLM | LLM para geração de respostas (Llama/Mixtral) |
| [Redis](https://redis.io) | Armazenamento de estado do human mode por conversa |
| [PostgreSQL](https://www.postgresql.org) | Banco de dados do N8N |
| [Docker](https://www.docker.com) | Containerização de todos os serviços |
| [ngrok](https://ngrok.com) | Exposição do webhook para o WhatsApp |

---

## ✨ Funcionalidades

- **Atendimento inicial com IA** — responde dúvidas sobre serviços, horários e encaminhamentos
- **Triagem inteligente** — coleta nome e necessidade do cliente antes de transferir
- **Handoff para humano** — ao detectar mensagem enviada pelo operador, a IA silencia imediatamente
- **Timeout automático** — após 5 horas sem resposta humana, a IA retoma o atendimento automaticamente (programável)
- **Isolamento por conversa** — o timeout de uma conversa não afeta as demais
- **Proteção contra race condition** — verificação dupla antes de enviar resposta, evitando que a IA fale junto com o humano
- **Comando de reativação** — envie `>bot!` para reativar a IA instantaneamente, sem esperar o timeout (programável)
- **Filtro de mensagens próprias** — a IA ignora seus próprios webhooks (evita loops)
- **Suporte a grupos e API** — filtragem de mensagens por origem antes de processar

---

## 🏗️ Arquitetura do Fluxo

```
Webhook (WAHA)
  └── Dados (formata payload)
        └── É API? (filtra mensagens do próprio bot)
              └── From Me? (detecta se é o operador)
                    ├── TRUE → É >bot!?
                    │         ├── TRUE  → Redis DELETE (reativa IA)
                    │         └── FALSE → Redis SET + TTL 5h (silencia IA)
                    │
                    └── FALSE → Redis GET (verifica human mode)
                                  └── Human Mode Ativo?
                                        ├── TRUE  → [STOP] (humano no controle)
                                        └── FALSE → API? → Grupos? → AI Agent
                                                                        └── Redis GET (verificação dupla)
                                                                              └── Humano Assumiu?
                                                                                    ├── TRUE  → [STOP]
                                                                                    └── FALSE → Start Typing
                                                                                                  └── Wait
                                                                                                        └── Send Message
```

---

## 📱 Comandos do Operador

| Comando | Efeito |
|---|---|
| Qualquer mensagem enviada pelo mesmo whatsapp do Bot | Silencia a IA por 5 horas |
| `>bot!` | Reativa a IA imediatamente |

---

## 🧠 System Prompt da IA

A IA atua como assistente virtual da AveniTech com as seguintes diretrizes:

- Recepciona e tria clientes
- Lista todos os serviços quando solicitado
- Não fornece instruções técnicas nem preços
- Coleta nome e necessidade antes de transferir para humano
- Mantém tom direto e objetivo, ideal para WhatsApp

---

## 💼 Implantação como Serviço

Este projeto é oferecido por mim como serviço de implantação. O chatbot é totalmente personalizável conforme a necessidade de cada cliente — identidade visual no atendimento, fluxo de conversa, regras de triagem, tom de voz da IA e muito mais.

### Modalidades disponíveis

**🤖 Chatbot com IA**
O modelo demonstrado neste repositório. A IA responde de forma natural, entende o contexto da conversa, lida com perguntas variadas e encaminha para humano quando necessário. Ideal para empresas que querem um atendimento fluido e inteligente.

**💬 Chatbot sem IA (respostas pré-definidas)**
Fluxo estruturado com menus, botões e respostas esperadas — sem uso de IA generativa. Indicado para triagem objetiva: direcionar para departamentos, coletar informações do cliente (nome, CPF, número do pedido etc.), enviar avisos automáticos e resolver dúvidas frequentes com respostas fixas. Mais previsível e de custo operacional zero com LLMs.

### Onde o bot pode ser hospedado

| Opção | Descrição |
|---|---|
| **Servidor dedicado do cliente** | Instalação na própria infraestrutura da empresa, sem dependência de terceiros |
| **VPS em nuvem** | Hospedagem em servidores na nuvem, gerenciada por mim ou pelo próprio cliente |

Em ambos os casos, toda a stack roda **self-hosted** — sem mensalidade de plataforma, sem limite de mensagens e com total controle dos dados.

---

Entre em contato pela [AveniTech](https://wa.me/5517996445247) para solicitar uma implantação personalizada.

---

## 📼 Vídeo de demonstração

[Clique aqui para assistir ao vídeo de demonstração](https://youtu.be/4TotEDycWOM)
