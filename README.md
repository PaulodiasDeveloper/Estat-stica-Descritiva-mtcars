# Estatística Descritiva

Este projeto contém um notebook interativo para análise estatística descritiva utilizando Python.

## Ambiente

- Python 3.13.7
- Principais pacotes: numpy, pandas, matplotlib, seaborn, scipy, statsmodels, ydata-profiling, wordcloud

## Estrutura

- Notebook: estatistica_descritiva.ipynb
- Células de código e markdown explicando conceitos e realizando análises estatísticas.

## Observações

- Certifique-se de importar o numpy corretamente (`import numpy as np`).
- Caso encontre erros de acesso ao símbolo "np", revise as importações no início do notebook.

## Como executar

1. Ative o ambiente virtual.
2. Abra o notebook no VS Code ou Jupyter.
3. Execute as células sequencialmente.

## Exemplos de análises realizadas

- Medidas de tendência central (média, mediana, moda)
- Medidas de dispersão (desvio padrão, variância)
- Visualizações (histogramas, boxplots, gráficos de dispersão)
- Análise de correlação
- Perfilamento de dados


## Requisitos

- Python >= 3.13
- Instale as dependências com:
	```
	pip install numpy pandas matplotlib seaborn scipy statsmodels ydata-profiling wordcloud
	```

### Lista de dependências principais

- numpy
- pandas
- matplotlib
- seaborn
- scipy
- statsmodels
- ydata-profiling
- wordcloud

Outros pacotes presentes no ambiente:
- annotated-types
- asttokens
- attrs
- certifi
- charset-normalizer
- colorama
- comm
- contourpy
- cycler
- dacite
- debugpy
- decorator
- executing
- filetype
- fonttools
- idna
- ImageHash
- ipykernel
- ipython
- ipython_pygments_lexers
- jedi
- Jinja2
- joblib
- jupyter_client
- jupyter_core
- kiwisolver
- llvmlite
- MarkupSafe
- matplotlib-inline
- minify_html
- multimethod
- nest-asyncio
- networkx
- numba
- packaging
- parso
- patsy
- phik
- pillow
- pip
- platformdirs
- prompt_toolkit
- psutil
- pure_eval
- puremagic
- pydantic
- pydantic_core
- Pygments
- pyparsing
- python-dateutil
- pytz
- PyWavelets
- PyYAML
- pyzmq
- requests
- setuptools
- six
- stack-data
- tornado
- tqdm
- traitlets
- typeguard
- typing_extensions
- typing-inspection
- tzdata
- urllib3
- visions
- wcwidth

---

Contribua com sugestões ou melhorias!

## Fonte de dados

O notebook utiliza o dataset mtcars, amplamente usado em análises estatísticas de veículos. Os dados são carregados diretamente de um arquivo CSV hospedado no GitHub Gist:

https://gist.githubusercontent.com/seankross/a412dfbd88b3db70b74b/raw/5f23f993cd87c283ce766e7ac6b329ee7cc2e1d1/mtcars.csv

### Dicionário de dados

- **model**: Nome do carro
- **mpg**: Milhas por galão (eficiência de combustível)
- **cyl**: Número de cilindros
- **disp**: Deslocamento do motor (polegadas cúbicas)
- **hp**: Potência (horsepower)
- **drat**: Relação do eixo diferencial
- **wt**: Peso do carro (milhares de libras)
- **qsec**: Tempo para percorrer 1/4 de milha (segundos)
- **vs**: Tipo de motor (0 = V, 1 = linha)
- **am**: Tipo de transmissão (0 = automática, 1 = manual)
- **gear**: Número de marchas
- **carb**: Número de carburadores

O dataset permite explorar relações entre características dos veículos, eficiência, desempenho e outros aspectos.
