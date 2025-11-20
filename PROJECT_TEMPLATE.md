# Project Template

Use this template when creating new projects in this portfolio.

## Basic Project Structure

```
project-name/
├── README.md                 # Project description and documentation
├── requirements.txt          # Python dependencies (if applicable)
├── .env.example             # Environment variables template
├── src/                     # Source code
│   ├── __init__.py
│   └── main.py
├── tests/                   # Test files
│   ├── __init__.py
│   └── test_main.py
├── data/                    # Sample data or data directory
│   ├── raw/
│   ├── processed/
│   └── README.md
├── notebooks/               # Jupyter notebooks (if applicable)
│   └── exploratory_analysis.ipynb
├── docs/                    # Additional documentation
│   └── methodology.md
└── outputs/                 # Results, reports, visualizations
    ├── reports/
    └── visualizations/
```

---

## README Template

```markdown
# Project Name

## 🎯 Objective / Objetivo

<!-- Describe the project goal in Portuguese and English -->

**PT-BR**: [Descrição do objetivo do projeto]

**EN**: [Description of the project objective]

## 📊 Description / Descrição

**PT-BR**: 
[Descrição detalhada do projeto, problema de negócio, e abordagem utilizada]

**EN**: 
[Detailed description of the project, business problem, and approach used]

## 🛠️ Technologies Used / Tecnologias Utilizadas

- Python 3.x
- Pandas
- SQL (PostgreSQL/MySQL/etc.)
- [Other technologies]

## 📁 Project Structure / Estrutura do Projeto

\```
project-name/
├── src/              # Source code
├── data/             # Data files
├── notebooks/        # Jupyter notebooks
├── tests/            # Tests
└── outputs/          # Results
\```

## 🚀 How to Run / Como Executar

**PT-BR**:
\```bash
# 1. Clone o repositório
# 2. Instale as dependências
pip install -r requirements.txt

# 3. Configure as variáveis de ambiente
cp .env.example .env
# Edite .env com suas credenciais

# 4. Execute o projeto
python src/main.py
\```

**EN**:
\```bash
# 1. Clone the repository
# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure environment variables
cp .env.example .env
# Edit .env with your credentials

# 4. Run the project
python src/main.py
\```

## 📈 Results / Resultados

**PT-BR**: 
[Descreva os principais resultados, insights e conclusões]

**EN**: 
[Describe the main results, insights, and conclusions]

## 🔍 Key Insights / Principais Insights

- Insight 1
- Insight 2
- Insight 3

## 📚 References / Referências

- [Link to relevant resources]
- [Documentation]
- [Papers or articles]

## 📝 Notes / Observações

**PT-BR**: 
[Notas adicionais, limitações, trabalhos futuros]

**EN**: 
[Additional notes, limitations, future work]

## 👤 Author / Autor

Anderson Rodrigo

## 📄 License / Licença

MIT License
```

---

## Code Style Guidelines

### Python
- Follow PEP 8 style guide
- Use meaningful variable names
- Add docstrings to functions and classes
- Keep functions small and focused
- Use type hints when possible

### SQL
- Use uppercase for SQL keywords
- Indent subqueries and CTEs properly
- Add comments for complex logic
- Use meaningful table/column aliases

### General
- Write clear commit messages
- Document complex logic
- Keep code DRY (Don't Repeat Yourself)
- Write tests for critical functionality

---

## Documentation Checklist

Before considering a project complete, ensure:

- [ ] README.md is complete and bilingual (PT-BR/EN)
- [ ] Code is well-commented
- [ ] Requirements/dependencies are documented
- [ ] Setup instructions are clear
- [ ] Results and insights are documented
- [ ] Key learnings are noted
- [ ] Project is properly organized
- [ ] Sensitive data/credentials are not committed
