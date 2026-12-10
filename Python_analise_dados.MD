# 📊 Python para Análise de Dados

Este repositório contém anotações práticas sobre configuração de ambiente, manipulação de diretórios e leitura de dados utilizando **Python** e a biblioteca **Pandas**.

---

## ☁️ 1. Google Colab (Python na Nuvem)

O Google Colab permite executar códigos Python diretamente no navegador, sem necessidade de instalação local.

### Clonando repositórios e navegando entre pastas
Para acessar arquivos hospedados no GitHub e configurar o diretório de trabalho:

```python
# Clonar o repositório do GitHub de forma silenciosa (-q)
!git clone -q https://github.com/educadados-aulas/arquivos

# Importar bibliotecas necessárias
import os
import pandas as pd

# Definir o caminho base e alterar o diretório de trabalho
base = '/content/arquivos/Python_para_Analise_de_Dados/'
os.chdir(base + 'M03_Pandas')

# Ler o arquivo CSV
lojas = pd.read_csv('lojas.csv')

# Visualizar colunas específicas (o método .head() traz 5 linhas por padrão)
lojas[['loja', 'cidade', 'uf']].head()
```

> **💡 Dica:** Caso queira visualizar uma quantidade diferente de linhas, basta passar o número desejado como argumento, por exemplo: `.head(10)`.

---

## 💻 2. Instalação Local (Anaconda e Jupyter)

Para rodar os scripts localmente no seu computador, recomenda-se a distribuição **Anaconda**.

### Passo a passo de instalação:
1. Baixar o instalador do **Anaconda**.
2. Realizar a instalação padrão.
3. Abrir o **Anaconda Prompt** (terminal).
4. Iniciar o ambiente do **Jupyter Notebook**.

### Comandos úteis no terminal:
```bash
# Verificar a versão do Python instalada
python --version

# Verificar a versão do gerenciador Conda
conda --version

# Iniciar o servidor do Jupyter Notebook no navegador
jupyter notebook
```

---

## 🚀 3. Estrutura de um Script de Análise

Todo fluxo básico de análise de dados segue quatro etapas fundamentais:
1. **Carregar** os dados (de arquivos locais, GitHub, bancos SQL, nuvem, etc.).
2. **Calcular** e tratar as informações.
3. **Resumir** os resultados (estatísticas, agrupamentos).
4. **Salvar** os dados processados ou visualizações.

### Exemplos de Carregamento de Dados

#### Opção A: Via GitHub (Nuvem/Colab)
```python
# Clonar o repositório
!git clone -q https://github.com/educadados-aulas/arquivos
```

#### Opção B: Via Diretório Local (Computador)
Se o arquivo já estiver baixado na sua máquina, utilize o caminho direto da pasta:

```python
# Importar a biblioteca Pandas
import pandas as pd

# Abrir o DataFrame diretamente
df = pd.read_csv('amostra_cupons.csv')
```

#### Opção C: Armazenando o caminho em uma variável (Boa prática)
Para deixar o código mais limpo e organizado, você pode salvar o caminho do arquivo em uma variável antes de fazer a leitura:

```python
import pandas as pd

# Definir o caminho do arquivo
caminho_cupons = 'caminho/para/o/arquivo/amostra_cupons.csv'

# Carregar o DataFrame usando a variável
df = pd.read_csv(caminho_cupons)
```
# Estrutura de Projetos de Análise de Dados

Uma boa organização de diretórios facilita a manutenção, a reprodutibilidade e o compartilhamento da análise. Dentro da pasta raiz do projeto, recomenda-se a seguinte estrutura:

```text
projeto_analise/
├── dados/
│   ├── brutos/          # Arquivos originais sem nenhuma alteração
│   └── tratados/        # Dados limpos e prontos para análise
├── notebooks/           # Jupyter Notebooks com explorações, comandos e scripts
├── src/                 # Scripts Python (.py) com funções reutilizáveis
├── saidas/              # Gráficos, tabelas exportadas e relatórios finais
├── README.md            # Documentação do projeto e instruções de execução
└── requirements.txt     # Lista de bibliotecas e dependências utilizadas
