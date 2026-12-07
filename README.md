# Panorama e classificação das amostras de dados do MPOX no Brasil

* **Disciplina:** Ciências de Dados
* **Semestre:** 2026.2  
* **Professor:** Andre Luis Fonseca Faustino
* **Turma:** T02

## Integrantes do Grupo
* Gabriel Araújo Ribeiro (20240022019)
* Bruno Araújo da Mata (20240023188)

## Descrição do Projeto
<div align="justify">

 Neste projeto final, o grupo realizará um estudo de caso e seguirá a trilha B para uma tarefa de aprendizado supervisionado com as bases de dados, disponibilizadas no portal de dados abertos do SUS, de 2025 e 2026 a respeito da doença infecciosa MPOX no Brasil.
 
 Para o processo de classificação, tendo consciência da pequena quantidade de amostras válidas para o uso, usaremos as bases distintas para treinar em um ano e testar no outro. O modelo será criado usando Random Forest, com a inclusão de diversas bilbiotecas, como Pandas, Scikit-Learn, NumPy e Matplotlib.
 
 A pergunta que guiou o projeto foi "Quais características do paciente e dos sintomas diferenciam os casos de positivo ou negativo para Mpox?", e a partir dela, tentamos criar um modelo capaz de fazer a predição do resultado do exame laboratorial de um paciente, a fim de identificar se ele testará positivo ou negativo para a doença.
</div>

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

O usuário deve abrir o arquivo `notebooks/projeto.ipynb` e selecionar a opção "Run All".

## Estrutura dos Arquivos

  * `data/`: Pasta com as duas bases de dados, 2025 e 2026, usadas no projeto.
  * `figures/`: Pasta com as figuras usadas durante a apresentação.
  * `notebooks/`: Pasta com o notebook do projeto.
  * `slides/`: Pasta com os slides da apresentação final.
  * `requirements.txt`: Lista de dependências do projeto.
  * `README.md`: Documentação do projeto.

## Resultados e Demonstração
Abaixo, um exemplo do relatório gerado contendo as métricas de acurácia, precisão, recall e F1-score:

<div align="center">
 <img width="742" height="248" alt="relatorio_classificacao" src="https://github.com/user-attachments/assets/80822ad2-ec06-4885-82e4-a2265653a613" />
</div>

Também adicionamos uma matriz de confusão, para ver todos os acertos e erros do modelo:

<div align="center">
 <img width="515" height="432" alt="matriz_confusao" src="https://github.com/user-attachments/assets/e87c294a-9144-419c-9201-388f1cebfaec" />
</div>

## Referências

  * https://dadosabertos.saude.gov.br/dataset/mpox
