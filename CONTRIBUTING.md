# Contributing Guide / Guia de Contribuição

## Português

### Como Adicionar um Novo Projeto

1. **Escolha a categoria apropriada**
   - `data-engineering/` - Projetos de engenharia de dados
   - `data-science/` - Projetos de ciência de dados
   - `data-analytics/` - Projetos de análise de dados
   - `python-projects/` - Scripts e ferramentas Python
   - `sql-projects/` - Projetos e queries SQL

2. **Crie um diretório para o projeto**
   ```bash
   mkdir -p data-engineering/nome-do-projeto
   cd data-engineering/nome-do-projeto
   ```

3. **Use o template de projeto**
   - Copie a estrutura do `PROJECT_TEMPLATE.md`
   - Crie um README.md completo
   - Organize os arquivos de acordo com a estrutura sugerida

4. **Documente bem o projeto**
   - Objetivo claro
   - Tecnologias utilizadas
   - Instruções de execução
   - Resultados e insights
   - Conteúdo bilíngue (PT-BR e EN quando possível)

5. **Mantenha o código limpo**
   - Siga as convenções de código
   - Adicione comentários quando necessário
   - Não commite dados sensíveis
   - Use `.gitignore` apropriadamente

### Como Adicionar Notas de Estudo

1. **Navegue até `study-notes/`**
   ```bash
   cd study-notes/
   ```

2. **Crie um arquivo Markdown**
   ```bash
   # Exemplo para conceito de ETL
   mkdir -p concepts
   touch concepts/etl-patterns.md
   ```

3. **Estruture a nota**
   - Use cabeçalhos para organização
   - Adicione exemplos de código
   - Inclua referências e links úteis
   - Mantenha formatação consistente

### Como Adicionar Recursos

1. **Edite `resources/README.md`**
2. **Adicione na categoria apropriada**
   - Livros, cursos, ferramentas, etc.
3. **Inclua descrição breve e link**
4. **Mantenha ordem alfabética ou por relevância**

### Boas Práticas

- ✅ Commits frequentes e atômicos
- ✅ Mensagens de commit descritivas
- ✅ Código documentado
- ✅ README completo para cada projeto
- ✅ Não commitar dados sensíveis
- ✅ Usar branches para features grandes
- ✅ Manter estrutura organizada

### O Que Não Fazer

- ❌ Commitar dados sensíveis (senhas, tokens, etc.)
- ❌ Commitar datasets grandes (>10MB)
- ❌ Código sem documentação
- ❌ Projetos sem README
- ❌ Violar licenças de código de terceiros

---

## English

### How to Add a New Project

1. **Choose the appropriate category**
   - `data-engineering/` - Data engineering projects
   - `data-science/` - Data science projects
   - `data-analytics/` - Data analytics projects
   - `python-projects/` - Python scripts and tools
   - `sql-projects/` - SQL projects and queries

2. **Create a directory for the project**
   ```bash
   mkdir -p data-engineering/project-name
   cd data-engineering/project-name
   ```

3. **Use the project template**
   - Copy the structure from `PROJECT_TEMPLATE.md`
   - Create a complete README.md
   - Organize files according to the suggested structure

4. **Document the project well**
   - Clear objective
   - Technologies used
   - Execution instructions
   - Results and insights
   - Bilingual content (PT-BR and EN when possible)

5. **Keep the code clean**
   - Follow code conventions
   - Add comments when necessary
   - Don't commit sensitive data
   - Use `.gitignore` appropriately

### How to Add Study Notes

1. **Navigate to `study-notes/`**
   ```bash
   cd study-notes/
   ```

2. **Create a Markdown file**
   ```bash
   # Example for ETL concept
   mkdir -p concepts
   touch concepts/etl-patterns.md
   ```

3. **Structure the note**
   - Use headers for organization
   - Add code examples
   - Include references and useful links
   - Maintain consistent formatting

### How to Add Resources

1. **Edit `resources/README.md`**
2. **Add to the appropriate category**
   - Books, courses, tools, etc.
3. **Include brief description and link**
4. **Maintain alphabetical or relevance order**

### Best Practices

- ✅ Frequent and atomic commits
- ✅ Descriptive commit messages
- ✅ Documented code
- ✅ Complete README for each project
- ✅ Don't commit sensitive data
- ✅ Use branches for large features
- ✅ Maintain organized structure

### What Not to Do

- ❌ Commit sensitive data (passwords, tokens, etc.)
- ❌ Commit large datasets (>10MB)
- ❌ Code without documentation
- ❌ Projects without README
- ❌ Violate third-party code licenses

---

## Git Workflow

### Basic Workflow

```bash
# 1. Create a new branch for your project/feature
git checkout -b feature/project-name

# 2. Make your changes
# ... develop your project ...

# 3. Stage your changes
git add .

# 4. Commit with a descriptive message
git commit -m "Add: New data engineering project - ETL pipeline"

# 5. Push to repository
git push origin feature/project-name

# 6. Merge back to main when complete
git checkout main
git merge feature/project-name
```

### Commit Message Convention

Use clear, descriptive commit messages:

- `Add: New project/feature`
- `Update: Existing project/documentation`
- `Fix: Bug fix or correction`
- `Docs: Documentation changes`
- `Refactor: Code refactoring`
- `Remove: Delete obsolete files`

### Examples

```bash
git commit -m "Add: SQL optimization project for e-commerce queries"
git commit -m "Update: Enhanced README for data-science section"
git commit -m "Docs: Add study notes on dimensional modeling"
git commit -m "Add: Python script for automated data quality checks"
```

---

## Questions?

If you have questions or suggestions about the structure or organization of this portfolio, feel free to open an issue for discussion.
