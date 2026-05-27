# Análise de Vendas com Python

Projeto de análise exploratória de dados de vendas desenvolvido como estudo prático de Python para análise de dados.

---

## Objetivo

Analisar uma base de 15.000 registros de vendas de produtos eletrônicos distribuídos em lojas por todo o Brasil, gerando insights sobre desempenho por produto e por estado, e automatizando o envio do relatório por e-mail.

---

## Tecnologias

- **Python** — linguagem principal
- **Pandas** — manipulação e agregação dos dados
- **Plotly** — geração de gráficos interativos
- **smtplib / email.message** — envio automático de relatório por e-mail
- **Babel** — formatação monetária em Real (BRL)

---

## Análises Realizadas

| # | Análise |
|---|---|
| 1 | Produto mais vendido em **quantidade** |
| 2 | Produto mais vendido em **faturamento** |
| 3 | Loja/Estado com maior **faturamento total** |
| 4 | **Ticket médio** por loja/estado |
| 5 | Gráfico de barras: faturamento por estado |
| 6 | Relatório formatado enviado por **e-mail** automaticamente |

---

## Configuração da Variável de Ambiente

O envio de e-mail requer a senha da conta Gmail configurada como variável de ambiente. **Nunca coloque a senha diretamente no código.**

**Windows (PowerShell):**
```powershell
$env:EMAIL_PASSWORD = "sua-senha-de-app-aqui"
```

**Linux / Mac:**
```bash
export EMAIL_PASSWORD="sua-senha-de-app-aqui"
```

O código lê a variável automaticamente com:
```python
import os
password = os.environ.get('EMAIL_PASSWORD')
```

> Recomenda-se usar uma **Senha de App** do Google (configurada em Conta Google → Segurança → Senhas de app), não a senha principal da conta.

---

## Como Executar

1. Instale as dependências:
   ```bash
   pip install pandas plotly babel openpyxl
   ```
2. Configure a variável de ambiente `EMAIL_PASSWORD`
3. Abra `Projeto1.ipynb` no Jupyter Notebook ou Google Colab
4. Substitua o caminho do arquivo Excel pelo caminho local da base de dados
5. Execute todas as células

---

> Projeto desenvolvido como estudo de análise de dados com Python. Os dados utilizados são fictícios e têm finalidade exclusivamente educacional.
