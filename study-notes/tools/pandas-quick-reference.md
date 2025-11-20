# Pandas Quick Reference

## Português

### Guia Rápido de Pandas

Pandas é a biblioteca principal para manipulação e análise de dados em Python.

#### Importação e Criação

```python
import pandas as pd
import numpy as np

# Criar DataFrame de dicionário
df = pd.DataFrame({
    'nome': ['Ana', 'Bruno', 'Carlos'],
    'idade': [25, 30, 35],
    'cidade': ['SP', 'RJ', 'BH']
})

# Ler de arquivos
df = pd.read_csv('arquivo.csv')
df = pd.read_excel('arquivo.xlsx')
df = pd.read_sql('SELECT * FROM tabela', conexao)
df = pd.read_parquet('arquivo.parquet')
```

#### Exploração Básica

```python
# Informações gerais
df.head()           # Primeiras 5 linhas
df.tail()           # Últimas 5 linhas
df.info()           # Tipos e memória
df.describe()       # Estatísticas descritivas
df.shape            # (linhas, colunas)
df.columns          # Lista de colunas
df.dtypes           # Tipos de dados

# Valores únicos e contagens
df['coluna'].unique()
df['coluna'].value_counts()
df['coluna'].nunique()
```

#### Seleção de Dados

```python
# Selecionar colunas
df['coluna']                    # Uma coluna (Series)
df[['col1', 'col2']]           # Múltiplas colunas (DataFrame)

# Selecionar linhas
df.loc[0]                       # Por label
df.iloc[0]                      # Por posição
df.loc[0:5]                     # Slice por label
df.iloc[0:5]                    # Slice por posição

# Filtros booleanos
df[df['idade'] > 25]
df[(df['idade'] > 25) & (df['cidade'] == 'SP')]
df[df['nome'].isin(['Ana', 'Bruno'])]
df[df['nome'].str.contains('ar', case=False)]
```

#### Limpeza de Dados

```python
# Valores nulos
df.isnull().sum()               # Contar nulos por coluna
df.dropna()                     # Remover linhas com nulos
df.dropna(subset=['col1'])      # Remover nulos em coluna específica
df.fillna(0)                    # Preencher nulos com valor
df.fillna(df.mean())            # Preencher com média

# Duplicatas
df.duplicated().sum()           # Contar duplicatas
df.drop_duplicates()            # Remover duplicatas
df.drop_duplicates(subset=['col1'], keep='first')

# Renomear e remover colunas
df.rename(columns={'old': 'new'})
df.drop(columns=['col1', 'col2'])
df.drop(['col1'], axis=1)
```

#### Transformações

```python
# Criar nova coluna
df['nova'] = df['col1'] + df['col2']
df['categoria'] = df['valor'].apply(lambda x: 'Alto' if x > 100 else 'Baixo')

# Converter tipos
df['idade'] = df['idade'].astype(int)
df['data'] = pd.to_datetime(df['data'])

# String operations
df['nome'] = df['nome'].str.upper()
df['nome'] = df['nome'].str.strip()
df['iniciais'] = df['nome'].str[:2]

# Substituir valores
df['cidade'].replace('SP', 'São Paulo', inplace=True)
df.replace({'SP': 'São Paulo', 'RJ': 'Rio de Janeiro'})
```

#### Agregações e Agrupamento

```python
# Estatísticas básicas
df['idade'].mean()
df['idade'].median()
df['idade'].std()
df['idade'].min()
df['idade'].max()

# Agrupamento
df.groupby('cidade')['idade'].mean()
df.groupby('cidade').agg({
    'idade': ['mean', 'max', 'min'],
    'salario': 'sum'
})

# Pivot tables
df.pivot_table(
    values='vendas',
    index='produto',
    columns='mes',
    aggfunc='sum'
)
```

#### Ordenação

```python
df.sort_values('idade')                          # Ascendente
df.sort_values('idade', ascending=False)         # Descendente
df.sort_values(['cidade', 'idade'])              # Múltiplas colunas
```

#### Junções

```python
# Merge (similar ao JOIN SQL)
pd.merge(df1, df2, on='id')                      # Inner join
pd.merge(df1, df2, on='id', how='left')          # Left join
pd.merge(df1, df2, on='id', how='right')         # Right join
pd.merge(df1, df2, on='id', how='outer')         # Full outer join

# Concatenar
pd.concat([df1, df2])                            # Vertical (linhas)
pd.concat([df1, df2], axis=1)                    # Horizontal (colunas)
```

#### Exportação

```python
df.to_csv('output.csv', index=False)
df.to_excel('output.xlsx', index=False)
df.to_parquet('output.parquet')
df.to_sql('tabela', conexao, if_exists='replace', index=False)
```

---

## English

### Pandas Quick Guide

Pandas is the main library for data manipulation and analysis in Python.

#### Import and Creation

```python
import pandas as pd
import numpy as np

# Create DataFrame from dictionary
df = pd.DataFrame({
    'name': ['Ana', 'Bruno', 'Carlos'],
    'age': [25, 30, 35],
    'city': ['SP', 'RJ', 'BH']
})

# Read from files
df = pd.read_csv('file.csv')
df = pd.read_excel('file.xlsx')
df = pd.read_sql('SELECT * FROM table', connection)
df = pd.read_parquet('file.parquet')
```

#### Basic Exploration

```python
# General information
df.head()           # First 5 rows
df.tail()           # Last 5 rows
df.info()           # Types and memory
df.describe()       # Descriptive statistics
df.shape            # (rows, columns)
df.columns          # Column list
df.dtypes           # Data types

# Unique values and counts
df['column'].unique()
df['column'].value_counts()
df['column'].nunique()
```

#### Data Selection

```python
# Select columns
df['column']                    # One column (Series)
df[['col1', 'col2']]           # Multiple columns (DataFrame)

# Select rows
df.loc[0]                       # By label
df.iloc[0]                      # By position
df.loc[0:5]                     # Slice by label
df.iloc[0:5]                    # Slice by position

# Boolean filters
df[df['age'] > 25]
df[(df['age'] > 25) & (df['city'] == 'SP')]
df[df['name'].isin(['Ana', 'Bruno'])]
df[df['name'].str.contains('ar', case=False)]
```

## Common Operations Cheat Sheet

| Operation | Code |
|-----------|------|
| Read CSV | `pd.read_csv('file.csv')` |
| Write CSV | `df.to_csv('file.csv', index=False)` |
| Filter rows | `df[df['col'] > value]` |
| Select columns | `df[['col1', 'col2']]` |
| Group by | `df.groupby('col').agg({'col2': 'sum'})` |
| Merge | `pd.merge(df1, df2, on='key')` |
| Sort | `df.sort_values('col', ascending=False)` |
| Drop nulls | `df.dropna()` |
| Fill nulls | `df.fillna(0)` |
| Rename columns | `df.rename(columns={'old': 'new'})` |

## Performance Tips

1. **Use vectorized operations** instead of loops
2. **Read only needed columns**: `pd.read_csv('file.csv', usecols=['col1', 'col2'])`
3. **Use categorical data type** for low cardinality strings
4. **Use chunking** for large files: `for chunk in pd.read_csv('file.csv', chunksize=10000)`
5. **Consider Polars or Dask** for very large datasets

## References

- [Pandas Official Documentation](https://pandas.pydata.org/docs/)
- [Pandas User Guide](https://pandas.pydata.org/docs/user_guide/index.html)
- [10 Minutes to Pandas](https://pandas.pydata.org/docs/user_guide/10min.html)
