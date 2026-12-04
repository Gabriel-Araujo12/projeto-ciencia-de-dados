# Panorama e classificação das amostras de dados do MPOX no Brasil

* **Disciplina:** Ciências de Dados
* **Semestre:** 2026.2  
* **Professor:** Andre Luis Fonseca Faustino
* **Turma:** T02

## Integrantes do Grupo
* Gabriel Araújo Ribeiro (20240022019)
* Bruno Araújo da Mata (20240023188)

## Descrição do Projeto
Neste projeto final, o grupo realizará um estudo de caso e uma tarefa de aprendizado supervisionado com as bases de dados, disponibilizadas no portal de dados abertos do SUS, de 2025 e 2026 a respeito da doença infecciosa MPOX no Brasil.

Para o processo de classificação, tendo consciência da pequena quantidade de amostras válidas para o uso, usaremos as bases distintas para treinar em um ano e testar no outro. O modelo será criado usando Random Forest, com a inclusão de diversas bilbiotecas, como Pandas, Scikit-Learn, NumPy e Matplotlib.

## Guia de Instalação e Execução

### 1. Instalação das Dependências
Certifique-se de ter o **Python 3.x** instalado. Clone o repositório e instale as bibliotecas listadas no `requirements.txt`:

```bash
# Clone o repositório
git clone [https://github.com/Gabriel-Araujo12/projeto-ciencia-de-dados.git](https://github.com/Gabriel-Araujo12/projeto-ciencia-de-dados.git)

# Entre na pasta do projeto
cd projeto-ciencia-de-dados

# Instale as dependências
pip install -r requirements.txt
````

### 2. Como Executar

Execute o comando abaixo no terminal para inicializar o projeto:

```bash
# Execute o código principal
python projeto.ipynb
```

## Estrutura dos Arquivos

  * `projeto.ipynb`: Código-fonte da aplicação.
  * `requirements.txt`: Lista de dependências do projeto.
  * `Datasets`: Pasta com as duas bases de dados, 2025 e 2026, usadas no projeto.
  * `README.md`: Documentação do projeto.

## Resultados e Demonstração

Em progresso...

## Referências

  * https://dadosabertos.saude.gov.br/dataset/mpox
  * https://www.ibm.com/br-pt/think/topics/random-forest
  * https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html
