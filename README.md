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
- **Análises estruturais complementares**: intermediação, matriz de coocorrência, assortatividade, k-core e rede ego dos protagonistas — não só "quem é central", mas "como" a rede se conecta
- Código reorganizado e comentado em seções

## 🔍 O que a análise mostra

**Na série como um todo:**
- **Núcleos narrativos bem definidos**: Porto Real (Tyrion, Jaime, Cersei, Bronn, Varys), a Muralha (Jon, Sam, Tormund, Gilly), os Stark em Winterfell/Riverrun (Robb, Catelyn, Ned) e Essos (Daenerys, Jorah) emergem como comunidades da própria estrutura da rede — sem qualquer rótulo prévio, apenas maximizando modularidade.
- **Grau vs. autovetor**: Tyrion e Jon Snow têm centralidade de grau parecida, mas o autovetor do Tyrion é quase o dobro do de Jon — ele ocupa o núcleo mais denso da trama (Porto Real), enquanto Jon está ligado a um núcleo mais periférico (a Muralha).
- **Personagens-ponte**: Tyrion, Jon e Sansa têm alta centralidade de intermediação, conectando os diferentes núcleos da trama ao longo das temporadas.
- **Relações mais fortes**: a matriz de coocorrência aponta Tyrion–Varys como o par com mais cenas compartilhadas da série, seguido de perto por Jaime–Brienne.
- **Assortatividade levemente negativa**: os personagens mais conectados tendem a se ligar mais a personagens periféricos do que entre si — padrão de "protagonista no centro, elenco de apoio ao redor". O k-core mais profundo da rede isola, por um caminho puramente estrutural, justamente o elenco principal (Tyrion, Jon, Daenerys, Jaime, Sansa, Cersei, Arya...).

**Na evolução por temporada:**
- **A densidade da rede acompanha o ritmo da trama**: cai enquanto a história se espalha por geografias paralelas (T2–T6) e volta a subir nas duas últimas temporadas, quando as tramas convergem fisicamente para o mesmo lugar.
- **Personagens evoluem de forma diferente**: Tyrion já entra central e se mantém assim a série inteira; Daenerys começa estruturalmente isolada em Essos e só se conecta ao núcleo principal da rede perto do fim.
- **Comunidades não são estáticas** — medimos com índice de Jaccard o quanto o núcleo de uma temporada persiste (ou se dissolve) na temporada seguinte.
- **Limitação identificada e documentada**: a Temporada 1 gera uma rede desproporcionalmente pequena — não por causa da trama, mas por um artefato do dataset (rubricas de cena mais frequentes nos roteiros do Genius para essa temporada, cortando diálogos em cenas menores).
- **Bônus**: `grafo_evolucao.gif` acumula o grafo episódio a episódio (os 73 episódios, em ordem cronológica, posições dos nós fixas), mostrando a rede crescendo do primeiro episódio até o desfecho.

## 🛠️ Stack

- **Python** — `networkx` (construção do grafo, centralidades, Louvain), `pandas`, `matplotlib`, `re` / `difflib` (parsing e normalização de texto)
- **pyvis** — visualização interativa do grafo (HTML standalone, com física ajustável)
- **imageio** — geração do GIF de evolução episódio a episódio (bônus do notebook 02)

## 📁 Estrutura do repositório

```
grafo-dos-tronos/
├── notebooks/
│   ├── 01_grafo_completo_e_metricas.ipynb   # pipeline completo: extração, grafo único, métricas, Louvain, análises estruturais
│   └── 02_evolucao_temporal.ipynb           # grafo por temporada, evolução de centralidade e comunidades, bônus animado
├── datasets/                                # roteiros por temporada (s01–s08) + ref.txt, fonte: Genius
├── lib/                                     # bibliotecas JS estáticas usadas por grafo_interativo.html
│   ├── bindings/
│   ├── tom-select/
│   └── vis-9.1.2/
├── grafo_interativo.html                    # visualização interativa do grafo completo (pyvis, tema escuro)
└── grafo_evolucao.gif                       # grafo acumulado episódio a episódio (gerado pelo notebook 02)
```

