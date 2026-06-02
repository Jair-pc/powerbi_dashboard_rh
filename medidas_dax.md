# Medidas DAX — Dashboard RH

```DAX
-- Headcount
Headcount Atual =
    CALCULATE (
        DISTINCTCOUNT ( fato_status_mensal[Id_Colaborador] ),
        fato_status_mensal[Status] = "Ativo"
    )

-- Movimentações
Contratacoes Mes =
    CALCULATE ( COUNTROWS ( fato_movimentacao ), fato_movimentacao[TipoEvento] = "Admissao" )

Demissoes Mes =
    CALCULATE ( COUNTROWS ( fato_movimentacao ), fato_movimentacao[TipoEvento] = "Demissao" )

Saldo Movimentacao = [Contratacoes Mes] - [Demissoes Mes]

-- Turnover (KPI clássico de RH)
Turnover Anualizado % =
VAR _demis_12m =
    CALCULATE (
        [Demissoes Mes],
        DATESINPERIOD ( dim_tempo[Date], MAX ( dim_tempo[Date] ), -12, MONTH )
    )
VAR _hc_medio =
    AVERAGEX ( VALUES ( dim_tempo[YearMonth] ), [Headcount Atual] )
RETURN
    DIVIDE ( _demis_12m, _hc_medio )

-- Perfil
Idade Media =
    AVERAGEX (
        FILTER ( dim_colaborador, RELATED ( fato_status_mensal[Status] ) = "Ativo" ),
        DATEDIFF ( dim_colaborador[Data_Nascimento], TODAY (), YEAR )
    )

Tempo Casa Medio (meses) =
    AVERAGEX (
        FILTER ( dim_colaborador, RELATED ( fato_status_mensal[Status] ) = "Ativo" ),
        DATEDIFF ( dim_colaborador[Data_Admissao], TODAY (), MONTH )
    )

-- Distribuição hierárquica
% por Cargo =
    DIVIDE (
        [Headcount Atual],
        CALCULATE ( [Headcount Atual], ALL ( dim_cargo[Cargo] ) )
    )
```
