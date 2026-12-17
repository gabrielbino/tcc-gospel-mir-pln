# Música gospel brasileira no século XXI: análise acústica e textual com MIR e PLN

Código e dados derivados do Trabalho de Conclusão de Curso **"Análise das características acústicas e textuais da música gospel brasileira no século XXI com recuperação de informação musical e processamento de linguagem natural"**, apresentado ao curso de Bacharelado em Sistemas de Informação do Instituto Federal de Santa Catarina (IFSC), Câmpus Caçador, em 2026.

- **Autor:** Gabriel Fernandes Bino
- **Orientador:** Prof. Dr. Cristiano Mesquita Garcia
- **Coorientadora:** Prof.ª M.ª Taynara Cerigueli Dutra

## Resumo do procedimento

O corpus reúne faixas de 17 artistas da música gospel brasileira, distribuídas em três fases definidas pelo ano de lançamento:

| Fase | Período | Faixas no corpus final |
|---|---|---|
| Fase 1 — Mídia física | 2000 a 2008 | 35 |
| Fase 2 — Transição | 2009 a 2016 | 59 |
| Fase 3 — Streaming | 2017 a 2026 | 68 |

Foram coletadas 170 faixas: metadados e prévias de áudio de 30 segundos pela iTunes Search API, e letras pelo portal Letras.mus.br. Após a remoção de gravações repetidas e de versões de uma mesma composição, mantendo-se a de estúdio, o corpus final ficou com **162 faixas**.

Cada faixa foi representada por:

- **31 descritores acústicos** extraídos com Librosa (centroide espectral, 13 MFCCs com média e desvio, andamento, RMS e taxa de cruzamento por zero);
- **embeddings acústicos** do Audio Spectrogram Transformer (AST, 768 dimensões);
- **embeddings textuais** das letras com BERTimbau e *mean pooling* (768 dimensões);
- uma **representação fundida** (concatenação AST + BERTimbau, 1536 dimensões).

As análises usam PCA, UMAP, DBSCAN, Silhouette, recuperação por artista e álbum (k = 1, 5 e 10), qui-quadrado com permutação, V de Cramér e Kruskal-Wallis com correção de Bonferroni.

## Estrutura do repositório

```
notebooks/    notebooks na ordem de execução, com as saídas da execução original no Kaggle
data/         dados derivados (sem áudio e sem letras)
resultados/   saídas do notebook 10, base numérica do Capítulo 4 do TCC
```

### Notebooks

| Notebook | Conteúdo |
|---|---|
| `00_teste_cobertura.ipynb` | Teste de cobertura das fontes antes da coleta (iTunes Search API, Genius e Letras.mus.br) |
| `01_coleta_corpus_gospel.ipynb` | Coleta dos metadados e prévias (iTunes) e das letras (Letras.mus.br); atribuição das fases; remoção de duplicidades |
| `02_download_audio.ipynb` | Download das prévias de 30 s e geração do manifesto de áudio |
| `03_extracao_acustica.ipynb` | Extração dos 31 descritores com Librosa |
| `04_embeddings_bertimbau.ipynb` | Embeddings das letras com BERTimbau |
| `05_analise_acustica.ipynb` | Análise exploratória da modalidade acústica |
| `06_analise_textual.ipynb` | Análise exploratória da modalidade textual |
| `07_validacao_audio.ipynb` | Comparação entre descritores, CNN sobre espectrograma (ResNet50) e AST |
| `08_comparacao_textual.ipynb` | Comparação entre BERTimbau e ModBERTBr |
| `09_fusao_multimodal.ipynb` | Fusão multimodal e análise conjunta |
| `10_reanalise_final.ipynb` | **Reanálise final sobre as 162 faixas.** Substitui os resultados numéricos dos notebooks 05 a 09 e é a base do Capítulo 4 |

Os notebooks 05 a 09 registram as etapas intermediárias do desenvolvimento. Os números reportados no TCC vêm do notebook 10 (`resultados/resultados_cap4.txt`).

### Dados derivados (`data/`)

| Arquivo | Linhas | Conteúdo |
|---|---|---|
| `corpus_coletado_170.csv` | 170 | Metadados das faixas coletadas (artista, título, álbum, ano, fase, `track_id` do iTunes, duração, URL da prévia de áudio, situação da letra e URL da página da letra), **sem o texto das letras** |
| `features_acusticas.csv` | 168 | 31 descritores acústicos (Librosa) por faixa com áudio íntegro |
| `features_acusticas_v2.csv` | 168 | Embeddings AST (`aud_0` a `aud_767`) |
| `embeddings_textuais_v2.csv` | 170 | Embeddings BERTimbau das letras (`txt_0` a `txt_767`) |

### Resultados (`resultados/`)

| Arquivo | Conteúdo |
|---|---|
| `clusters_todas_analises_162.csv` | Corpus final (162 faixas), marcadores usados na análise de sensibilidade (`infantil`, `playback`, `letra_suspeita`, `nucleo`) e o agrupamento do DBSCAN atribuído a cada faixa em cada espaço (`-1` = ruído) |
| `resultados_cap4.txt` | Registro completo da execução do notebook 10 (tabelas, varreduras do `eps`, testes estatísticos) |

As faixas são identificadas pelo `track_id` do iTunes, que liga todos os arquivos entre si.

## O que não está incluído, e por quê

As prévias de áudio (.m4a) e as letras são obras protegidas por direitos autorais e **não são redistribuídas** neste repositório. Ficam disponíveis apenas os metadados, as URLs de origem e as representações derivadas, que não permitem reconstruir as obras.

## Como reproduzir

1. Os notebooks foram executados no Kaggle (Python 3.12/3.13; GPU T4 nos notebooks com modelos pré-treinados; acesso à internet ativado para baixar os modelos do Hugging Face e do PyTorch).
2. Para refazer todo o processo, execute os notebooks 01 e 02 para coletar de novo os metadados, as letras e os áudios. Depois rode o 03, o 04 e o 07 (extração) e, por fim, o 10. O notebook 10 lê o manifesto de áudio, as letras e os arquivos de `data/`.
3. O conteúdo da iTunes Search API e do Letras.mus.br pode mudar com o tempo. Por isso, uma nova coleta pode não retornar exatamente as mesmas faixas. Os arquivos de `data/` e `resultados/` preservam o estado usado no TCC.

Bibliotecas principais: pandas, NumPy, scikit-learn, SciPy, umap-learn, librosa (0.11.0), PyTorch, torchvision e transformers. Ver `requirements.txt`.

Modelos pré-treinados usados:

- `neuralmind/bert-base-portuguese-cased` (BERTimbau base)
- `wallacelw/ModBERTBr`
- `MIT/ast-finetuned-audioset-10-10-0.4593` (AST)
- ResNet50 com pesos ImageNet (torchvision)

## Como citar

Use os dados de citação deste repositório (arquivo `CITATION.cff`) ou o DOI gerado pelo Zenodo para a versão publicada.

## Licença

O código está sob a licença MIT (arquivo `LICENSE`). Os nomes de artistas, títulos e álbuns pertencem aos respectivos titulares.
