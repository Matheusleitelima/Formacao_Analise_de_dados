# 📊 Python para Análise de Dados — Guia de Consulta

Repositório de anotações e consultas rápidas sobre fundamentos do Python, configuração de ambiente e manipulação inicial de dados voltados para análise de dados.

---

## 📑 Índice
1. [Ambiente e Ferramentas](#1-ambiente-e-ferramentas)
2. [Primeiro Script e Estrutura de Projetos](#2-primeiro-script-e-estrutura-de-projetos)
3. [Fundamentos do Python](#3-fundamentos-do-python)
4. [Manipulação de Strings](#4-manipulação-de-strings)

---

## 1. Ambiente e Ferramentas

### ☁️ Google Colab (Python na Nuvem)
Ambiente gratuito baseado em nuvem que dispensa instalação local. Ideal para rodar scripts rápidos e conectar diretamente com repositórios do GitHub.

```python
# Clonar repositório do GitHub no ambiente Colab
!git clone -q https://github.com/educadados-aulas/arquivos

import os
import pandas as pd

# Definir caminho base e navegar até o diretório desejado
base = '/content/arquivos/Python_para_Analise_de_Dados/'
os.chdir(base + 'M03_Pandas')

# Ler arquivo CSV
lojas = pd.read_csv('lojas.csv')

# Visualizar as primeiras linhas de colunas específicas (padrão = 5 linhas)
lojas[['loja', 'cidade', 'uf']].head()
```

### 💻 Instalação Local (Anaconda)
1. Baixar e instalar o **Anaconda**.
2. Abrir o **Anaconda Prompt** (terminal).
3. Verificar versões e iniciar o Jupyter Notebook:

```bash
python --version
conda --version
jupyter notebook
```

---

## 2. Primeiro Script e Estrutura de Projetos

### 🔄 Fluxo Básico de uma Análise
Toda análise de dados segue, em geral, quatro etapas fundamentais:
1. **Carregar** os dados (CSV, SQL, Excel, APIs, Nuvem).
2. **Calcular / Tratar** (limpeza, filtros e métricas).
3. **Resumir** (agrupamentos e estatísticas).
4. **Salvar** (exportar tabelas tratadas ou gráficos).

```python
import pandas as pd

# Opção 1: Leitura direta (quando o arquivo está na mesma pasta do script)
df = pd.read_csv('amostra_cupons.csv')

# Opção 2: Armazenando o caminho em uma variável
caminho_cupons = 'dados/brutos/amostra_cupons.csv'
df = pd.read_csv(caminho_cupons)
```

### 📁 Organização Padrão de Pastas
Para manter projetos de dados organizados e reprodutíveis, recomenda-se a seguinte estrutura:

```text
meu_projeto_dados/
│
├── dados/
│   ├── brutos/          # Arquivos originais (nunca alterar diretamente)
│   └── tratados/        # Dados limpos e prontos para análise
│
├── notebooks/           # Notebooks Jupyter (.ipynb) com explorações e scripts
├── src/                 # Scripts Python (.py) com funções reutilizáveis
├── saidas/              # Gráficos, relatórios e tabelas exportadas
│
├── README.md            # Documentação do projeto e instruções de execução
└── requirements.txt     # Lista de bibliotecas e versões utilizadas
```

---

## 3. Fundamentos do Python

### 📦 Variáveis e Tipos de Dados
Variáveis armazenam valores na memória. Os quatro tipos primitivos mais comuns são:

| Tipo | Descrição | Exemplo na Análise de Dados |
| :--- | :--- | :--- |
| `int` | Números inteiros | Quantidade de itens vendidos (`3`) |
| `float` | Números decimais | Preço de produtos, faturamento (`26.53`) |
| `str` | Textos e caracteres | Nome de produtos, cidades (`"Arroz 5kg"`) |
| `bool` | Valores lógicos | Status de atividade, filtros (`True` ou `False`) |

```python
produto = "Arroz 5kg Vale Verde"
preco = 26.53
quantidade = 3
ativo = True

# Verificando os tipos das variáveis
print(type(produto), type(preco))
```

### ➕ Operadores Aritméticos
Usados para cálculos matemáticos:

```python
preco = 10
quantidade = 3

adicao = quantidade + preco          # 13
subtracao = preco - quantidade       # 7
multiplicacao = preco * quantidade   # 30
divisao = preco / quantidade         # 3.3333...
divisao_inteira = preco // quantidade # 3 (descarta as casas decimais)
resto_divisao = 8 % quantidade       # 2 (resto da divisão de 8 por 3)
potencia = preco ** quantidade       # 1000 (10 elevado a 3)
```

### ⚖️ Operadores de Comparação
Retornam sempre um valor booleano (`True` ou `False`):

```python
2 == 2   # Igual a -> True
2 != 3   # Diferente de -> True
3 > 2    # Maior que -> True
3 < 2    # Menor que -> False
3 >= 2   # Maior ou igual a -> True
3 <= 2   # Menor ou igual a -> False
```

### 🧠 Operadores Lógicos
Usados para combinar múltiplas condições (`and`, `or`, `not`):

```python
valor = 120
canal = 'App'
cupom = False

# 'and' exige que ambas as condições sejam verdadeiras
print(valor > 100 and canal == 'App')  # True

# 'or' exige que pelo menos uma condição seja verdadeira
print(valor > 500 or cupom == False)   # True

# 'not' inverte o resultado lógico
print(not canal == 'App')              # False
```

---

## 4. Manipulação de Strings

Na limpeza de dados (*Data Cleaning*), métodos de texto são essenciais para padronizar nomes, corrigir valores monetários e extrair informações.

### 🛠️ Resumo dos Principais Métodos
* `.strip()`: Remove espaços em branco extras no início e no fim do texto.
* `.upper()` / `.lower()` / `.title()`: Altera a capitalização (MAIÚSCULA, minúscula, Primeira Letra Maiúscula).
* `.replace('antigo', 'novo')`: Substitui trechos específicos de texto.
* `.split()`: Quebra o texto em uma lista de palavras/elementos.
* `.startswith('x')`: Verifica se o texto começa com determinado prefixo (`True`/`False`).
* `f'{variavel}'`: *f-strings* permitem inserir variáveis e formatar números dentro de textos.

### 💻 Exemplos Práticos

#### Limpeza e Padronização (`strip`, `upper`, `lower`, `title`)
```python
nome_a = ' maria souza '
nome_b = ' Ana daSilva'

# Removendo espaços das extremidades
print(nome_a.strip())  # 'maria souza'

# Alterando capitalização
print(nome_a.upper())  # ' MARIA SOUZA '
print(nome_a.lower())  # ' maria souza '
print(nome_a.title())  # ' Maria Souza '

# Encadeando métodos (limpa espaços e padroniza capitalização)
print(nome_b.strip().title())  # 'Ana Dasilva'
```

#### Substituição de Caracteres (`replace`)
Muito utilizado para padronizar separadores decimais antes de converter textos em números:
```python
frase_1 = 'Brasil é um pais de reluz'
print(frase_1.replace('de reluz', 'incrivel'))  # 'Brasil é um pais incrivel'

# Trocando ponto por vírgula em valores
valor = 'R$ 25.90'
valor_virgula = valor.replace('.', ',')
print(valor_virgula)  # 'R$ 25,90'
```

#### Quebra de Textos em Listas (`split`)
```python
frase_2 = 'Campina nao tem time para torcer'

# Quebra nos espaços em branco (padrão)
print(frase_2.split())
# Saída: ['Campina', 'nao', 'tem', 'time', 'para', 'torcer']

# Substituindo espaços por hífen
frase_hifen = frase_2.replace(' ', '-')
print(frase_hifen)
# Saída: 'Campina-nao-tem-time-para-torcer'
```

#### Verificação de Prefixo e Formatação (`startswith` e `f-strings`)
```python
nome = 'Maria é bonita'
print(nome.startswith('Ma'))  # True

# Montando mensagens dinâmicas com formatação decimal (.2f)
loja = 'Natal'
receita = 2500.5
print(f'A loja de {loja} teve receita de R$ {receita:.2f}')
# Saída: 'A loja de Natal teve receita de R$ 2500.50'
```
