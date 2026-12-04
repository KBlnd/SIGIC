# SIGIC

## Sistema Inteligente de Gerenciamento da Infraestrutura da Colônia

**Projeto acadêmico — FIAP | Ciência da Computação**

## Integrantes

| Integrante | RM | | Curso |
| --- | --- | | --- |
| Katia Regina Bispo | 576044 | Ciência da Computação |
| Yago Souza Araujo | 575200 | Ciência da Computação |
| Nicolas França | 575343 | Ciência da Computação |
| Henrique Floriano Alcantara | 575651 | Ciência da Computação |

## Sobre o projeto

O SIGIC é um sistema desenvolvido em Python para representar e analisar a infraestrutura de uma colônia em Marte, denominada Aurora Siger.

O projeto utiliza conceitos de estruturas de dados, teoria dos grafos, algoritmos de busca e modelagem matemática para simular o funcionamento da rede de infraestrutura da colônia.

O sistema permite analisar conexões entre módulos, calcular rotas, simular falhas e avaliar o consumo e a distribuição de energia.

## Objetivos

- Representar a infraestrutura da colônia por meio de um grafo.
- Identificar caminhos entre os módulos.
- Analisar a conectividade da rede.
- Simular falhas na infraestrutura.
- Calcular perdas e consumo de energia.
- Identificar conexões críticas.
- Representar visualmente a rede.
- Aplicar conceitos matemáticos e de sustentabilidade (ESG).

## Estrutura da infraestrutura

A rede é composta por oito módulos:

| Módulo | Função |
|---|---|
| Habitação | Alojamento dos colonos |
| Suporte Médico | Atendimento médico |
| Produção de Oxigênio | Produção de oxigênio |
| Gerador | Fornecimento de energia |
| Centro de Controle | Monitoramento da infraestrutura |
| Agricultura | Produção de alimentos |
| Laboratório | Pesquisas e análises |
| Comunicação | Comunicação entre módulos |

As conexões entre os módulos são representadas por arestas ponderadas, nas quais os pesos indicam as distâncias em metros.

## Funcionalidades

1. **Visualização da rede:** apresenta os módulos e suas conexões.
2. **Consulta de módulos:** permite consultar informações individuais da infraestrutura.
3. **Algoritmo de Dijkstra:** calcula o caminho de menor distância entre módulos.
4. **Busca em largura (BFS):** explora as conexões da rede por níveis.
5. **Busca em profundidade (DFS):** explora a rede seguindo caminhos em profundidade.
6. **Simulação de falhas:** identifica módulos que ficam inacessíveis após uma falha.
7. **Consumo e eficiência energética:** simula perdas de energia e distribuição conforme prioridades.
8. **Matriz de adjacência:** representa matematicamente as conexões e distâncias.
9. **Conexões críticas:** analisa vulnerabilidades da rede por meio da remoção simulada de conexões.
10. **Mapa visual:** apresenta uma representação gráfica da infraestrutura.
11. **Modelagem matemática e ESG:** aplica cálculos relacionados à eficiência energética e sustentabilidade.

## Conceitos computacionais utilizados

- Linguagem Python.
- Estruturas de dados: dicionários, listas e tuplas.
- Teoria dos grafos.
- Grafos ponderados e não direcionados.
- Algoritmo de Dijkstra.
- Busca em largura (BFS).
- Busca em profundidade (DFS).
- Matriz de adjacência.
- Modelagem matemática.

## Modelagem matemática e eficiência energética

O projeto utiliza um modelo simplificado para representar as perdas de energia em função da distância.

A fórmula adotada é:

**P(d) = k × d**

Onde:

- P(d): perda energética estimada.
- k: coeficiente hipotético de perda.
- d: distância percorrida.

Para a simulação, foi adotado o coeficiente:

**k = 0,02**

Esse coeficiente é utilizado exclusivamente para fins acadêmicos e didáticos, não representando parâmetros reais de engenharia.

## Sustentabilidade e ESG

A proposta considera aspectos relacionados à sustentabilidade:

- Eficiência no consumo de energia.
- Redução de perdas na distribuição.
- Priorização de módulos essenciais.
- Continuidade dos serviços de infraestrutura.
- Identificação de vulnerabilidades da rede.

## Como executar

1. Instale o Python 3.
2. Baixe ou clone este repositório.
3. Abra o terminal na pasta do projeto.
4. Execute:

```bash
python sigic_fase4.py
```

O nome do arquivo deve corresponder ao arquivo Python efetivamente disponibilizado no repositório.

## Vídeo de apresentação

[Link do vídeo no YouTube (não listado)]()

## Considerações finais

O SIGIC demonstra a aplicação prática de conceitos fundamentais da Ciência da Computação em um cenário hipotético de infraestrutura espacial.

Por meio de algoritmos, estruturas de dados e modelagem matemática, o projeto busca representar desafios de conectividade, eficiência energética e continuidade operacional em uma colônia simulada em Marte.

---

**Projeto acadêmico desenvolvido para fins educacionais — FIAP | Ciência da Computação.**
