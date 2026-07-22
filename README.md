# 🐉 Grafo dos Tronos — Rede de Personagens de Game of Thrones

Projeto de **Mineração em Grafos** que reconstrói, a partir das transcrições dos 8 episódios da série, uma rede de coocorrência de personagens de Game of Thrones e a analisa com métricas de teoria dos grafos.

A partir de 73 roteiros (fonte: Genius), identificamos quais personagens contracenam em cada cena, construímos um grafo ponderado de coocorrência e aplicamos métricas de centralidade, densidade, transitividade, diâmetro e detecção de comunidades (Louvain) para entender a estrutura narrativa da série — tanto na série como um todo quanto na sua evolução temporada a temporada.

## 🎯 Por que este projeto

Recriação de um trabalho acadêmico original da disciplina de Mineração em Grafos, com melhorias de engenharia e de análise em relação à versão inicial:

- **Extração corrigida**: o regex de identificação de personagem foi ajustado (a versão anterior cortava nomes compostos no primeiro espaço — ex: "SER DONTOS" virava só "SER")
- **Normalização de nomes por similaridade textual**, corrigindo ruído de digitação do dataset (ex: `CERSIE`, `CESEI`, `ERSEI` → `CERSEI`)
- **Arestas ponderadas** pelo número de cenas compartilhadas (antes era só presença/ausência)
- **Detecção de comunidades via Louvain**, substituindo Girvan-Newman (complexidade O(m²n), inviável para redes desse tamanho) pelo método padrão atual de otimização de modularidade
- **Análise temporal**: em vez de um único grafo para a série toda, um segundo notebook constrói um grafo por temporada e acompanha como densidade, centralidade e comunidades mudam ao longo do tempo
- Código reorganizado e comentado em seções

## 🔍 O que a análise mostra

**Na série como um todo:**
- **Núcleos narrativos bem definidos**: Porto Real (Tyrion, Jaime, Cersei, Bronn, Varys), a Muralha (Jon, Sam, Tormund, Gilly), os Stark em Winterfell/Riverrun (Robb, Catelyn, Ned) e Essos (Daenerys, Jorah) emergem como comunidades da própria estrutura da rede — sem qualquer rótulo prévio, apenas maximizando modularidade.
- **Grau vs. autovetor**: Tyrion e Jon Snow têm centralidade de grau parecida, mas o autovetor do Tyrion é quase o dobro do de Jon — ele ocupa o núcleo mais denso da trama (Porto Real), enquanto Jon está ligado a um núcleo mais periférico (a Muralha).
- **Personagens-ponte**: Tyrion, Jon e Sansa têm alta centralidade de intermediação, conectando os diferentes núcleos da trama ao longo das temporadas.

**Na evolução por temporada:**
- **A densidade da rede acompanha o ritmo da trama**: cai enquanto a história se espalha por geografias paralelas (T2–T6) e volta a subir nas duas últimas temporadas, quando as tramas convergem fisicamente para o mesmo lugar.
- **Personagens evoluem de forma diferente**: Tyrion já entra central e se mantém assim a série inteira; Daenerys começa estruturalmente isolada em Essos e só se conecta ao núcleo principal da rede perto do fim.
- **Comunidades não são estáticas** — medimos com índice de Jaccard o quanto o núcleo de uma temporada persiste (ou se dissolve) na temporada seguinte.
- **Limitação identificada e documentada**: a Temporada 1 gera uma rede desproporcionalmente pequena — não por causa da trama, mas por um artefato do dataset (rubricas de cena mais frequentes nos roteiros do Genius para essa temporada, cortando diálogos em cenas menores).

## 🛠️ Stack

- **Python** — `networkx` (construção do grafo, centralidades, Louvain), `pandas`, `matplotlib`, `re` / `difflib` (parsing e normalização de texto)
- **pyvis** — visualização interativa do grafo (HTML standalone, com física ajustável)

## 📁 Estrutura do repositório

```
grafo-dos-tronos/
├── notebooks/
│   ├── Grafo_dos_Tronos_recriado.ipynb   # pipeline completo: extração, grafo único, métricas, Louvain
│   └── 02_evolucao_temporal.ipynb        # grafo por temporada, evolução de centralidade e comunidades
├── relatorios/
│   ├── grafo_interativo.html             # visualização interativa (tema claro)
│   └── grafo_interativo_dark.html        # visualização interativa (tema escuro)
├── datasets/                             # roteiros por temporada (s01–s08), fonte: Genius
└── lib/                                  # assets estáticos do pyvis (vis-network, tom-select)
```

## 🚀 Pipeline

**1. Notebook principal (`Grafo_dos_Tronos_recriado.ipynb`)**
1. Leitura dos roteiros (`datasets/s01` a `s08`)
2. Extração de cenas e personagens — falas no formato `PERSONAGEM: texto`, rubricas `[...]` marcam fim de cena
3. Normalização de nomes — nomes com ≥15 aparições são canônicos; os demais são casados por similaridade textual (cutoff 0.82)
4. Filtragem e construção das arestas — personagens com ≥8 aparições; peso = nº de cenas compartilhadas
5. Construção do grafo com NetworkX
6. Métricas de rede (densidade, transitividade, diâmetro), centralidades (grau, intermediação, proximidade, autovetor)
7. Detecção de comunidades via Louvain
8. Visualização estática (matplotlib) e interativa (pyvis)

**2. Notebook de evolução temporal (`02_evolucao_temporal.ipynb`)**
1. Reaproveita a mesma extração e normalização (globais, para manter os personagens consistentes entre temporadas)
2. Constrói **um grafo por temporada** (limiar de aparições ajustado para o volume menor de dados por temporada)
3. Métricas gerais e evolução de centralidade por temporada, para um conjunto de personagens-chave
4. Comunidades Louvain por temporada + matching por Jaccard entre temporadas consecutivas
5. Grade de pequenos múltiplos com um grafo por temporada

## ▶️ Como rodar

```bash
git clone https://github.com/jotajoaolucas/grafo-dos-tronos.git
cd grafo-dos-tronos
pip install networkx pandas matplotlib numpy pyvis
jupyter notebook notebooks/Grafo_dos_Tronos_recriado.ipynb
# ou
jupyter notebook notebooks/02_evolucao_temporal.ipynb
```

Os notebooks leem os roteiros diretamente de `../datasets/` (caminho relativo à pasta `notebooks/`). Para rodar no Google Colab, há um caminho alternativo comentado na célula de configuração de cada notebook.

## 📈 Possíveis extensões

- Revisitar o parser de cenas da Temporada 1 para reduzir o ruído estrutural identificado
- Cruzar a análise temporal com dados de mortes de personagens (o que acontece com a comunidade de alguém após sua morte?)
- Análise de sentimento das falas por personagem e por par de personagens
- Ponderar arestas pelo número de falas trocadas, não só cenas compartilhadas
- Dicionário manual de aliases para os poucos casos que a normalização automática não cobre
- Comparar a rede da série com os personagens dos livros

---

Projeto pessoal de estudo em ciência de grafos e análise de redes — parte do [portfólio de engenharia e ciência de dados](https://github.com/jotajoaolucas) de João Lucas.
