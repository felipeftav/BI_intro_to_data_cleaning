# Introdução à Limpeza de Dados, Análise Exploratória e Machine Learning

Este projeto foi desenvolvido para demonstrar um fluxo de trabalho completo em ciência de dados, cobrindo as etapas de limpeza de dados, análise exploratória de dados (EDA) e modelagem de machine learning. Utiliza um conjunto de dados gerado por computador sobre estudantes, contendo dados demográficos e educacionais.

## Descrição do Dataset

O conjunto de dados, intitulado "Intro to Data Cleaning, EDA, and Machine Learning", contém dados demográficos e educacionais de estudantes. Os nomes foram gerados por computador para garantir a privacidade.

### Aviso de Codificação
O dataset contém nomes da Europa Ocidental e, portanto, requer codificação **ISO-8859-1** para ser lido corretamente.

### Descrição das Colunas
* `fNAME`: Primeiro nome do estudante (String)
* `lNAME`: Sobrenome do estudante (String)
* `Age`: Idade do estudante (Integer)
* `gender`: Gênero do estudante (Categórico: Masculino/Feminino)
* `country`: País de origem (String)
* `residence`: Local de residência atual (String)
* `entryEXAM`: Nota do exame de entrada (Integer)
* `prevEducation`: Nível mais alto de educação anterior (String, por exemplo, High School, Bachelor’s)
* `studyHOURS`: Número de horas de estudo por semestre (Integer)
* `Python`: Nota em Python (Integer, 0-100)
* `DB`: Nota em gestão de banco de dados (Integer, 0-100)

## Estrutura do Projeto

A estrutura de pastas do projeto está organizada da seguinte forma:

* `data/`: Pasta central para todos os dados.
    * `raw/`: Contém os conjuntos de dados originais e **imutáveis**.
    * `processed/`: Armazena dados limpos, transformados ou agregados, prontos para análise.
* `notebooks/`: Contém notebooks Jupyter (`.ipynb`) para EDA, visualização e prototipagem rápida.
* `src/`: Contém scripts Python (`.py`) reutilizáveis e funções. O código pode ser refatorado dos notebooks para esta pasta para torná-lo modular.
* `reports/`: Para os resultados finais, incluindo figuras, gráficos e relatórios escritos.

## Limpeza de Dados

O notebook `students_DC.ipynb` detalha as etapas de limpeza realizadas no conjunto de dados original. As principais transformações incluíram:

1.  **Renomeação de colunas**: Nomes de colunas como `fNAME`, `lNAME`, `Age`, `entryEXAM`, `studyHOURS`, `Python` e `DB` foram renomeados para `first_name`, `last_name`, `age`, `entry_exam`, `study_hours`, `python` e `db`, respectivamente, para um formato mais consistente.
2.  **Tratamento de valores inconsistentes**:
    * A coluna `country` tinha diferentes grafias, como 'Rsa', 'norway' e 'Norge'. Essas foram padronizadas para 'South Africa' e 'Norway'.
    * A coluna `gender` foi padronizada, com 'M', 'F', 'female' e 'male' sendo convertidos para 'Male' e 'Female'.
    * A coluna `residence` teve os valores padronizados de 'BI-Residence', 'BIResidence' e 'BI_Residence' para 'BI Residence'.
    * A coluna `previous_education` foi padronizada para remover erros de digitação e inconsistências, como 'HighSchool', 'Barrrchelors' e 'diploma', que foram convertidos para 'High School', 'Bachelors' e 'Diploma'.
3.  **Tratamento de valores ausentes**: A coluna `python` tinha dois valores ausentes. A mediana da coluna (`81.0`) foi usada para preencher esses valores.
4.  **Remoção de outliers**: O valor discrepante na coluna `python` foi removido para garantir que o modelo de machine learning não fosse afetado por dados incomuns.
5.  **Salvamento do arquivo limpo**: O conjunto de dados final, após a limpeza, foi salvo como `cleaned_bi_dataframe.csv`.

## Análise Exploratória de Dados (EDA)

O notebook `students_EDA.ipynb` explora o conjunto de dados limpo.

### Distribuição de Gênero
O conjunto de dados é composto por 43 estudantes do sexo feminino (60,6%) e 28 do sexo masculino (39,4%).

![Distribuição de Gênero](reports/chart_EDA_2.png)

### Desempenho por Gênero
* **Nota de Python**: A nota média em Python foi ligeiramente superior para estudantes do sexo masculino (80,16) em comparação com estudantes do sexo feminino (79,10).

![Nota Média em Python por Gênero](reports/chart_EDA_3.png)

* **Nota de Banco de Dados**: A nota média em banco de dados foi maior para estudantes do sexo masculino (76,61) do que para estudantes do sexo feminino (66,33).

![Nota Média em DB por Gênero](reports/chart_EDA_4.png)

### Distribuição de Notas
As notas em Python e Banco de Dados (`db`) mostram as seguintes distribuições:
* **Notas de Python**: A nota mínima é 15 e a máxima é 91. A média é 75,85 e a mediana é 81,0.
![Distribuição de Notas em Python](reports/chart_EDA_5.png)

* **Notas de Banco de Dados**: A nota mínima é 30 e a máxima é 100. A média é 69,47 e a mediana é 71,0.
![Distribuição de Notas em Db](reports/chart_EDA_6.png)


## Machine Learning: Regressão Linear

Foram construídos dois modelos de regressão linear para prever as notas de `python` e `db` com base na nota do `entry_exam` e nas `study_hours`.

### Previsão da Nota de Python
* **Intercepto**: -10,60.
* **Coeficiente para `entry_exam`**: 0,17. Para cada ponto de aumento na nota do exame de entrada, a nota prevista em Python aumenta em 0,17 pontos, mantendo as outras variáveis constantes.
* **Coeficiente para `study_hours`**: 0,50. Para cada hora de estudo adicional, a nota prevista em Python aumenta em 0,50 pontos, mantendo as outras variáveis constantes.

### Previsão da Nota de Banco de Dados
* **Intercepto**: 22,40.
* **Coeficiente para `entry_exam`**: 0,67. Para cada ponto de aumento na nota do exame de entrada, a nota prevista em banco de dados aumenta em 0,67 pontos, mantendo as outras variáveis constantes.
* **Coeficiente para `study_hours`**: -0,03. Para cada hora de estudo adicional, a nota prevista em banco de dados diminui em 0,03 pontos, mantendo as outras variáveis constantes.