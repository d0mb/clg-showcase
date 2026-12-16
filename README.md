# CLG (Ciclo Lógico) — agente de IA para inteligência de mercado no agronegócio

🇧🇷 Português · [🇺🇸 English](README.en.md)

> Este repositório é uma **vitrine** do meu trabalho no CLG. O código é privado; aqui estão o problema, a arquitetura e as decisões técnicas, sem código-fonte e sem dados.

**Produto:** https://ciclologico.com.br · **Meu papel:** desenvolvedor líder, IA e back-end. Fui contratado para planejar e desenvolver o produto. A ideia é dos sócios da Ciclo Lógico; o desenvolvimento é todo meu, e sou o autor de todos os commits do repositório de produção. · **Período:** janeiro de 2026 até hoje · **Autor desta vitrine:** [Helder Dombroski](https://www.linkedin.com/in/helder-dombroski-1b61a237/)

## O problema

Quem decide no agronegócio (quando vender o boi, travar o preço do milho, comprar insumo) recebe o dia inteiro preço, notícia e opinião, mas quase nunca recebe a relação entre eles. Uma pergunta simples como "o boi está caro ou barato para este momento do ciclo?" exige cruzar dados de preço, câmbio e logística. Um modelo de linguagem sozinho responde a isso com generalidades, porque não tem os dados.

## A solução

O CLG é um assistente que recebe a pergunta em linguagem natural, pelo WhatsApp ou pela web, escolhe quais ferramentas consultar e responde com dados reais de mercado. Cobre boi gordo, grãos, câmbio e logística. Além das respostas sob demanda, gera entregáveis recorrentes, como o boletim diário por commodity e os indicadores de ciclo pecuário.

## O que este projeto demonstra

| O que vagas de Engenharia de IA pedem | Onde está no CLG |
|---|---|
| Agente com chamada de ferramentas (*tool calling*) | Agente único: o LLM interpreta a pergunta e decide quais ferramentas chamar |
| Projeto e manutenção de ferramentas para LLM | Cerca de 111 ferramentas próprias; são elas que trocam a resposta genérica por resposta com dados |
| Model Context Protocol (MCP) | Servidor MCP próprio |
| Pipelines de dados | Pipelines de ingestão e ETL |
| Avaliação | Backtesting dos modelos de previsão |
| Sistema em produção | Back-end em Python e FastAPI em servidor Ubuntu na DigitalOcean, atendendo por WhatsApp e web |

## Arquitetura

```mermaid
flowchart LR
    U1["Usuário no WhatsApp"] --> EVO["Evolution API<br/>(gateway de WhatsApp)"]
    U2["Usuário na web"] --> API
    EVO --> API["FastAPI"]

    API --> AG["Agente único"]
    AG <--> LLM["LLMs: Qwen, GPT e Claude Opus<br/>(chamada de ferramentas)"]
    AG --> TOOLS["Ferramentas próprias<br/>(~111 funções)"]
    TOOLS --> DB[("Dados de mercado<br/>PostgreSQL 16")]

    FONTES["Fontes de dados de mercado"] --> PIPE["Pipelines<br/>ingestão e ETL"]
    PIPE --> DB

    DB --> BT["Backtesting<br/>dos modelos de previsão"]
    CLI["Clientes MCP"] --> MCP["Servidor MCP"]
```

O caminho de uma pergunta: a mensagem chega ao FastAPI; o agente envia ao LLM a pergunta e a descrição das ferramentas; o LLM devolve quais ferramentas chamar; as ferramentas consultam os dados; o LLM recebe os resultados e escreve a resposta.

## Tecnologias e o papel de cada uma

| Tecnologia | Papel no CLG |
|---|---|
| Python | Linguagem do back-end |
| FastAPI | API que recebe as mensagens do WhatsApp e da web |
| LLM com chamada de ferramentas | Interpreta a pergunta, escolhe as ferramentas e redige a resposta |
| Qwen, GPT (OpenAI) e Claude Opus (Anthropic) | Modelos usados pelo agente |
| PostgreSQL 16 | Banco de dados em produção |
| Servidor MCP | Servidor próprio do Model Context Protocol |
| Evolution API | Entrada e saída de mensagens pelo WhatsApp |
| DigitalOcean (Ubuntu) | Servidor de produção |

## Decisões técnicas

**As ferramentas são o produto.** Sem ferramentas, o LLM fala de mercado em termos genéricos. Com elas, responde com dados reais. Por isso o agente tem cerca de 111 funções que o modelo pode chamar.

**Um agente só.** A arquitetura é de agente único com ferramentas próprias, em vez de vários agentes especializados.

**Previsão conferida contra o histórico.** O projeto tem backtesting dos modelos de previsão.

**Banco versionado e volta planejada.** As mudanças de banco são migrações SQL versionadas no repositório, e antes de uma implantação arriscada cria-se uma tag de retorno.

## Como é validado e implantado

- Backtesting dos modelos de previsão.
- Migrações SQL versionadas; banco de produção em PostgreSQL 16.
- Back-end em servidor Ubuntu na DigitalOcean.
- Tag de retorno criada antes de cada implantação arriscada.

## Números do código

| Métrica | Valor | Origem |
|---|---|---|
| Ferramentas do assistente | cerca de 111 funções | README do repositório de produção |

## Contato

- E-mail: helderd@gmail.com
- LinkedIn: https://www.linkedin.com/in/helder-dombroski-1b61a237/
- GitHub: https://github.com/d0mb
