# 📦 Pipeline de ETL e API para Gestão de Inventário Industrial - Projeto DIO/TOTVS

# 👋 Introdução

Este projeto foi desenvolvido pensando em alguém que está aprendendo ETL e APIs pela primeira vez.

A ideia é mostrar de forma simples como:

1. Criar dados simulando um estoque industrial;
2. Salvar esses dados em um arquivo CSV;
3. Fazer um processo ETL;
4. Armazenar os dados em um banco;
5. Criar uma API para consultar essas informações.

Tudo utilizando Python.

---

# 🎯 Objetivo do Projeto

O projeto simula um pequeno sistema de inventário industrial.

Imagine uma fábrica que possui peças armazenadas e precisa:

- Controlar quantidade;
- Saber o valor total do estoque;
- Disponibilizar essas informações para outros sistemas.

O pipeline faz exatamente isso.

---

# 🧠 O que é ETL?

ETL significa:

| Sigla | Significado |
|---|---|
| E | Extract (Extrair) |
| T | Transform (Transformar) |
| L | Load (Carregar) |

---

# 📌 Explicando de Forma Simples

## Extract (Extração)

Pegamos os dados de algum lugar.

Exemplo:
- CSV
- Excel
- Banco de dados
- Sistema industrial

---

## Transform (Transformação)

Tratamos os dados.

Exemplo:
- Corrigir valores;
- Criar novas colunas;
- Fazer cálculos;
- Limpar informações.

---

## Load (Carregamento)

Salvamos os dados processados em algum local.

Exemplo:
- Banco de dados;
- Data Warehouse;
- Dashboard;
- API.

---

# 🛠️ Tecnologias Utilizadas

| Tecnologia | Função |
|---|---|
| Python | Linguagem principal |
| Pandas | Manipulação de dados |
| DuckDB | Banco de dados analítico |
| FastAPI | Construção da API |
| Uvicorn | Servidor da API |
| asyncio | Execução assíncrona |
| nest_asyncio | Compatibilidade com Google Colab |

---

# 📂 Estrutura do Projeto

```text
Projeto
│
├── dados_brutos.csv
├── data_warehouse.db
└── pipeline_de_etl_e_api_para_gestão_de_inventário_industrial.py
```

# 🏗️ Estrutura do Projeto

O fluxo do sistema funciona assim:

```text
Dados Simulados
       ↓
Arquivo CSV
       ↓
ETL
       ↓
DuckDB
       ↓
API FastAPI
       ↓
Endpoint /pecas

---

# 🚀 Passo a Passo do Código

---

# 1️⃣ Instalando as Dependências

```python
!pip install duckdb fastapi uvicorn nest-asyncio
```

## O que esse comando faz?

Instala todas as bibliotecas necessárias para o projeto funcionar.

### Bibliotecas instaladas

| Biblioteca | Objetivo |
|---|---|
| duckdb | Banco de dados |
| fastapi | Criação da API |
| uvicorn | Servidor da API |
| nest-asyncio | Compatibilidade com Colab |

---

# 2️⃣ Importando as Bibliotecas

```python
import pandas as pd
import random
import duckdb
```

## Explicando cada import

### pandas

Usado para:

- Ler arquivos CSV;
- Criar tabelas;
- Manipular dados.

---

### random

Usado para gerar números aleatórios.

---

### duckdb

Usado para conectar e salvar dados no banco.

---

# 3️⃣ Gerando os Dados do Estoque

```python
dados = [{
    "id_codigo": f"COMP-{i}",
    "quantidade": random.randint(1, 10),
    "preco_unitario": 50.0
} for i in range(10)]
```

---

# 🧠 O que está acontecendo aqui?

O sistema cria automaticamente peças fictícias para simular um estoque industrial.

---

# 📌 Exemplo gerado

```python
[
 {'id_codigo': 'COMP-0', 'quantidade': 7, 'preco_unitario': 50.0},
 {'id_codigo': 'COMP-1', 'quantidade': 3, 'preco_unitario': 50.0}
]
```

---

# 4️⃣ Criando o Arquivo CSV

```python
pd.DataFrame(dados).to_csv("dados_brutos.csv", index=False)
```

---

# 🧠 O que isso faz?

Transforma os dados em um arquivo CSV.

---

# 📂 Arquivo criado

```text
dados_brutos.csv
```

---

# 📌 Exemplo do CSV

```text
id_codigo,quantidade,preco_unitario
COMP-0,7,50
COMP-1,3,50
```

---

# 🔄 Processo ETL

Agora começa o ETL.

---

# 5️⃣ EXTRACT — Extração dos Dados

```python
df = pd.read_csv("dados_brutos.csv")
```

---

# 🧠 O que acontece aqui?

O Python lê o arquivo CSV e carrega os dados em memória.

A variável:

```python
df
```

vira uma tabela manipulável pelo Pandas.

---

# 📌 Exemplo

| id_codigo | quantidade | preco_unitario |
|---|---|---|
| COMP-0 | 7 | 50 |
| COMP-1 | 3 | 50 |

---

# 6️⃣ TRANSFORM — Transformação dos Dados

```python
df["valor_total"] = df["quantidade"] * df["preco_unitario"]
```

---

# 🧠 O que isso faz?

Cria uma nova coluna chamada:

```text
valor_total
```

---

# 📌 Regra aplicada

```text
valor_total = quantidade × preco_unitario
```

---

# 📌 Resultado

| quantidade | preco_unitario | valor_total |
|---|---|---|
| 7 | 50 | 350 |
| 3 | 50 | 150 |

---

# 7️⃣ LOAD — Salvando no Banco de Dados

```python
conn = duckdb.connect("data_warehouse.db")
```

---

# 🧠 O que isso faz?

Cria/conecta em um banco chamado:

```text
data_warehouse.db
```

---

# Salvando os dados

```python
conn.execute("CREATE TABLE IF NOT EXISTS fato_vendas AS SELECT * FROM df")
```

---

# 🧠 Explicação

| Comando | Função |
|---|---|
| CREATE TABLE | Cria tabela |
| IF NOT EXISTS | Evita recriar |
| SELECT * FROM df | Pega todos os dados |

---

# 📌 Resultado

## Banco criado

```text
data_warehouse.db
```

## Tabela criada

```text
fato_vendas
```

---

# 🌐 Construção da API REST

Agora os dados serão disponibilizados via API.

---

# 8️⃣ Criando a API

```python
from fastapi import FastAPI

