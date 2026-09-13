## Atividade 02 - Implementação do pipeline inicial de dados
> Aluna: Giselly Alves Reis

### 1. Definição da Entrada

*   **Fonte utilizada:** Extração via datalake Base dos Dados (Novo CAGED e PNAD Contínua). A base de CNPJ foi descartada nesta etapa para focar na unificação de bases com granularidade em nível de indivíduo/ocupação.
*   **Formato de entrada:** Arquivos tabulares locais (`caged_amostra.parquet` e `pnad_amostra.parquet`).
*   **Volume processado nesta versão:** Amostra combinada das duas bases (aprox. 2,6 milhões do CAGED e 108 mil da PNAD).
*   **Campos relevantes:** `codigo_ocupacao` (unificando CBO e ocupação do IBGE), `rendimento_mensal` (unificando salário formal e renda declarada), `saldo_movimentacao`, `posicao_ocupacao` e `fonte_dado`.

### 2. Definição da Transformação
O processamento aplicado ao dado tabular de entrada consiste nas seguintes etapas sequenciais:

1.  **Leitura e Identificação:** Carregamento dos arquivos e criação da coluna `fonte_dado` ('CAGED' ou 'PNAD') para rastreabilidade.
2.  **Padronização de Nomenclatura:** Renomeação de colunas díspares (`cbo_2002` e `ocupacao_codigo` para `codigo_ocupacao`; `salario_mensal` para `rendimento_mensal`) para permitir a concatenação vertical.
3.  **Limpeza e Filtros:** Remoção de registros nulos no campo essencial (`codigo_ocupacao`) e conversão de valores anômalos de renda (menores ou iguais a zero) para nulos (`NaN`), preservando a linha para análise de transição ocupacional.
4.  **Geração de Saída:** Exportação da base unificada e validada pronta para uso.

### 3. Implementação
[pipeline-dados](../notebooks/pipeline-dados.ipynb)

### 4. Validações Implementadas
O pipeline executa três verificações obrigatórias sobre o conjunto de dados unificado:
1.  **Existência de campos obrigatórios:** Verifica se a coluna `codigo_ocupacao` não possui valores ausentes.
2.  **Presença de atributos necessários:** Confirma se as colunas estruturais mínimas para análise ('fonte_dado', 'ano', 'codigo_ocupacao', 'rendimento_mensal', 'saldo_movimentacao', 'grau_instrucao') existem no dataframe consolidado.
3.  **Validade de valores numéricos:** Assegura que nenhum rendimento mensal negativo passou pelos filtros de limpeza.

### 5. Evidência de Execução

```text
[*] Registros recebidos na entrada: 2679393
[*] Transformações concluídas. Registros descartados: 62248

[OK] Validação 1: Todos os registros possuem código de ocupação.
[OK] Validação 2: Colunas estruturais essenciais ['fonte_dado', 'ano', 'codigo_ocupacao', 'rendimento_mensal', 'saldo_movimentacao', 'grau_instrucao'] estão presentes.
[OK] Validação 3: Nenhum rendimento negativo detectado na base estruturada.

[*] --- Resumo da Execução do Pipeline ---
    -> Total de registros processados na entrada: 2679393
    -> Total de registros descartados na limpeza: 62248
    -> Total de registros produzidos e salvos: 2617145
    -> Arquivo salvo em: ../data.parquet
```

### 6. Atualização da Arquitetura

A camada de "Pipeline" foi ajustada para centralizar as fontes díspares em um único Dataframe consolidado. A decisão técnica de descartar temporariamente a base de CNPJ ocorreu devido à assimetria na granularidade (CNPJ avalia empresas, enquanto CAGED e PNAD focam no indivíduo e sua ocupação). A arquitetura agora flui da camada Raw (arquivos separados) para uma camada Trusted (tabela única, padronizada e unificada).

### 7. Registro de Decisão

A implementação do pipeline revelou que unificar os dados facilita a análise geral, mas expõe problemas de normalização: o conceito de "renda" é tratado de forma diferente em cada base. Além disso, percebeu-se que remover as linhas com renda zerada ou nula (frequentes na PNAD) destruiria dados valiosos sobre a ocupação em si. Decidiu-se, portanto, limpar apenas a variável de rendimento, preservando a observação do trabalhador para a contagem de tendências ocupacionais.