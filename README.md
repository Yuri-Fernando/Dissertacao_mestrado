# 🏭 Dissertacao_mestrado — código da dissertação (UFSCar): regressão não linear da função de emissão de CO₂ das termelétricas brasileiras

### Python · Jupyter · pandas · NumPy · SciPy · Pyomo + Ipopt · amplpy · TensorFlow/Keras · scikit-learn · Matplotlib

![license](https://img.shields.io/badge/license-MIT-4a5563)

## Status

🔴 **Arquivado — código da dissertação preservado como registro.** Os notebooks reúnem as versões exploratórias, os testes intermediários e a implementação final usada na dissertação de mestrado; o repositório não recebe evolução ativa.

---

## Descrição / Contexto

### Código da Dissertação – UFSCar

Este repositório reúne os códigos desenvolvidos e utilizados ao longo do processo de pesquisa da dissertação de mestrado, incluindo versões exploratórias, testes intermediários e a implementação final utilizada para a obtenção e validação dos resultados apresentados no trabalho.

Os códigos fornecem a regressão não linear por mínimos quadrados da função de emissão de CO₂ das usinas termelétricas do Brasil.

Observações sobre os códigos:

- **IA_2:** primeiro teste em Python para um banco de dados.
- **O Código (2):** aplicação de rede neural e geração de um gráfico 3D em função de camada/neurônio.
- **Testes:** contém todos os testes realizados para alcançar o resultado desejado, incluindo todas as falhas durante o processo, nas métricas MSRE e MAPE.
- **Yuri (1):** base do código.
- **Final:** código final onde a regressão foi usada nos dados de 2022 para validação, sem a criação de rede neural, utilizando apenas a regressão para permitir uma árvore de decisões.

---

## 🏗️ Arquitetura

Fluxo dos notebooks:

```mermaid
flowchart LR
    dados["Geração elétrica (ONS)<br/>+ emissões (IEMA)"] --> conc["Concatenação<br/>termelétricas 2020–2023"]
    conc --> reg["Regressão não linear<br/>Pyomo + Ipopt"]
    reg --> coef["Coeficientes da função<br/>de emissão de CO₂"]
    coef --> met["Métricas de erro<br/>MSE, MSRE, MAPE"]
    coef --> graf["Gráficos de geração<br/>e emissão de CO₂"]
    coef --> rn["Rede neural ilustrativa<br/>+ gráfico 3D"]
    coef --> val["Validação<br/>ajuste 2020–2021 em 2022"]
```

- **Dados:** geração elétrica (ONS) + emissões (IEMA).
- **Concatenação:** apenas usinas termelétricas, 2020 a 2023.
- **Regressão:** não linear por mínimos quadrados (Pyomo + solver Ipopt) → coeficientes da função de emissão de CO₂.
- **Métricas de erro:** MSE (adotada), MSRE e MAPE (exploratórias).
- **Gráficos** de geração e emissão de CO₂.
- **Rede neural ilustrativa** (TensorFlow/Keras) + gráfico 3D camada/neurônio.
- **Validação:** regressão ajustada em 2020–2021 aplicada a 2022 (calculado × real, erro relativo).


| Notebook | Papel (conforme as observações acima) |
|---|---|
| [`Codigo_Yuri_IA2.ipynb`](Codigo_Yuri_IA2.ipynb) | IA_2 — primeiro teste em Python para um banco de dados |
| [`Codigo_Yuri (2).ipynb`](Codigo_Yuri%20%282%29.ipynb) | O Código (2) — rede neural e gráfico 3D camada/neurônio |
| [`Testes.ipynb`](Testes.ipynb) | Testes — tentativas e falhas com MSRE e MAPE |
| [`Codigo_Yuri.ipynb`](Codigo_Yuri.ipynb) | Yuri (1) — base do código |
| [`Codigo_final.ipynb`](Codigo_final.ipynb) | Final — regressão validada nos dados de 2022, sem rede neural |

---

## ⚙️ Funcionamento

Mecanismo de funcionamento do código:

1. Coleta de dados de geração elétrica da ONS e IEMA.
2. Concatenação dos dados, separando apenas as usinas termelétricas, dos anos de 2020 a 2023.
3. Geração da regressão não linear por mínimos quadrados da função de emissão de CO₂.
4. Obtenção dos coeficientes da função de emissão de CO₂ das usinas termelétricas.
5. Realização das métricas MSE, MSRE, MAPE para estimar os erros relativos.
6. Geração de gráficos da geração e emissão de CO₂, com base nos resultados dos coeficientes.
7. Criação e treinamento de uma rede neural.
8. Cálculo dos erros e geração de um gráfico 3D em função da rede neural.
9. Validação da regressão com os dados de 2020 e 2021, utilizada para calcular a emissão nos dados de 2022, comparando o resultado calculado com o real e o erro relativo.

---

## 🧠 Nota sobre reaproveitamento de base de código

A estrutura inicial de leitura e organização dos dados teve como referência uma base de código previamente desenvolvida por Giovanni Aurelio Grizante, no contexto de um projeto de iniciação científica inserido na mesma linha de pesquisa. Durante esse período, o referido pesquisador contribuiu pontualmente com discussões técnicas, reuniões de contextualização, indicação de fontes de dados e panorama geral da área, uma vez que sua pesquisa apresentava relação temática, com foco distinto em machine learning, utilizando TensorFlow e scikit-learn.

O reaproveitamento dessa base ocorreu exclusivamente como ponto de partida estrutural, especialmente no que se refere à organização inicial dos dados. A partir dessa base, o código foi substancialmente modificado, expandido e reestruturado, passando a incorporar cinco pipelines distintos, desenvolvidos especificamente para os objetivos desta dissertação.

Embora exista similaridade estrutural decorrente da base comum, as extensões realizadas incluem, entre outros aspectos, a implementação de novas métricas de erro, como MAPE e MSRE, utilizadas em etapas exploratórias do desenvolvimento. Ressalta-se que tais métricas não integraram o escopo final da metodologia, uma vez que a métrica MSE foi adotada por garantir a convexidade da função objetivo utilizada na regressão.

As rotinas relacionadas a aprendizado de máquina presentes no repositório têm caráter estritamente ilustrativo e exploratório, não sendo utilizadas nos resultados finais apresentados na dissertação. Tais trechos são devidamente reconhecidos como derivados da base original de Giovanni Aurelio Grizante e não constituem contribuição autoral desta pesquisa.

A partir da base inicial, esta dissertação desenvolveu de forma independente e autoral:

- a definição do modelo matemático adotado;
- a construção da metodologia de validação;
- a implementação e análise das métricas de erro efetivamente utilizadas;
- a separação temporal dos conjuntos de dados;
- a análise comparativa entre valores estimados e valores reais.

A concepção metodológica, a modelagem, a validação e os resultados finais apresentados são de autoria exclusiva do autor da dissertação, sendo o reaproveitamento da base inicial devidamente citado e restrito à estrutura de organização de dados.

---

## 🛠️ Tecnologias

- **Linguagem:** Python (Jupyter Notebook)
- **Dados:** pandas · NumPy · glob/os (leitura das pastas ONS e IEMA) · h5py
- **Otimização / regressão:** Pyomo · solver Ipopt · amplpy · SciPy · SymPy
- **Aprendizado de máquina (ilustrativo):** TensorFlow/Keras · scikit-learn
- **Visualização:** Matplotlib (incluindo `mpl_toolkits` para gráficos 3D)

Bibliotecas identificadas pelos imports dos notebooks.

---

## 🗺️ Roadmap

**F0 — Exploração e testes (MSRE, MAPE, rede neural)** ✅ Concluída — registrada em `Testes.ipynb`, `Codigo_Yuri.ipynb`, `Codigo_Yuri (2).ipynb` e `Codigo_Yuri_IA2.ipynb`.

**F1 — Regressão final com MSE e validação em 2022** ✅ Concluída — `Codigo_final.ipynb`.

Sem fases futuras: o repositório está arquivado como registro da dissertação.

---

## ▶️ Como rodar localmente

Processos para replicação em trabalhos futuros:

- Baixar os dados da ONS e IEMA e alterar os diretórios de acesso a esses dados;
- Realizar a instalação correta do solver Ipopt;
- Tomar o cuidado de se ter a intersecção entre os dados: se forem considerados 3 anos ou 4 anos, as pastas devem refletir essa igualdade, pois, caso contrário, não haverá concatenação de dados.

Depois, abrir os notebooks no Jupyter (por exemplo, [`Codigo_final.ipynb`](Codigo_final.ipynb)) com as bibliotecas listadas em Tecnologias instaladas. Não há `requirements.txt` versionado; os notebooks não foram reexecutados nesta revisão de documentação.

---

## 📁 Estrutura do repositório

```text
Dissertacao_mestrado/
├── Codigo_Yuri.ipynb       # Yuri (1) — base do código
├── Codigo_Yuri (2).ipynb   # rede neural e gráfico 3D camada/neurônio
├── Codigo_Yuri_IA2.ipynb   # IA_2 — primeiro teste com banco de dados
├── Testes.ipynb            # testes e falhas com MSRE e MAPE
├── Codigo_final.ipynb      # regressão final, validação em 2022
└── LICENSE · README.md
```

Não versionado: os dados do ONS e do IEMA, que precisam ser baixados das fontes originais (não há `.gitignore`; os arquivos simplesmente não foram adicionados).

---

## ⚠️ Limitações

- Os caminhos de acesso aos dados nos notebooks precisam ser ajustados ao ambiente de quem for replicar.
- As rotinas de aprendizado de máquina são ilustrativas e exploratórias e não entram nos resultados finais da dissertação.
- MSRE e MAPE foram exploratórias; a métrica adotada na metodologia final é a MSE.

---

## Status

🔴 **Arquivado — código da dissertação preservado como registro.**

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE).
