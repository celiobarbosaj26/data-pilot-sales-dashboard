# Data Pilot

O Data Pilot é uma aplicação de análise e visualização de vendas construída em Python. A ferramenta processa bases de pedidos, gera os principais indicadores de desempenho (KPIs) e disponibiliza um assistente em português conectado a um modelo de linguagem (LLM), permitindo explorar os resultados de forma conversacional com base em métricas reais calculadas pelo próprio sistema.

## O que o projeto faz

- Realiza a leitura, inspeção e higienização dos dados brutos de vendas usando `pandas`.
- Calcula indicadores essenciais como receita total, volume de pedidos concluídos, unidades vendidas, clientes únicos, ticket médio, taxa/volume de cancelamentos e faturamento mensal.
- Apresenta os KPIs e a série histórica mensal em um dashboard interativo.
- Oferece um chat integrado para responder dúvidas sobre o desempenho comercial em linguagem natural.

## Tecnologias

- **Python e pandas:** manipulação, limpeza e análise exploratória dos dados.
- **Streamlit:** construção da interface web, filtros dinâmicos e componente de chat.
- **Plotly Express:** criação do gráfico interativo de evolução da receita mensal.
- **OpenRouter:** gateway para integração com o modelo de IA configurado na aplicação.
- **Jupyter Notebook:** documentação interativa das análises exploratórias e do pipeline de ETL.

## Estrutura do projeto

    .
    ├── data/
    │   └── sales.csv                 # Dados originais
    ├── data_processed/
    │   └── sales_clean.csv           # Dados tratados para o painel
    ├── src/
    │   ├── app.py                    # Interface Streamlit e visualizações
    │   ├── llm.py                    # Integração com OpenRouter e contexto do chat
    │   ├── metrics.py                # Cálculo das métricas de vendas
    │   └── preprocess.py             # Extração, limpeza e carga (ETL)
    ├── main.ipynb                    # Análise exploratória, ETL e visão dos módulos
    ├── main.py                       # Ponto de entrada alternativo
    ├── .streamlit/config.toml        # Tema visual do Streamlit
    ├── .env.example                  # Exemplo de configuração da IA
    ├── requirements.txt              # Dependências para instalação com pip
    └── pyproject.toml                # Metadados e dependências do projeto

## Como executar

É necessário ter o Python 3.11 ou superior instalado.

1. Crie e ative um ambiente virtual de sua preferência.
2. Instale as bibliotecas necessárias:

       pip install -r requirements.txt

3. Duplique o arquivo `.env.example`, renomeie-o para `.env` e preencha a variável `OPENROUTER_API_KEY`. Por segurança, o `.env` já está ignorado pelo Git.
4. Gere a base tratada executando o script de ETL a partir da raiz do projeto:

       python src/preprocess.py

5. Inicie a aplicação web:

       streamlit run src/app.py

*Alternativamente, o painel também pode ser executado via `python main.py`.*

## Configuração da IA

A comunicação com o modelo de linguagem é feita via OpenRouter. A autenticação utiliza a chave definida em `OPENROUTER_API_KEY`, enquanto o modelo desejado pode ser especificado em `OPENROUTER_MODEL`. Caso a variável do modelo não seja informada no ambiente, o arquivo `src/llm.py` adota `~openai/gpt-mini-latest` como fallback (o valor configurado no `.env` sempre tem prioridade).

Internamente, a função `build_data_context` consolida os indicadores e o histórico mensal para servirem de base à consulta, e `ask_openrouter` encaminha esse contexto junto à pergunta do usuário. Adicionalmente, o módulo `src/llm.py` conta com uma rotina de chamada de ferramentas (`run_agent`), capaz de acionar diretamente as funções de cálculo do projeto.

## Notebook

O arquivo `main.ipynb`, localizado na raiz do repositório, reúne o passo a passo da análise exploratória (inspeção inicial, distribuição das variáveis e comparações entre segmentos) e detalha o fluxo de *Extract, Transform and Load* (ETL). Ao final, há um resumo explicando o papel dos principais módulos que sustentam o painel e o assistente.