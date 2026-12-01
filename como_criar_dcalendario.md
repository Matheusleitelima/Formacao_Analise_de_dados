# 📅 Criação da Tabela Dimensão Calendário (`dCalendario`)

Este documento descreve como criar uma tabela dimensão de tempo dinâmica (`dCalendario`) no **Power BI** utilizando linguagem **DAX**. 

A tabela é gerada automaticamente com base no intervalo de datas (mínima e máxima) existente na tabela fato de vendas (`fVendas`).

---

## 💻 Código DAX

Para criar a tabela, vá até a guia **Modelagem** > **Nova Tabela** no Power BI Desktop e cole o código abaixo:

```dax
dCalendario = 
VAR DataMin = MIN(fVendas[data_venda])
VAR DataMax = MAX(fVendas[data_venda])

RETURN
    ADDCOLUMNS(
        CALENDAR(DataMin, DataMax),
        "Ano", YEAR([Date]),
        "Mes num", MONTH([Date]),
        "Mes Abrev", FORMAT([Date], "MMM"),
        "Dia", DAY([Date]),
        "Dia da semana", FORMAT([Date], "ddd")
    )
```

---

## 🔍 Explicação da Estrutura

* **Variáveis (`VAR`):**
  * `DataMin`: Captura a data mais antiga registrada na coluna `data_venda` da tabela `fVendas`.
  * `DataMax`: Captura a data mais recente registrada na coluna `data_venda` da tabela `fVendas`.
* **`CALENDAR(DataMin, DataMax)`:** Gera uma coluna contínua chamada `[Date]` contendo todos os dias entre a data inicial e a data final.
* **`ADDCOLUMNS(...)`:** Adiciona colunas calculadas auxiliares para facilitar a filtragem e visualização nos relatórios:
  * **Ano:** Extrai o ano numérico (ex: `2026`).
  * **Mes num:** Extrai o número do mês de 1 a 12 (útil para ordenar os meses cronologicamente).
  * **Mes Abrev:** Retorna o nome abreviado do mês (ex: `Jan`, `Fev`, `Mar`).
  * **Dia:** Extrai o dia do mês de 1 a 31.
  * **Dia da semana:** Retorna o nome abreviado do dia da semana (ex: `Seg`, `Ter`, `Qua`).

---

## ⚙️ Boas Práticas Pós-Criação

1. **Marcar como tabela de data:** Clique com o botão direito na tabela `dCalendario` > *Marcar como tabela de data* e selecione a coluna `[Date]`.
2. **Ordenação de Mês:** Selecione a coluna `Mes Abrev`, vá na guia *Ferramentas de coluna* > *Classificar por coluna* e escolha `Mes num` (isso evita que os meses fiquem em ordem alfabética nos gráficos).
3. **Relacionamento:** Conecte a coluna `dCalendario[Date]` com a coluna `fVendas[data_venda]` na exibição de modelo (relacionamento `1:*`).