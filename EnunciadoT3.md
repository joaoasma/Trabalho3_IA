# Inteligência Artificial
## Trabalho de Implementação — Aprendizado de Máquina Supervisionado
**Docente:** Profa. Heloisa

---

### Objetivo
Este trabalho consiste na execução e validação do algoritmo de aprendizado supervisionado para classificação (**Árvore de Decisão**) estudado na disciplina, utilizando classes e funções disponíveis em bibliotecas Python.

### Base de Dados
O conjunto de dados pode ser selecionado de repositórios públicos como:
* [UCI Machine Learning Repository](http://archive.ics.uci.edu/ml/)
* [Weka Datasets](http://www.cs.waikato.ac.nz/ml/weka/)
* [Kaggle Datasets](https://www.kaggle.com/datasets)

> **Importante:** Conjuntos de dados do pacote `sklearn.datasets` **não podem ser usados**.

---

### Etapas Obrigatórias
As etapas que devem ser executadas e relatadas são:

1. **Leitura dos dados:** Selecionar um conjunto de dados adequado para problemas de classificação (com classes nominais) e ler o arquivo no formato `.csv` com a função `read_csv(...)` da biblioteca **Pandas**.
2. **Separação de variáveis:** Dividir o conjunto de dados em matriz de atributos ($X$) e vetor de classes ($y$).
3. **Codificação de atributos:** Transformar os atributos nominais em binários (caso existam) — já que a implementação de Árvore de Decisão do scikit-learn não aceita atributos categóricos — utilizando a classe `OneHotEncoder` (`sklearn.preprocessing`) ou a função `get_dummies(...)` (**Pandas**).
4. **Divisão Treino/Teste:** Separar os dados em conjunto de treinamento e conjunto de teste usando a função `train_test_split` (`sklearn.model_selection`).
5. **Treinamento do modelo:** Aplicar o algoritmo de indução de árvore de decisão no conjunto de treinamento usando o método `fit(...)` da classe `DecisionTreeClassifier` (`sklearn.tree`), com o parâmetro `criterion='entropy'`.
6. **Visualização da árvore:** Gerar a figura da árvore de decisão obtida utilizando a função `plot_tree(...)` (`sklearn.tree`).
7. **Predição:** Realizar a classificação dos dados de teste usando o método `predict(...)` da classe `DecisionTreeClassifier` (`sklearn.tree`).
8. **Avaliação do modelo:** Avaliar o desempenho nos dados de teste exibindo **matriz de confusão**, **acurácia**, **precisão**, **revocação** e **medida-F**, usando funções individuais do `sklearn.metrics`.
   * *Restrição:* **Não é permitido** usar a função `classification_report(...)` do módulo `sklearn.metrics`.

---

### Orientações de Entrega
* Entregar o trabalho no formato notebook (`.ipynb` compatível com Google Colab).
* Todas as etapas acima devem ser organizadas em **células separadas** e claramente documentadas no próprio notebook.
* O trabalho pode ser realizado em duplas, porém com **entrega individual**.
* Enviar em arquivo único pelo **AVA**.