app = FastAPI()
```

---

# 🧠 O que é API?

Uma API permite que outros sistemas acessem seus dados.

Exemplo:

```text
Sistema → API → Banco de Dados
```

---

# 9️⃣ Criando a Rota `/pecas`

```python
@app.get("/pecas")
```

---

# 🧠 O que isso significa?

Quando alguém acessar:

```text
/pecas
```

a função abaixo será executada.

---

# 🔟 Função da API

```python
def listar_pecas():
```

Essa função:

1. Conecta no banco;
2. Busca os dados;
3. Retorna em JSON.

---

# 1️⃣1️⃣ Consultando o Banco

```python
dados = conn.execute("SELECT * FROM fato_vendas").fetchall()
```

---

# 🧠 Tradução simples

```text
"Pegue todos os dados da tabela fato_vendas"
```

---

# 1️⃣2️⃣ Convertendo para JSON

```python
resultado = [dict(zip(colunas, linha)) for linha in dados]
```

---

# 🧠 Por que isso é necessário?

APIs normalmente trabalham com JSON.

---

# 📌 Exemplo JSON

```json
{
  "dados": [
    {
      "id_codigo": "COMP-0",
      "quantidade": 7,
      "preco_unitario": 50.0,
      "valor_total": 350.0
    }
  ]
}
```

---

# 🚀 Inicializando o Servidor

```python
config = uvicorn.Config(app, host="127.0.0.1", port=8000)
server = uvicorn.Server(config)
asyncio.create_task(server.serve())
```

---

# 🧠 O que isso faz?

Liga a API localmente na porta:

```text
http://127.0.0.1:8000
```

---

# 🌐 Endpoint disponível

```text
http://127.0.0.1:8000/pecas
```

---

# 🧪 Testando a API

```python
cliente_simulado = TestClient(app)
resposta = cliente_simulado.get("/pecas")
```

---

# 🧠 O que isso faz?

Simula um navegador acessando a API.

---

# 📌 Resultado esperado

```json
{
  "dados": [
    {
      "id_codigo": "COMP-0",
      "quantidade": 7,
      "preco_unitario": 50.0,
      "valor_total": 350.0
    }
  ]
}
```

---

# ▶️ Como Executar o Projeto

## 1. Instale as dependências

```bash
pip install pandas duckdb fastapi uvicorn nest-asyncio
```

---

## 2. Execute o arquivo Python

```bash
python pipeline.py
```

---

# 📊 Conceitos Aprendidos

Este projeto ensina:

## Python

- Listas;
- Dicionários;
- Loops;
- Funções.

---

## Engenharia de Dados

- ETL;
- Processamento de dados;
- Data Warehouse.

---

## Backend

- API REST;
- FastAPI;
- JSON.

---

## Banco de Dados

- DuckDB;
- SQL;
- Persistência de dados.

---

# 🚀 Melhorias Futuras

Você pode evoluir o projeto adicionando:

- CRUD completo;
- PostgreSQL;
- Docker;
- Deploy em nuvem;
- Dashboard Power BI;
- Autenticação JWT;
- Apache Airflow;
- Integração com sistemas industriais reais.

---

# 📚 Conclusão

Este projeto demonstra um pipeline completo de dados utilizando Python.

Mesmo sendo simples, ele representa conceitos reais usados profissionalmente em:

- Engenharia de Dados;
- Sistemas Industriais;
- APIs REST;
- Backend;
- Data Warehouse.

É um excelente primeiro projeto para aprender ETL e APIs na prática.
