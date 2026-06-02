# Dashboard de Recursos Humanos — Power BI

Indicadores de pessoas: **contratações, headcount, demissões e turnover**, com estrutura hierárquica por áreas e cargos.

---

## Objetivo

Painel que o RH pode usar todo mês pra responder:
- Qual o **headcount** atual? Por área? Por nível?
- Quantas **contratações** e **demissões** no mês? **Turnover** anualizado?
- Qual a **idade média**, **tempo de casa médio**?
- **Pirâmide hierárquica** — quantos diretores, gerentes, analistas, juniores?

---

## Dataset

- Cadastro de colaboradores (admissões, demissões, área, cargo, salário)
- **Período:** simulado para cobrir 2-3 anos completos

---

## Stack

| Camada | Tecnologia |
|--------|-----------|
| Design | Figma |
| ETL    | Power Query M |
| Modelo | Estrela: fato_movimentacao + dim_colaborador + dim_area + dim_cargo + dim_tempo |
| Analítico | DAX |
| Visual | Power BI Desktop |

---

## Medidas DAX principais

```DAX
Headcount Atual =
    CALCULATE (
        DISTINCTCOUNT ( fato_movimentacao[Id_Colaborador] ),
        fato_movimentacao[Status] = "Ativo"
    )

Contratacoes Mes = CALCULATE ( COUNTROWS ( fato_movimentacao ), fato_movimentacao[TipoEvento] = "Admissao" )
Demissoes Mes    = CALCULATE ( COUNTROWS ( fato_movimentacao ), fato_movimentacao[TipoEvento] = "Demissao" )

Turnover Anualizado % =
VAR _demis_12m =
    CALCULATE (
        [Demissoes Mes],
        DATESINPERIOD ( dim_tempo[Date], MAX ( dim_tempo[Date] ), -12, MONTH )
    )
VAR _headcount_medio =
    AVERAGEX ( VALUES ( dim_tempo[YearMonth] ), [Headcount Atual] )
RETURN
    DIVIDE ( _demis_12m, _headcount_medio )
```

Ver [`medidas_dax.md`](medidas_dax.md) para o conjunto completo.

---

## Power Query — pegadinha do "estado atual"

A fonte tem 1 linha por evento (admissão/demissão). Pra calcular headcount, faço uma **tabela calculada** que enumera os meses e marca ativo/inativo de cada colaborador em cada mês:

```DAX
fato_status_mensal =
    SUMMARIZECOLUMNS (
        dim_tempo[YearMonth],
        dim_colaborador[Id_Colaborador],
        "Status", IF (
            dim_colaborador[Data_Admissao] <= MAX ( dim_tempo[Date] )
                && ( ISBLANK ( dim_colaborador[Data_Demissao] )
                     || dim_colaborador[Data_Demissao] > MAX ( dim_tempo[Date] ) ),
            "Ativo",
            "Inativo"
        )
    )
```

---

## Autor

**Jair Pereira da Silva Júnior** — Analista de Dados
GitHub: [@Jair-pc](https://github.com/Jair-pc) · [Portfólio](https://github.com/Jair-pc/portfolio_site)
