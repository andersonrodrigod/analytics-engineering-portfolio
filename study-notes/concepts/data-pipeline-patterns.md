# Data Pipeline Patterns

## Português

### ETL vs ELT

#### ETL (Extract, Transform, Load)
- **Extração**: Coleta de dados de fontes diversas
- **Transformação**: Processamento e limpeza dos dados ANTES do carregamento
- **Carregamento**: Inserção dos dados transformados no destino

**Vantagens**:
- Dados já chegam limpos no destino
- Menor carga no sistema de destino
- Melhor para volumes menores de dados

**Desvantagens**:
- Transformações podem ser lentas
- Menos flexibilidade para análises ad-hoc
- Requer mais recursos no processo intermediário

#### ELT (Extract, Load, Transform)
- **Extração**: Coleta de dados de fontes diversas
- **Carregamento**: Inserção dos dados BRUTOS no destino
- **Transformação**: Processamento dentro do data warehouse/lake

**Vantagens**:
- Carregamento rápido
- Aproveita poder de processamento do data warehouse
- Maior flexibilidade para transformações
- Ideal para cloud data warehouses (BigQuery, Snowflake)

**Desvantagens**:
- Requer data warehouse robusto
- Dados brutos precisam de governança adequada

### Batch vs Stream Processing

#### Batch Processing
- Processa dados em lotes em intervalos específicos
- Exemplos: jobs diários, processamento noturno
- Ferramentas: Apache Spark, dbt, SQL scheduled jobs

**Quando usar**:
- Dados não requerem atualização em tempo real
- Processamento complexo e intensivo
- Análises históricas

#### Stream Processing
- Processa dados em tempo real conforme chegam
- Latência muito baixa (segundos ou menos)
- Ferramentas: Apache Kafka, Apache Flink, Spark Streaming

**Quando usar**:
- Necessidade de dados em tempo real
- Detecção de fraudes
- Monitoramento em tempo real
- Notificações instantâneas

### Data Pipeline Best Practices

1. **Idempotência**: Pipeline deve produzir mesmo resultado se executado múltiplas vezes
2. **Monitoramento**: Sempre adicionar logs e alertas
3. **Data Quality**: Validações em cada etapa
4. **Documentação**: Documentar fontes, transformações e destinos
5. **Versionamento**: Usar controle de versão para código de pipeline
6. **Testing**: Testes unitários e de integração
7. **Error Handling**: Tratamento adequado de erros e retry logic

### Exemplo de Pipeline com Python

```python
import pandas as pd
from datetime import datetime

def extract_data(source_path):
    """Extrai dados da fonte"""
    return pd.read_csv(source_path)

def transform_data(df):
    """Aplica transformações"""
    # Limpar dados
    df = df.dropna()
    
    # Adicionar timestamp de processamento
    df['processed_at'] = datetime.now()
    
    # Outras transformações
    df['revenue'] = df['quantity'] * df['price']
    
    return df

def load_data(df, destination):
    """Carrega dados no destino"""
    df.to_sql('sales', destination, if_exists='append', index=False)

def run_pipeline(source, destination):
    """Executa pipeline completo"""
    print("Starting ETL pipeline...")
    
    # Extract
    raw_data = extract_data(source)
    print(f"Extracted {len(raw_data)} records")
    
    # Transform
    clean_data = transform_data(raw_data)
    print(f"Transformed {len(clean_data)} records")
    
    # Load
    load_data(clean_data, destination)
    print("Pipeline completed successfully!")

# Executar
if __name__ == "__main__":
    run_pipeline('data/raw/sales.csv', 'postgresql://localhost/warehouse')
```

---

## English

### ETL vs ELT

#### ETL (Extract, Transform, Load)
- **Extract**: Data collection from various sources
- **Transform**: Data processing and cleaning BEFORE loading
- **Load**: Inserting transformed data into destination

**Advantages**:
- Data arrives clean at destination
- Lower load on destination system
- Better for smaller data volumes

**Disadvantages**:
- Transformations can be slow
- Less flexibility for ad-hoc analyses
- Requires more intermediate process resources

#### ELT (Extract, Load, Transform)
- **Extract**: Data collection from various sources
- **Load**: Inserting RAW data into destination
- **Transform**: Processing within data warehouse/lake

**Advantages**:
- Fast loading
- Leverages data warehouse processing power
- Greater transformation flexibility
- Ideal for cloud data warehouses (BigQuery, Snowflake)

**Disadvantages**:
- Requires robust data warehouse
- Raw data needs proper governance

### Batch vs Stream Processing

#### Batch Processing
- Processes data in batches at specific intervals
- Examples: daily jobs, overnight processing
- Tools: Apache Spark, dbt, SQL scheduled jobs

**When to use**:
- Data doesn't require real-time updates
- Complex and intensive processing
- Historical analyses

#### Stream Processing
- Processes data in real-time as it arrives
- Very low latency (seconds or less)
- Tools: Apache Kafka, Apache Flink, Spark Streaming

**When to use**:
- Need for real-time data
- Fraud detection
- Real-time monitoring
- Instant notifications

### Data Pipeline Best Practices

1. **Idempotency**: Pipeline should produce same result if run multiple times
2. **Monitoring**: Always add logs and alerts
3. **Data Quality**: Validations at each stage
4. **Documentation**: Document sources, transformations, and destinations
5. **Versioning**: Use version control for pipeline code
6. **Testing**: Unit and integration tests
7. **Error Handling**: Proper error handling and retry logic

### Python Pipeline Example

```python
import pandas as pd
from datetime import datetime

def extract_data(source_path):
    """Extract data from source"""
    return pd.read_csv(source_path)

def transform_data(df):
    """Apply transformations"""
    # Clean data
    df = df.dropna()
    
    # Add processing timestamp
    df['processed_at'] = datetime.now()
    
    # Other transformations
    df['revenue'] = df['quantity'] * df['price']
    
    return df

def load_data(df, destination):
    """Load data to destination"""
    df.to_sql('sales', destination, if_exists='append', index=False)

def run_pipeline(source, destination):
    """Run complete pipeline"""
    print("Starting ETL pipeline...")
    
    # Extract
    raw_data = extract_data(source)
    print(f"Extracted {len(raw_data)} records")
    
    # Transform
    clean_data = transform_data(raw_data)
    print(f"Transformed {len(clean_data)} records")
    
    # Load
    load_data(clean_data, destination)
    print("Pipeline completed successfully!")

# Execute
if __name__ == "__main__":
    run_pipeline('data/raw/sales.csv', 'postgresql://localhost/warehouse')
```

## References

- [The Data Engineering Cookbook](https://github.com/andkret/Cookbook)
- [Fundamentals of Data Engineering](https://www.oreilly.com/library/view/fundamentals-of-data/9781098108298/)
- [dbt Documentation](https://docs.getdbt.com/)
- [Apache Airflow Documentation](https://airflow.apache.org/docs/)
