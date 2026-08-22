# 📊 Análise de Dados com Python

Projeto de **Análise de Dados** que investiga o cancelamento de clientes de uma empresa fictícia, usando Python para tratar, explorar e visualizar a base de dados em busca dos principais motivos por trás dos cancelamentos.

## 📋 Sobre o projeto

A empresa vem perdendo clientes e precisa entender **o porquê**. A partir de uma base histórica (`cancelamentos.csv`) com informações de cada cliente — como idade, tempo de contrato, forma de pagamento, ligações ao suporte, atrasos, entre outros — o notebook segue o fluxo clássico de uma análise de dados:

1. **Importar a base de dados** com Pandas;
2. **Entender e tratar os dados**, identificando e removendo colunas irrelevantes, valores nulos e duplicados;
3. **Analisar a taxa de cancelamento** geral da empresa;
4. **Cruzar os cancelamentos com as demais colunas** para identificar padrões (ex: clientes que ligam muito para o suporte, atrasam pagamentos, contratam determinado plano, etc.);
5. **Visualizar os resultados** em gráficos para facilitar a interpretação;
6. **Propor ações** baseadas nos principais motivos de cancelamento encontrados.

## 🛠️ Tecnologias utilizadas

- [Python 3](https://www.python.org/)
- [Jupyter Notebook](https://jupyter.org/)
- [Pandas](https://pandas.pydata.org/) — leitura, tratamento e análise dos dados
- [Plotly](https://plotly.com/python/) — visualização de dados interativa (biblioteca usual nesse tipo de projeto do Intensivão)

## 📁 Estrutura do projeto

```
Analise-de-Dados-com-Python/
├── inicial.ipynb           # Notebook com todo o desenvolvimento da análise
├── cancelamentos.csv       # Base de dados dos clientes e seus cancelamentos
└── README.md
```

## ⚙️ Como executar

### Pré-requisitos

- Python 3 instalado
- Jupyter Notebook ou uma IDE compatível (VS Code, Google Colab, etc.)

### Instalação das dependências

```bash
pip install pandas plotly nbformat
```

### Execução

1. Clone o repositório:
   ```bash
   git clone https://github.com/VictorEduardoOliveira/Analise-de-Dados-com-Python.git
   cd Analise-de-Dados-com-Python
   ```
2. Abra o notebook:
   ```bash
   jupyter notebook inicial.ipynb
   ```
3. Execute as células em ordem, do início ao fim.

> ⚠️ **Atenção:** o arquivo `cancelamentos.csv` é relativamente grande, então o carregamento inicial pode levar alguns segundos.

## 📊 Resultado esperado

Ao final do notebook, é possível visualizar a taxa geral de cancelamento da empresa e identificar quais fatores mais influenciam o cancelamento dos clientes, gerando insights que ajudam a direcionar ações para reduzir a evasão (churn).

## 👤 Autor

Desenvolvido por [Victor Eduardo Oliveira](https://github.com/VictorEduardoOliveira).

## 📄 Licença

Este projeto está disponível livremente para fins de estudo.
