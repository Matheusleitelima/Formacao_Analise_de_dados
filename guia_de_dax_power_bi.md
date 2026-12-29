# 📘 Guia de DAX (Power BI)

Este documento reúne os principais conceitos, funções e exemplos de **DAX (Data Analysis Expressions)** utilizados no Power BI, organizados do nível básico ao intermediário para consulta rápida.

---

## 📑 Sumário

- [DAX Básico](#dax-básico)
  - [O que é DAX?](#o-que-é-dax)
  - [Coluna Calculada x Medida](#coluna-calculada-x-medida)
  - [Criando uma Tabela de Medidas](#criando-uma-tabela-de-medidas)
  - [Funções de Agregação](#funções-de-agregação)
  - [Funções de Contagem](#funções-de-contagem)
  - [DIVIDE](#divide)
  - [KPIs](#kpis)
  - [BLANK()](#blank)
  - [IF](#if)
- [DAX Intermediário](#dax-intermediário)
  - [Contexto de Linha](#contexto-de-linha)
  - [CALCULATE()](#calculate)
  - [FILTER()](#filter)
  - [Funções Iteradoras (X)](#funções-iteradoras-x)
  - [Modificadores de Filtro (ALL, ALLEXCEPT, ALLSELECTED)](#modificadores-de-filtro)
  - [Inteligência de Tempo](#inteligência-de-tempo)
  - [SELECTEDVALUE() e SWITCH()](#selectedvalue-e-switch)
  - [Títulos Dinâmicos e FORMAT()](#títulos-dinâmicos-e-format)
  - [VAR / RETURN](#var--return)
- [Exercícios Práticos](#exercícios-práticos)
- [Resumo das Funções Mais Utilizadas](#resumo-das-funções-mais-utilizadas)

---

## DAX Básico

### O que é DAX?

**DAX (Data Analysis Expressions)** é a linguagem de fórmulas do Power BI utilizada para criar:

- Medidas
- Colunas Calculadas
- Tabelas Calculadas
- KPIs
- Indicadores

---

### Coluna Calculada x Medida

#### Coluna Calculada
- Calculada linha por linha
- Fica armazenada no modelo (consome memória RAM)
- Usa **Contexto de Linha**
- É recalculada apenas durante a atualização dos dados

```dax
Valor Imposto =
fVendas[Valor_Total] * 0.10
```

#### Medida
- Calculada somente quando utilizada em um visual (CPU em tempo de execução)
- Não fica armazenada fisicamente no modelo
- Usa **Contexto de Filtro**
- Muito mais leve e performática que colunas calculadas

```dax
Valor Líquido =
SUM(fVendas[Valor_Liquido])
```

---

### Criando uma Tabela de Medidas

Para manter o modelo organizado, recomenda-se centralizar todas as medidas em uma única tabela:

1. Acesse **Página Inicial → Inserir Dados**
2. Crie uma tabela vazia chamada `Medidas`
3. Salve todas as suas medidas dentro dela e, opcionalmente, exclua a coluna vazia após criar a primeira medida.

---

### Funções de Agregação

#### `SUM`
Soma os valores de uma coluna.
```dax
Valor Líquido =
SUM(fVendas[Valor_Liquido])
```

#### `MIN`
Retorna o menor valor de uma coluna.
```dax
Menor Venda =
MIN(fVendas[Valor_Liquido])
```

#### `MAX`
Retorna o maior valor de uma coluna.
```dax
Maior Venda =
MAX(fVendas[Valor_Liquido])
```

#### `AVERAGE`
Calcula a média aritmética de uma coluna.
```dax
Média Quantidade =
AVERAGE(fVendas[Quantidade])
```

---

### Funções de Contagem

#### `COUNT`
Conta apenas células que contêm números ou datas.
```dax
Total Vendas =
COUNT(fVendas[ID_Venda])
```

#### `COUNTA`
Conta todos os valores não vazios (textos, números, etc.).
```dax
Clientes =
COUNTA(dClientes[Nome])
```

#### `DISTINCTCOUNT`
Conta valores distintos (únicos).
```dax
Clientes Distintos =
DISTINCTCOUNT(dClientes[Nome])
```

#### `COUNTROWS`
Conta o total de linhas de uma tabela.
```dax
Total Vendas =
COUNTROWS(fVendas)
```

---

### `DIVIDE`

Realiza divisões de forma segura, evitando erros de divisão por zero.

*Forma comum (não recomendada):*
```dax
Ticket Médio =
[Vendas Valor Líquido] / [Vendas Quantidade]
```

*Forma recomendada:*
```dax
Ticket Médio =
DIVIDE(
    [Vendas Valor Líquido],
    [Vendas Quantidade],
    0
)
```

---

### KPIs

**KPI (Key Performance Indicator)** são indicadores-chave de desempenho utilizados para tomada de decisão. Exemplos comuns:
- Receita
- Ticket Médio
- Quantidade Vendida
- Lucro
- Margem

---

### `BLANK()`

Retornado quando não existe valor para o contexto avaliado. Para substituir o valor vazio por zero, pode-se somar `+ 0`.

```dax
Vendas 2026 =
CALCULATE(
    [Valor Líquido],
    dCalendario[Ano] = 2026
) + 0
```

---

### `IF`

Executa um teste lógico.

**Sintaxe:** `IF(condição, valor_se_verdadeiro, valor_se_falso)`

```dax
Classificação =
IF(
    [Valor Líquido] > 50000,
    "Alta",
    "Baixa"
)
```

---

## DAX Intermediário

### Contexto de Linha

Ocorre quando uma expressão é avaliada linha a linha (comum em colunas calculadas ou funções iteradoras).

```dax
Valor Imposto =
fVendas[Valor_Total] * 0.10
```

---

### `CALCULATE()`

É a função mais importante do DAX (utilizada em mais de 90% das medidas avançadas). Ela avalia uma expressão em um **contexto de filtro modificado**.

**Sintaxe:**
```dax
CALCULATE(
    <expressão>,
    <filtro_1>,
    <filtro_2>, ...
)
```

**Exemplos práticos:**
```dax
Vendas Online =
CALCULATE(
    [Valor Líquido],
    fVendas[Canal_Venda] = "Online"
)
```

```dax
Vendas Ceará =
CALCULATE(
    [Valor Líquido],
    dClientes[Estado] = "CE"
)
```

---

### `FILTER()`

Permite criar filtros personalizados mais complexos (retorna uma tabela filtrada).

```dax
Vendas Altas =
CALCULATE(
    [Valor Líquido],
    FILTER(
        fVendas,
        fVendas[Valor_Liquido] > 5000
    )
)
```

---

### Funções Iteradoras (X)

Executam um cálculo linha a linha em uma tabela e, ao final, aplicam a agregação correspondente.

#### `SUMX`
Ideal quando não existe uma coluna pronta de receita.
```dax
Receita =
SUMX(
    fVendas,
    fVendas[Quantidade] * fVendas[Valor_Unitario]
)
```

#### `AVERAGEX`
```dax
Ticket Médio =
AVERAGEX(
    fVendas,
    fVendas[Quantidade] * fVendas[Valor_Unitario]
)
```

#### `COUNTX`
```dax
Vendas com Valor =
COUNTX(
    fVendas,
    IF(
        fVendas[Canal_Venda] = "Online",
        1
    )
)
```

#### `MAXX`
```dax
Maior Receita =
MAXX(
    fVendas,
    fVendas[Quantidade] * fVendas[Valor_Unitario]
)
```

#### `MINX`
```dax
Menor Receita =
MINX(
    fVendas,
    fVendas[Quantidade] * fVendas[Valor_Unitario]
)
```

---

### Modificadores de Filtro

#### `ALL()`
Remove todos os filtros da tabela ou coluna especificada. Muito utilizado para calcular percentuais sobre o total geral.
```dax
Receita Geral =
CALCULATE(
    [Receita],
    ALL(fVendas)
)
```

#### `ALLEXCEPT()`
Remove todos os filtros da tabela, **exceto** os das colunas informadas.
```dax
Receita Estado =
CALCULATE(
    [Receita],
    ALLEXCEPT(
        dClientes,
        dClientes[Estado]
    )
)
```

#### `ALLSELECTED()`
Respeita segmentações de dados, filtros de página e de relatório, mas ignora o contexto interno do visual.
```dax
% Total =
DIVIDE(
    SUM(Vendas[Valor]),
    CALCULATE(
        SUM(Vendas[Valor]),
        ALLSELECTED(Vendas[Produto])
    )
)
```

---

### Inteligência de Tempo

> **Pré-requisito:** É obrigatório possuir uma tabela calendário (`dCalendario`) marcada como tabela de datas no modelo.

#### `SAMEPERIODLASTYEAR()`
Retorna o mesmo período do ano anterior.
```dax
Vendas Ano Anterior =
CALCULATE(
    [Valor Líquido],
    SAMEPERIODLASTYEAR(dCalendario[Date])
)
```

#### `DATEADD()`
Desloca um conjunto de datas para frente ou para trás.
```dax
Vendas Mês Anterior =
CALCULATE(
    [Quantidade],
    DATEADD(dCalendario[Date], -1, MONTH)
)
```
*Exemplo para 50 dias anteriores:*
```dax
DATEADD(dCalendario[Date], -50, DAY)
```

#### `TOTALYTD()` (Year-to-Date)
Calcula o acumulado do ano até a data atual do contexto.
```dax
YTD Valor =
TOTALYTD(
    [Valor Líquido],
    dCalendario[Date]
)
```

#### `TOTALMTD()` (Month-to-Date)
Calcula o acumulado do mês até a data atual do contexto.
```dax
MTD Valor =
TOTALMTD(
    [Valor Líquido],
    dCalendario[Date]
)
```

#### Acumulado Total (Running Total)
Acumulado contínuo que não reinicia ao trocar de ano ou mês.
```dax
Acumulado =
CALCULATE(
    [Valor Líquido],
    FILTER(
        ALL(dCalendario),
        dCalendario[Date] <= MAX(dCalendario[Date])
    )
)
```

#### `YoY` (Year over Year)
Crescimento percentual em relação ao mesmo período do ano anterior.
```dax
Crescimento YoY =
DIVIDE(
    [Valor Líquido] - [Vendas Ano Anterior],
    [Vendas Ano Anterior]
)
```

#### `MoM` (Month over Month)
Crescimento percentual em relação ao mês anterior.
```dax
Crescimento MoM =
DIVIDE(
    [Valor Líquido] - [Vendas Mês Anterior],
    [Vendas Mês Anterior]
)
```

---

### `SELECTEDVALUE()` e `SWITCH()`

#### `SELECTEDVALUE()`
Captura o valor único selecionado pelo usuário no contexto (com valor alternativo opcional).
```dax
Produto Selecionado =
SELECTEDVALUE(
    dProdutos[Nome_Produto],
    "Outros Cursos"
)
```

#### `SWITCH()`
Substitui múltiplos `IF` aninhados de forma limpa.
```dax
Categoria =
SWITCH(
    SELECTEDVALUE(dProdutos[Categoria]),
    "Cursos", "Presencial",
    "Mentoria", "Individual",
    "Formação", "Presencial",
    "Workshop", "Online",
    "Outros"
)
```

#### `SWITCH(TRUE())`
Ideal para avaliação de faixas e intervalos numéricos.
```dax
Classificação =
SWITCH(
    TRUE(),
    [Valor Líquido] < 5000, "Baixa",
    [Valor Líquido] < 50000, "Média",
    [Valor Líquido] < 100000, "Alta",
    "Muito Alta"
)
```

---

### Títulos Dinâmicos e `FORMAT()`

#### Títulos Dinâmicos
Use a medida criada na propriedade **fx (formatação condicional)** do título do visual.
```dax
Título =
"Vendas da categoria: " &
SELECTEDVALUE(
    dProdutos[Categoria],
    "Todas as Categorias"
)
```

#### `FORMAT()`
Converte um valor em texto com a máscara especificada.
```dax
FORMAT(
    [Valor Líquido] / 1000000,
    "0.0"
) & " Mi"
```

---

### `VAR` / `RETURN`

Permite declarar variáveis para melhorar a legibilidade, manutenção e performance da medida.

```dax
Lucro =
VAR Receita = [Valor Líquido]
VAR Custo = SUM(fVendas[Custo_Total])
RETURN
    Receita - Custo
```

---

## Exercícios Práticos

### Questão 01 — Soma de Quantidades
```dax
Total Quantidade =
SUM(Vendas[Quantidade])
```

### Questão 02 — Maior Salário
```dax
Maior Salário =
MAX(Funcionarios[Salário])
```

### Questão 03 — Total de Funcionários
```dax
Total Funcionários =
COUNTROWS(Funcionarios)
```

### Questão 04 — Ticket Médio Simples
```dax
Ticket Médio =
AVERAGE(Vendas[Valor])
```

### Questão 05 — Produtos Distintos
```dax
Produtos Distintos =
DISTINCTCOUNT(Vendas[Produto])
```

### Questão 06 — Ordenação de Faixa Etária
**Objetivo:** Criar Idade, Faixa Etária e Ordem da Faixa (via Power Query ou DAX).

```dax
Ordem Faixa =
SWITCH(
    TRUE(),
    Funcionarios[Idade] <= 20, 1,
    Funcionarios[Idade] <= 29, 2,
    Funcionarios[Idade] <= 39, 3,
    Funcionarios[Idade] <= 49, 4,
    Funcionarios[Idade] <= 59, 5,
    6
)
```
> **Configuração no Power BI:** Vá em **Modelagem → Classificar por Coluna**, selecione `Faixa Etária` e classifique por `Ordem Faixa`.

### Questão 07 — Total de Vendas
```dax
Total Vendas =
COUNTROWS(Vendas)
```

### Questão 08 — Vendas com Quantidade >= 30
```dax
Vendas Qtde >= 30 =
CALCULATE(
    COUNTROWS(Vendas),
    Vendas[Quantidade] >= 30
)
```

### Questão 09 — Receita Total (Iteradora)
```dax
Receita Total =
SUMX(
    Vendas,
    Vendas[Valor] * Vendas[Quantidade]
)
```

### Questão 10 — Percentual de Funcionários Ativos
```dax
% Funcionários Ativos =
DIVIDE(
    CALCULATE(
        COUNTROWS(Funcionarios),
        Funcionarios[Status] = "Ativo"
    ),
    COUNTROWS(Funcionarios),
    0
)
```

### Questão 11 — Média Salarial de Ativos
```dax
Média Salário Ativos =
CALCULATE(
    AVERAGE(Funcionarios[Salário]),
    Funcionarios[Status] = "Ativo"
)
```

### Questão 12 — Classificação de Receita
```dax
Classificação Receita =
SWITCH(
    TRUE(),
    [Receita Total] > 1000000, "Alta",
    [Receita Total] > 500000, "Média",
    "Baixa"
)
```

### Questão 13 — Receita Total Geral
```dax
Receita Total Geral =
CALCULATE(
    [Receita Total],
    ALL(Vendas)
)
```

### Questão 14 — Crescimento Receita % (YoY)
**Objetivo:** Calcular o crescimento percentual da receita do mês em relação ao mesmo mês do ano anterior ($\text{Receita do mês} \div \text{Receita do mesmo mês do ano anterior} - 1$), utilizando `VAR`, `SAMEPERIODLASTYEAR` e `DIVIDE`, exibido em uma matriz por mês.

```dax
Crescimento receita % =
VAR receitaAtual =
    CALCULATE(
        SUM(Lancamentos[valor]),
        Categorias[tipo] = "Receita"
    )
VAR receitaAnterior =
    CALCULATE(
        SUM(Lancamentos[valor]),
        Categorias[tipo] = "Receita",
        SAMEPERIODLASTYEAR(Calendario[data])
    )
RETURN
    DIVIDE(
        receitaAtual - receitaAnterior,
        receitaAnterior
    )
```

---

## Resumo das Funções Mais Utilizadas

| Categoria | Funções |
| :--- | :--- |
| **Agregação** | `SUM`, `AVERAGE`, `MIN`, `MAX` |
| **Contagem** | `COUNT`, `COUNTA`, `COUNTROWS`, `DISTINCTCOUNT` |
| **Iteradoras** | `SUMX`, `AVERAGEX`, `COUNTX`, `MAXX`, `MINX` |
| **Contexto** | `CALCULATE`, `FILTER` |
| **Filtros** | `ALL`, `ALLEXCEPT`, `ALLSELECTED` |
| **Tempo** | `DATEADD`, `SAMEPERIODLASTYEAR`, `TOTALYTD`, `TOTALMTD` |
| **Lógicas** | `IF`, `SWITCH`, `SWITCH(TRUE())` |
| **Utilidades** | `DIVIDE`, `FORMAT`, `SELECTEDVALUE`, `VAR`, `RETURN` |