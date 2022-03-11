# main.py

O módulo principal do projeto

## Funções

### `loadData(path: str)`
Carrega os dados de geração do grafo de Markov a partir de um arquivo CSV.

A ordem de colunas do arquivo deve ser a seguinte:

* `nodeName (string)`: identificador do nó
* `p (float)`: probabilidade de vitória de P
* `q (float)`: probabilidade de vitória de Q
* `pWinsNode (string)`: identificador do nó associado à vitória de P
* `qWinsNode (string)`: identificador do nó associado à vitória de Q

### `def generateStats(datasetPath: str, shouldShowGraphs: bool)`

Analisa os resultados de uma partida armazenados em um dataset.

**Argumentos:**
* `datasetPath (str)`: Caminho para o dataset a ser analisado.
* `shouldShowGraphs (bool)`: Se `True`, gera gráficos dos resultados.

### `def main(shouldSimulate=False, shouldAnalyze=False, datasetPath=None, shouldShowGraphs=False)`

Função principal do programa.

**Argumentos: **
* `shouldSimulate (bool)`: Se True, simula uma partida.
* `shouldAnalyze (bool)`: Se True, analisa os dados de um dataset.
* `datasetPath (str)`: Caminho para o dataset a ser analisado.

### `def checkArgs()`
Verifica se os argumentos passados são válidos.