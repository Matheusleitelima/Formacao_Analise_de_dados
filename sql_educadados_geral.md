# SQL Essencial — EducaDados

> **Objetivo:** reunir os principais comandos, conceitos e boas práticas de consulta SQL para revisão rápida e consulta durante estudos e projetos de análise de dados (Formação Analista de Dados | EducaDados).

---

## Sumário

1. [Fundamentos de Consulta SQL](#1-fundamentos-de-consulta-sql)
2. [Selecionar Tabelas e Colunas (`SELECT` e `FROM`)](#2-selecionar-tabelas-e-colunas-select-e-from)
3. [`DISTINCT`: Resultados sem Duplicidade](#3-distinct-resultados-sem-duplicidade)
4. [Alias (`AS`): Nomes Temporários](#4-alias-as-nomes-temporários)
5. [`ORDER BY`: Ordenar Resultados](#5-order-by-ordenar-resultados)
6. [Filtros e Operadores](#6-filtros-e-operadores)
7. [Funções de Agregação](#7-funções-de-agregação)
8. [`GROUP BY` e `HAVING`: Agrupamentos](#8-group-by-e-having-agrupamentos)
9. [Métricas de Negócio](#9-métricas-de-negócio)
10. [`JOIN`s e Relacionamentos](#10-joins-e-relacionamentos)
11. [`UNION` e Consolidação de Dados](#11-union-e-consolidação-de-dados)
12. [Ordem de Execução SQL](#12-ordem-de-execução-sql)
13. [Exemplos Combinados](#13-exemplos-combinados)
14. [Resumo Geral dos Comandos](#14-resumo-geral-dos-comandos)
15. [Erros Comuns e Boas Práticas](#15-erros-comuns-e-boas-práticas)

---

## 1. Fundamentos de Consulta SQL

SQL (*Structured Query Language*) é a linguagem padrão usada para consultar e manipular dados em bancos relacionais.

Uma consulta pode ser pensada em três partes fundamentais:

1. **O que quero consultar?** — colunas ou expressões depois de `SELECT`.
2. **De qual tabela vêm os dados?** — tabela indicada em `FROM`.
3. **Quais condições e regras aplicar?** — por exemplo, `WHERE`, `GROUP BY`, `ORDER BY` e outros comandos.

Exemplo básico:

```sql
SELECT *
FROM aulas;
```

- `SELECT`: define o que será exibido.
- `*`: seleciona todas as colunas.
- `FROM`: indica a tabela de origem.
- `aulas`: nome da tabela.
- `;`: encerra a instrução SQL em muitos ambientes.

> **Boa prática:** use `SELECT *` para explorar uma tabela durante o aprendizado. Em consultas recorrentes ou profissionais, prefira selecionar apenas as colunas necessárias.

---

## 2. Selecionar Tabelas e Colunas (`SELECT` e `FROM`)

### Consultar todas as colunas

```sql
SELECT *
FROM aulas;
```

### Consultar uma coluna específica

```sql
SELECT instrutor
FROM cursos;
```

### Consultar várias colunas

```sql
SELECT curso_id, nome_curso, instrutor
FROM cursos;
```

**Por que selecionar apenas o necessário?**
- Deixa o resultado mais fácil de ler.
- Evita trazer dados desnecessários.
- Reduz o volume de dados transferidos e melhora o desempenho da consulta.

---

## 3. `DISTINCT`: Resultados sem Duplicidade

Use `DISTINCT` para retornar combinações únicas dos valores selecionados.

```sql
-- Listar instrutores sem repetição
SELECT DISTINCT instrutor
FROM cursos;

-- Listar cidades distintas
SELECT DISTINCT cidade
FROM alunos;
```

**Atenção:** se você selecionar mais de uma coluna, o `DISTINCT` elimina linhas repetidas considerando a combinação de **todas** as colunas selecionadas:

```sql
SELECT DISTINCT cidade, uf
FROM alunos;
```

Isso retorna combinações únicas de `cidade` e `uf`, e não necessariamente cidades únicas isoladamente.

---

## 4. Alias (`AS`): Nomes Temporários

Um *alias* é um nome temporário dado a uma coluna ou tabela durante a consulta para tornar o resultado mais claro.

### Alias para colunas

```sql
SELECT
    categoria_id AS id_categoria,
    nome_categoria AS categoria
FROM categorias_curso;
```

*(Em muitos bancos, a palavra `AS` é opcional para aliases simples, mas mantê-la melhora a legibilidade).*

### Alias para tabelas

```sql
SELECT cat.categoria_id, cat.nome_categoria
FROM categorias_curso AS cat;
```

`cat` funciona como um apelido para a tabela `categorias_curso`. Aliases de tabela são essenciais em consultas com `JOIN`, quando duas ou mais tabelas participam da consulta.

> **Compatibilidade:** para evitar diferenças entre bancos, prefira aliases sem espaços, utilizando *snake_case* (ex: `total_pedidos`).

---

## 5. `ORDER BY`: Ordenar Resultados

`ORDER BY` organiza as linhas retornadas com base em uma ou mais colunas.

- `ASC`: ordem crescente (padrão, se omitido).
- `DESC`: ordem decrescente.

```sql
-- Ordenar por data mais recente
SELECT *
FROM alunos
WHERE uf = 'RJ'
ORDER BY data_cadastro DESC;

-- Ordenar por carga horária, da maior para a menor
SELECT *
FROM cursos
ORDER BY carga_horaria_horas DESC;

-- Ordenar por mais de uma coluna
SELECT nome_curso, instrutor, preco
FROM cursos
ORDER BY instrutor ASC, preco DESC;
```

No último exemplo, o banco ordena primeiro pelo instrutor (A–Z) e, dentro de cada instrutor, ordena pelo preço do maior para o menor.

---

## 6. Filtros e Operadores

### 6.1 `WHERE`: Filtrar linhas

`WHERE` retorna somente as linhas que satisfazem uma condição.

```sql
SELECT *
FROM alunos
WHERE uf = 'RJ';

-- Filtrar registros ativos (supondo coluna numérica/booleana)
SELECT *
FROM alunos
WHERE ativo = 1;
```

> **Atenção à tipagem:** textos usam aspas simples (`'RJ'`); números não usam aspas (`10`). Booleanos e datas podem variar conforme o banco de dados.

### 6.2 Operadores de comparação

| Operador | Significado |
|---|---|
| `=` | Igual a |
| `<>` ou `!=` | Diferente de |
| `>` | Maior que |
| `<` | Menor que |
| `>=` | Maior ou igual a |
| `<=` | Menor ou igual a |

Exemplo:

```sql
SELECT *
FROM cursos
WHERE preco > 900;
```

### 6.3 `AND`, `OR` e `NOT`: Operadores lógicos

- `AND` (**E**): todas as condições devem ser verdadeiras.
- `OR` (**OU**): pelo menos uma condição deve ser verdadeira.
- `NOT` (**NÃO**): nega/inverte uma condição.

```sql
-- AND: todas as condições verdadeiras
SELECT *
FROM matriculas
WHERE status = 'Ativa'
  AND canal = 'TikTok';

-- OR: qualquer uma das condições verdadeira
SELECT *
FROM matriculas
WHERE status = 'Ativa'
   OR canal = 'TikTok'
   OR curso_id = 10;

-- NOT: negar condições
SELECT *
FROM matriculas
WHERE NOT (status = 'Ativa')
  AND NOT (canal = 'TikTok');
```

> **Pegadinha:** use parênteses quando combinar `AND` e `OR` na mesma consulta para deixar a precedência lógica explícita.

### 6.4 `BETWEEN`: Intervalo de valores

`BETWEEN` verifica se um valor está dentro de um intervalo, **incluindo os limites**.

```sql
SELECT *
FROM acessos
WHERE dispositivo = 'Celular'
  AND data_acesso BETWEEN '2025-12-24' AND '2025-12-31';
```

**Importante para datas com horário (`DATETIME` / `TIMESTAMP`):** o limite final `'2025-12-31'` representa a meia-noite (`00:00:00`) do dia 31. Para incluir o dia inteiro de 31/12, prefira um intervalo semiaberto:

```sql
SELECT *
FROM acessos
WHERE dispositivo = 'Celular'
  AND data_acesso >= '2025-12-24'
  AND data_acesso <  '2026-01-01';
```

### 6.5 `IN` e `NOT IN`: Lista de valores

- `IN`: o valor pertence à lista especificada.
- `NOT IN`: o valor não pertence à lista especificada.

```sql
SELECT *
FROM acessos
WHERE dispositivo IN ('Celular', 'Tablet');

SELECT *
FROM acessos
WHERE dispositivo NOT IN ('Celular', 'Tablet');
```

> **Atenção:** a presença de `NULL` dentro da lista de um `NOT IN` pode fazer a consulta não retornar nenhum resultado.

### 6.6 `LIKE`: Buscar padrões de texto

`LIKE` localiza textos que correspondam a um padrão. O caractere `%` representa zero ou mais caracteres, e `_` representa exatamente um caractere.

| Padrão | O que procura |
|---|---|
| `'Power BI%'` | Texto que começa com `Power BI` |
| `'%Power BI'` | Texto que termina com `Power BI` |
| `'%Power BI%'` | Texto que contém `Power BI` em qualquer posição |
| `'_A%'` | Segundo caractere é `A`, seguido de qualquer sequência |

```sql
SELECT *
FROM cursos
WHERE nome_curso LIKE '%Power BI%';
```

*(Nota: a diferenciação entre maiúsculas e minúsculas depende do SGBD e da collation configurada).*

### 6.7 `NULL`: Valores ausentes ou desconhecidos

`NULL` não é zero, texto vazio (`''`) ou a palavra `'NULL'`. Representa um valor ausente ou desconhecido.

```sql
-- Encontrar instrutores sem valor informado
SELECT *
FROM cursos
WHERE instrutor IS NULL;

-- Encontrar instrutores com valor informado
SELECT *
FROM cursos
WHERE instrutor IS NOT NULL;
```

> **Regra de ouro:** nunca use `= NULL` ou `<> NULL`. Use sempre `IS NULL` ou `IS NOT NULL`.

---

## 7. Funções de Agregação

Funções de agregação resumem vários registros em um único resultado para gerar indicadores.

| Função | Para que serve | Exemplo |
|---|---|---|
| `SUM()` | Soma valores | `SUM(valor_total)` |
| `MAX()` | Retorna o maior valor (ou data mais recente) | `MAX(valor_total)` |
| `MIN()` | Retorna o menor valor (ou data mais antiga) | `MIN(valor_total)` |
| `AVG()` | Calcula a média (ignora `NULL`) | `AVG(valor_total)` |
| `COUNT(*)` | Conta todas as linhas | `COUNT(*)` |
| `COUNT(coluna)` | Conta valores não `NULL` da coluna | `COUNT(id_pedido)` |
| `COUNT(DISTINCT coluna)` | Conta valores únicos não `NULL` da coluna | `COUNT(DISTINCT id_cliente)` |

### Exemplos individuais

```sql
-- Soma
SELECT SUM(valor_total) AS total_pedidos
FROM pedidos
WHERE data_pedido >= '2026-01-01'
  AND data_pedido <  '2027-01-01';

-- Maior e menor valor
SELECT 
    MAX(valor_total) AS maior_pedido,
    MIN(valor_total) AS menor_pedido
FROM pedidos;

-- Média
SELECT AVG(valor_total) AS ticket_medio
FROM pedidos;

-- Contagens
SELECT 
    COUNT(*) AS total_linhas,
    COUNT(valor_total) AS total_valores_preenchidos,
    COUNT(DISTINCT id_cliente) AS total_clientes_unicos
FROM pedidos;
```

### Combinando agregações na mesma consulta

```sql
SELECT
    MAX(data_pedido) AS pedido_mais_recente,
    MIN(data_pedido) AS pedido_mais_antigo,
    SUM(valor_total) AS total_vendido,
    AVG(valor_total) AS ticket_medio
FROM pedidos;
```

---

## 8. `GROUP BY` e `HAVING`: Agrupamentos

### `GROUP BY` — Agrupar dados

Agrupa registros com valores iguais para permitir cálculos de agregação por categoria.

```sql
SELECT
    descricao,
    SUM(valor_usd) AS total_despesas
FROM despesas
GROUP BY descricao
ORDER BY total_despesas DESC;
```

### `WHERE` + `GROUP BY`

O `WHERE` filtra as linhas **antes** de os grupos serem formados.

```sql
SELECT
    metodo_pagamento,
    SUM(valor) AS total_pago
FROM pagamentos
WHERE status_pagamento = 'aprovado'
  AND data_pagamento BETWEEN '2025-01-01' AND '2025-12-31'
GROUP BY metodo_pagamento
ORDER BY total_pago DESC;
```

### `HAVING` — Filtrar agrupamentos

O `HAVING` filtra os resultados **depois** do agrupamento, permitindo aplicar condições sobre funções de agregação.

```sql
SELECT
    metodo_pagamento,
    SUM(valor) AS total_pago
FROM pagamentos
WHERE status_pagamento = 'aprovado'
GROUP BY metodo_pagamento
HAVING SUM(valor) > 200000000
ORDER BY total_pago DESC;
```

### Comparativo: `WHERE` vs. `HAVING`

| `WHERE` | `HAVING` |
|---|---|
| Filtra registros individuais (linhas) | Filtra grupos consolidados |
| Executado **antes** do `GROUP BY` | Executado **depois** do `GROUP BY` |
| Não aceita funções de agregação (`SUM`, `COUNT`) | Permite filtrar usando funções de agregação |

---

## 9. Métricas de Negócio

Consultas práticas utilizadas para responder a perguntas de negócio e gerar KPIs:

### Pedidos e clientes por status

```sql
SELECT
    status,
    COUNT(id_pedido) AS quantidade_pedidos,
    COUNT(DISTINCT id_cliente) AS clientes_unicos,
    SUM(valor_total) AS faturamento_total,
    AVG(valor_total) AS ticket_medio
FROM pedidos
GROUP BY status
ORDER BY quantidade_pedidos DESC;
```

### Análise por moeda

```sql
SELECT
    codigo_moeda,
    COUNT(id_pedido) AS quantidade_pedidos,
    SUM(valor_total) AS valor_pedidos,
    AVG(valor_total) AS ticket_medio
FROM pedidos
GROUP BY codigo_moeda;
```

> **Atenção:** nunca some valores de moedas diferentes na mesma métrica sem antes convertê-los para uma moeda de referência.

### Receita e volume mensal em reais (BRL)

```sql
SELECT
    YEAR(data_pedido) AS ano,
    MONTH(data_pedido) AS mes,
    COUNT(id_pedido) AS quantidade_pedidos,
    SUM(valor_total) AS receita_total
FROM pedidos
WHERE codigo_moeda = 'BRL'
GROUP BY
    YEAR(data_pedido),
    MONTH(data_pedido)
ORDER BY receita_total DESC;
```

---

## 10. `JOIN`s e Relacionamentos

Os `JOIN`s combinam colunas de diferentes tabelas utilizando chaves relacionadas.

### Chaves de Relacionamento

- **PK — Primary Key (Chave Primária):** identifica exclusivamente cada registro de uma tabela. Não permite valores duplicados nem `NULL`.
- **FK — Foreign Key (Chave Estrangeira):** coluna que referencia a chave primária de outra tabela para criar um vínculo.

**Exemplo de estrutura (Relacionamento 1:N — um cliente pode ter vários pedidos):**

*Tabela `clientes`:*

| id_cliente (PK) | nome |
|---|---|
| 1 | João |
| 2 | Maria |

*Tabela `pedidos`:*

| id_pedido (PK) | id_cliente (FK) | valor |
|---|---|---|
| 101 | 1 | 250 |
| 102 | 1 | 180 |
| 103 | 2 | 350 |

### Tipos de `JOIN`

#### `INNER JOIN`
Retorna **somente** os registros que possuem correspondência em ambas as tabelas.

```sql
SELECT
    c.nome,
    p.id_pedido,
    p.valor
FROM clientes AS c
INNER JOIN pedidos AS p
    ON c.id_cliente = p.id_cliente;
```

#### `LEFT JOIN`
Retorna **todos** os registros da tabela à esquerda (`clientes`) e os correspondentes da tabela à direita (`pedidos`). Quando não há correspondência, os campos da direita retornam `NULL`.

```sql
SELECT
    c.nome,
    p.id_pedido
FROM clientes AS c
LEFT JOIN pedidos AS p
    ON c.id_cliente = p.id_cliente;
```

#### `RIGHT JOIN`
Retorna **todos** os registros da tabela à direita e os correspondentes da tabela à esquerda.

```sql
SELECT
    c.nome,
    p.id_pedido
FROM clientes AS c
RIGHT JOIN pedidos AS p
    ON c.id_cliente = p.id_cliente;
```

#### `FULL OUTER JOIN`
Retorna **todos** os registros das duas tabelas, havendo correspondência ou não.

```sql
SELECT
    c.nome,
    p.id_pedido
FROM clientes AS c
FULL OUTER JOIN pedidos AS p
    ON c.id_cliente = p.id_cliente;
```

---

## 11. `UNION` e Consolidação de Dados

O operador `UNION` combina o conjunto de resultados de duas ou mais consultas `SELECT` em uma única tabela resultante, empilhando as linhas umas abaixo das outras.

### Exemplo prático

Consolidando clientes e funcionários em uma única listagem de contatos:

```sql
SELECT nome, email, 'cliente' AS tipo
FROM Clientes

UNION

SELECT nome, email, 'funcionario' AS tipo
FROM Funcionarios;
```

> **Nota:** no exemplo acima, criamos uma coluna literal chamada `tipo` para identificar a tabela de origem de cada registro após a unificação.

### Regras principais do `UNION`

1. **Quantidade de colunas:** todas as consultas `SELECT` envolvidas devem retornar exatamente o mesmo número de colunas.
2. **Estrutura definida pela primeira consulta:** os nomes das colunas e os tipos de dados da tabela final são determinados pela primeira instrução `SELECT`.
3. **Compatibilidade de tipos:** as colunas correspondentes em cada `SELECT` devem possuir tipos de dados compatíveis entre si (texto com texto, número com número) e estar na mesma ordem.
4. **Remoção de duplicatas:** por padrão, o `UNION` remove linhas duplicadas. Caso queira manter todos os registros (incluindo repetidos), utilize `UNION ALL`.

---

## 12. Ordem de Execução SQL

Embora escrevamos a consulta começando pelo `SELECT`, o banco de dados processa as cláusulas na seguinte ordem lógica:

1. `FROM` — Identifica a(s) tabela(s) base.
2. `JOIN` — Relaciona e cruza as tabelas.
3. `WHERE` — Filtra as linhas individuais.
4. `GROUP BY` — Agrupa os dados filtrados.
5. `HAVING` — Filtra os grupos formados.
6. `SELECT` — Seleciona colunas, aplica aliases e calcula expressões/agregações.
7. `DISTINCT` — Remove linhas duplicadas do resultado.
8. `ORDER BY` — Ordena o resultado final.
9. `LIMIT` / `TOP` — Limita a quantidade de registros exibidos.

**Exemplo de estrutura completa:**

```sql
SELECT
    coluna,
    SUM(valor) AS total
FROM tabela
INNER JOIN outra_tabela
    ON tabela.id = outra_tabela.id
WHERE condicao = 'valor'
GROUP BY coluna
HAVING SUM(valor) > 100
ORDER BY total DESC
LIMIT 10;
```

---

## 13. Exemplos Combinados

### Exemplo 1 — Cursos caros com instrutor informado

```sql
SELECT
    nome_curso,
    instrutor,
    preco,
    carga_horaria_horas
FROM cursos
WHERE instrutor IS NOT NULL
  AND preco > 900
ORDER BY preco DESC;
```

### Exemplo 2 — Quantidade de matrículas ativas

```sql
SELECT COUNT(*) AS matriculas_ativas
FROM matriculas
WHERE status = 'Ativa';
```

### Exemplo 3 — Resumo financeiro de pedidos em 2026

```sql
SELECT
    COUNT(*) AS quantidade_pedidos,
    SUM(valor_total) AS valor_total,
    AVG(valor_total) AS valor_medio,
    MAX(valor_total) AS maior_pedido,
    MIN(valor_total) AS menor_pedido
FROM pedidos
WHERE data_pedido >= '2026-01-01'
  AND data_pedido <  '2027-01-01';
```

---

## 14. Resumo Geral dos Comandos

| Comando / Cláusula | Para que serve |
|---|---|
| `SELECT` | Define as colunas ou cálculos a exibir |
| `FROM` | Define a tabela principal da consulta |
| `DISTINCT` | Remove linhas duplicadas do resultado |
| `AS` | Cria um nome temporário (*alias*) para coluna ou tabela |
| `WHERE` | Filtra linhas com base em condições |
| `AND` / `OR` / `NOT` | Combina ou nega condições lógicas |
| `BETWEEN` | Filtra valores dentro de um intervalo inclusivo |
| `IN` / `NOT IN` | Filtra valores pertencentes (ou não) a uma lista |
| `LIKE` | Busca padrões de texto usando `%` e `_` |
| `IS NULL` / `IS NOT NULL` | Verifica valores ausentes ou preenchidos |
| `ORDER BY` | Ordena os resultados (`ASC` ou `DESC`) |
| `SUM()` | Soma valores numéricos |
| `MAX()` / `MIN()` | Retorna o maior ou menor valor/data |
| `AVG()` | Calcula a média aritmética |
| `COUNT()` | Conta registros, valores não nulos ou únicos |
| `GROUP BY` | Agrupa registros para cálculos por categoria |
| `HAVING` | Filtra grupos após a agregação |
| `INNER JOIN` | Retorna apenas registros com correspondência nas duas tabelas |
| `LEFT JOIN` | Retorna todos da tabela à esquerda + correspondências da direita |
| `RIGHT JOIN` | Retorna todos da tabela à direita + correspondências da esquerda |
| `FULL OUTER JOIN` | Retorna todos os registros de ambas as tabelas |
| `UNION` / `UNION ALL` | Empilha resultados de múltiplas consultas (sem ou com duplicatas) |

---

## 15. Erros Comuns e Boas Práticas

- **Ortografia:** atenção para escrever `DISTINCT` corretamente (e não `DISTICT`).
- **Aspas:** use aspas simples para textos (`status = 'Ativa'`) e não use aspas em números (`curso_id = 10`).
- **Nulos:** nunca compare com `= NULL`; use sempre `IS NULL` ou `IS NOT NULL`.
- **Intervalos de data:** lembre-se de que `BETWEEN` inclui os limites e que datas com horário exigem cuidado com a meia-noite (`00:00:00`) do dia final.
- **Precedência lógica:** utilize parênteses ao misturar `AND` e `OR` no `WHERE`.
- **Performance e clareza:** evite `SELECT *` em ambientes produtivos; selecione apenas as colunas necessárias e dê nomes claros aos aliases (`total_pedidos`, `ticket_medio`).
- **Portabilidade:** confira pequenas variações de sintaxe conforme o SGBD utilizado (PostgreSQL, MySQL, SQL Server, SQLite, BigQuery, etc.).

---

> **Dica de estudo:** pratique cada comando isoladamente em tabelas pequenas. Em seguida, combine `JOIN`, `WHERE`, `GROUP BY`, `HAVING` e `ORDER BY` para responder a perguntas reais de negócio.