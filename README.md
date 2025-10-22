# Automação de Extração de Dados em PDFs

## 📌 Descrição
Este projeto automatiza a extração de informações específicas de arquivos PDF, como:
- Serviços Contratados
- Serviços Telefônica Brasil
- Total

O script filtra páginas com base em uma lista de números completos (ex.: telefones) e gera um relatório consolidado em formato CSV.


## 🛠 Tecnologias Utilizadas
- **Python 3.13+**
- https://github.com/jsvine/pdfplumber para leitura de PDFs
- **Regex** para busca de padrões
- **CSV** para exportação dos resultados
  

## ✅ Funcionalidades
- Leitura de lista de números a partir de um arquivo externo (`numeros.txt`)
- Filtragem de páginas que contêm os números informados
- Extração de valores mesmo com espaçamento irregular
- Geração de relatório CSV com as colunas:
