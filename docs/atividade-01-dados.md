## Atividade 01 - Caracterização e avaliação inicial dos dados do projeto

>   
>   
> PGCOMP / UFBA - Sistemas Inteligentes Orientados a Dados - 2026.2  
> Aluna: Giselly Alves Reis   
> Professor: Maycon Peixoto  
>  

### 1. Fonte de Dados

Amostra utilizada: Amostra estatística de 1% das bases CAGED (ME), PNAD Contínua (IBGE) e CNPJ (Receita Federal) cobrindo o período de 2020 a 2026.

### 2. Caracterização da fonte

- Origem: Ministério da Economia, IBGE e Receita Federal.  
- Forma de acesso: Extração via API do datalake público Base dos Dados utilizando SQL e Python.  
- Formato e estrutura: Dados tabulares relacionais, salvos localmente em formato .parquet.  
- Dimensão: Amostra de 1%.  
- Periodicidade: CAGED é mensal, PNAD é trimestral, CNPJ é atualizado mensalmente.  
- Restrições: Dados públicos e anonimizados, não contêm informações sensíveis ou sigilosas. 

### 3. Avaliação inicial da qualidade

- Valores ausentes: A PNAD apresenta muitos valores nulos (NaN) na coluna de rendimento (vd4019) para informais que não declararam renda.  
- Inconsistências, campos relevantes não disponíveis: A base de CNPJ não possui dados demográficos do empreendedor (gênero, instrução), limitando o cruzamento socioeconômico neste recorte. 
- Duplicidades: Não foram encontradas duplicidades de chaves primárias na amostra, mas há transições repetidas de uma mesma pessoa na PNAD ao longo dos trimestres.

### 4. Dicionário mínimo de dados
Campos relevantes para a decisão ou ação que o sistema pretende apoiar.


| Campo | Significado | Tipo | Exemplo | Observação / problema |
| --- | --- | --- | --- | --- |
| `cbo_2002` | Código da ocupação formal do trabalhado | String | "623120" | Padrão do CAGED. Exige tabela de conversão para cruzar com os dados da PNAD. |
| `saldo_movimentacao` | Saldo de contratação (1) ou demissão (-1) | Inteiro | -1 | Métrica principal do CAGED para medir o crescimento ou declínio de vagas. |
| `salario_mensal` | Remuneração mensal do trabalhador formal | Float | 1804.0 | Presente no CAGED. Não abrange a renda de informais ou faturamento de PJs. |
| `v4010` | Código da ocupação principal do IBGE | String | "5121" | Padrão da PNAD. Incompatível diretamente com o CBO e o CNAE. |
| `vd4009` | Posição na ocupação (Empregado, Conta própria) | Categoria | "Trabalhador por conta própria" | Variável da PNAD essencial para isolar trabalhadores informais e autônomos. |
| `vd4019` | Rendimento mensal efetivo do trabalho | Float | 2500.00 | Variável da PNAD. Apresenta alta incidência de valores nulos (NaN) para informais que não declaram renda. |
| `natureza_juridica` | Código de constituição jurídica da empresa | String | "2135" | Usado na base de CNPJ para filtrar exclusivamente os registros de MEI. |
| `cnae_fiscal_principal` | Código da atividade econômica principal | String | "6204000" | Base CNPJ. Identifica o setor do negócio do MEI, mas não descreve a tarefa ou profissão exata do indivíduo. |


### 5. Análise exploratória reproduzível
[data-exploration](../notebooks/data-exploration.ipynb)

### 6. Síntese técnica