## 🚀 Pipeline

**1. Notebook principal (`01_grafo_completo_e_metricas.ipynb`)**
1. Leitura dos roteiros (`../datasets/s01` a `s08`)
2. Extração de cenas e personagens — falas no formato `PERSONAGEM: texto`, rubricas `[...]` marcam fim de cena
3. Normalização de nomes — nomes com ≥15 aparições são canônicos; os demais são casados por similaridade textual (cutoff 0.82)
4. Filtragem e construção das arestas — personagens com ≥8 aparições; peso = nº de cenas compartilhadas
5. Construção do grafo com NetworkX
6. Visualização do grafo (estática, matplotlib)
7. Métricas gerais da rede (densidade, transitividade, diâmetro)
8. Centralidades (grau, intermediação, proximidade, autovetor)
9. Detecção de comunidades via Louvain + visualização interativa (pyvis)
10. **Análises estruturais complementares**: personagens-ponte (intermediação), grau vs. autovetor, força das relações (peso das arestas + matriz de coocorrência), tamanho das comunidades, clusterização local + assortatividade + k-core, e rede ego de um protagonista
11. Conclusões e possíveis extensões

**2. Notebook de evolução temporal (`02_evolucao_temporal.ipynb`)**
1. Configuração e carregamento por temporada
2. Extração de cenas por temporada
3. Normalização global de nomes (mesmo critério do notebook 01, para manter os personagens consistentes entre temporadas e episódios)
4. Construção de **um grafo por temporada** (limiar de aparições ajustado para o volume menor de dados por temporada)
5. Métricas gerais por temporada — personagens ativos, densidade, transitividade e nº de comunidades num painel só
6. Evolução da centralidade por temporada, para um conjunto de personagens-chave
7. Comunidades Louvain por temporada + matching por Jaccard entre temporadas consecutivas (persistência dos núcleos narrativos)
8. Grade de pequenos múltiplos com um grafo por temporada
9. Conclusões
10. **Bônus**: grafo acumulado episódio a episódio (73 quadros), exportado como `grafo_evolucao.gif`

## ▶️ Como rodar

```bash
git clone https://github.com/jotajoaolucas/grafo-dos-tronos.git
cd grafo-dos-tronos
pip install networkx pandas matplotlib numpy pyvis imageio
jupyter notebook notebooks/01_grafo_completo_e_metricas.ipynb
# ou
jupyter notebook notebooks/02_evolucao_temporal.ipynb
```

Os notebooks leem os roteiros diretamente de `../datasets/` (caminho relativo à pasta `notebooks/`, já que `datasets/` é irmã de `notebooks/` na raiz do repositório). Para rodar no Google Colab, há um caminho alternativo comentado na célula de configuração de cada notebook. O bônus de GIF episódio a episódio (seção 10 do notebook 02) é mais pesado — 73 quadros — e pode ser pulado sem afetar o resto do notebook.

## 📈 Possíveis extensões

- Revisitar o parser de cenas da Temporada 1 para reduzir o ruído estrutural identificado
- Cruzar a análise temporal com dados de mortes de personagens (o que acontece com a comunidade de alguém após sua morte?)
- Análise de sentimento das falas por personagem e por par de personagens
- Ponderar arestas pelo número de falas trocadas, não só cenas compartilhadas
- Dicionário manual de aliases para os poucos casos que a normalização automática não cobre
- Comparar a rede real com um grafo aleatório equivalente (mesmo nº de nós/arestas), para quantificar formalmente o efeito "mundo pequeno" (small-world)
- Comparar a rede da série com os personagens dos livros

---

Projeto pessoal de estudo em ciência de grafos e análise de redes — parte do [portfólio de engenharia e ciência de dados](https://github.com/jotajoaolucas) de João Lucas.
