# AskYou

> Um chatbot demonstrativo que combina **RAG**, embeddings e **Google Gemini** para responder perguntas usando uma base de conhecimento contextual.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Google Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4?logo=google&logoColor=white)](https://ai.google.dev/)
[![RAG](https://img.shields.io/badge/IA-RAG-7C3AED)](#como-funciona)
[![Status](https://img.shields.io/badge/status-demonstração-22C55E)](#limitações)

## Sobre o projeto

O AskYou foi criado para explorar, de forma prática, como um assistente pode recuperar informações relevantes antes de gerar uma resposta. A base pública usa dados **100% demonstrativos**, permitindo mostrar o fluxo técnico sem expor informações pessoais.

Este projeto evidencia conhecimentos em:

- Python aplicado a IA generativa;
- Retrieval-Augmented Generation (RAG);
- embeddings com `Sentence Transformers`;
- busca vetorial com `FAISS`;
- integração com o Google Gemini via LangChain;
- construção de prompts com contexto e fontes;
- organização de experimentos em notebooks;
- cuidado com segredos e privacidade em projetos públicos.

## Como funciona

```text
Pergunta do usuário
        ↓
Embedding da pergunta
        ↓
Busca por similaridade no FAISS
        ↓
Contexto relevante + prompt
        ↓
Google Gemini
        ↓
Resposta contextualizada
```

O notebook V2 evolui o experimento inicial ao adicionar normalização dos vetores, limiar de similaridade, seleção das fontes recuperadas e uma interface simples de perguntas e respostas.

## Estrutura

```text
.
├── dataset-demo.json       # Base sintética para demonstração
├── rag_chatbot_V1.ipynb    # Primeiro experimento de RAG
├── rag_chatbot_V2.ipynb    # Fluxo principal, com Gemini + FAISS
├── requirements.txt        # Dependências do projeto
├── .env.example            # Modelo de configuração local
└── README.md
```

## Como executar

### Google Colab

1. Abra `rag_chatbot_V2.ipynb` no Colab.
2. Instale as dependências na primeira célula.
3. Em **Secrets**, crie `GOOGLE_API_KEY` com a sua chave do Gemini.
4. Disponibilize `dataset-demo.json` no diretório de execução.
5. Execute as células em ordem e faça perguntas sobre a base demonstrativa.

### Ambiente local

Instale as dependências usadas no notebook:

```bash
pip install -r requirements.txt
```

O arquivo `.env.example` documenta o nome esperado para uma configuração local. Nunca preencha o arquivo de exemplo com uma chave real e nunca versiona arquivos `.env`.

## V1 → V2

| Versão | Foco |
| --- | --- |
| V1 | Pipeline inicial com embeddings, FAISS e geração de resposta |
| V2 | Gemini, busca por similaridade, threshold, fontes recuperadas e fluxo interativo |

## Segurança e privacidade

- Nenhuma chave de API é armazenada no repositório.
- O dataset versionado contém apenas conteúdo sintético.
- Outputs, IDs de sessão e metadados de execução não fazem parte da cópia pública.
- Ao adaptar o projeto para documentos reais, revise os dados antes de enviá-los a qualquer provedor de IA.

## Limitações

Este é um projeto de estudo e portfólio. Ele não implementa autenticação, autorização, observabilidade, avaliação formal de qualidade ou uma camada de produção para controlar custos e dados sensíveis.

## Próximos passos

- adicionar um conjunto de avaliação com perguntas e respostas esperadas;
- comparar diferentes modelos de embedding;
- transformar o notebook em uma pequena API;
- incluir filtros de conteúdo, telemetria e controle de custo.

---

Projeto demonstrativo de fundamentos de IA generativa e RAG.
