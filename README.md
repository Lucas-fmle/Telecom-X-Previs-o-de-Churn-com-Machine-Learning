#️⃣ Análise de Churn - Telecom X 🚀

Este projeto aplica técnicas avançadas de ETL (Extract, Transform, Load) e EDA (Exploratory Data Analysis) para identificar os padrões de evasão de clientes (Churn) da operadora Telecom X. O objetivo final é transformar dados brutos em uma base numérica otimizada para modelos de Inteligência Artificial.

🎯 Finalidade do Projeto

O foco principal é responder à pergunta: "Por que nossos clientes estão saindo?".
Através do tratamento de uma base de dados complexa (JSON aninhado), o projeto identifica perfis de risco e oferece recomendações estratégicas para aumentar a retenção e reduzir perdas financeiras.

⚙️ Funcionalidades e Etapas de ETL

O script realiza um ciclo completo de tratamento de dados:
Extração e Normalização: Leitura de arquivos JSON com estruturas em dicionários e conversão para formato tabular (DataFrame).

Limpeza Técnica:
Remoção de registros sem a variável alvo (Churn).

Tratamento de nulos e strings vazias em colunas financeiras.

Padronização de textos (remoção de espaços e conversão para letras minúsculas).

Engenharia de Variáveis (Feature Engineering):
Criação de coluna de consistência financeira (check_total) para validar faturamento.

Cálculo de diferença entre cobrança real e esperada.

Codificação (Encoding):
Transformação de variáveis binárias (Yes/No) em 1/0.
Aplicação de One-Hot Encoding (Dummy variables) para converter categorias como "Tipo de Contrato" e "Método de Pagamento" em colunas numéricas.

Análise Exploratória:
Geração de Heatmap de Correlação para identificar pesos de cada variável.
Visualização de taxas de Churn por categorias críticas.

🛠️ Tecnologias Utilizadas

Linguagem: Python 3.11
Manipulação de Dados: Pandas e Numpy
Visualização de Dados: Seaborn e Matplotlib

📋 Instruções de Uso
1. Preparação do Ambiente
Certifique-se de ter o Python instalado e instale as bibliotecas necessárias:
code
Bash
pip install pandas seaborn matplotlib

3. Execução do Script
Coloque o arquivo de dados TelecomX_Data.json no mesmo diretório do script.

Abra o Jupyter Notebook ou execute o arquivo .py.

O processo de limpeza será executado automaticamente, exibindo o df.info() e df.describe() para validação.

5. Saídas Geradas
Dataset Final: TelecomX_ML_Ready.csv (Base 100% numérica e limpa).

Gráficos: Arquivos .png com os insights visuais para o relatório.

💡 Principais Insights da Análise

Contrato Mensal: É o maior preditor de saída, com churn superior a 40%.
Internet de Fibra: Apresenta churn de 42%, indicando possível insatisfação com preço ou estabilidade.
Método de Pagamento: Clientes que pagam via Electronic Check possuem a maior taxa de evasão (45%).
Retenção: Contratos de 2 anos e tempo de casa superior a 24 meses reduzem drasticamente a chance de cancelamento.
