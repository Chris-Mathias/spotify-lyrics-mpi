# Spotify Lyrics MPI

Análise paralela de letras de músicas com **MPI**, feita sobre o conjunto de dados *Spotify Million
Song Dataset* (cerca de 57 mil músicas). O projeto tem duas análises:

- **Contagem de palavras e de músicas por artista** em C com MPI: o processo principal divide o
  arquivo em blocos, cada processo conta as palavras do seu bloco, e os resultados são reunidos no
  processo principal, que mostra as 20 palavras mais frequentes e os 20 artistas com mais músicas.
- **Classificação de sentimento das letras** (positiva, neutra ou negativa) com um modelo de
  linguagem local (`gemma3:1b`, via [Ollama](https://ollama.com)). A versão em C com MPI distribui
  as músicas entre os processos e soma os resultados com `MPI_Reduce`. Há também uma versão serial
  em Python, para comparação.

Trabalho da disciplina de Programação Paralela do curso de Ciência da Computação da UNIJUÍ (2025),
com a participação de Leonardo Becker.

## Estrutura

```text
.
├── tratamento_csv/            # Limpeza do CSV original (Python + pandas)
├── contagem_palavras/         # Contagem de palavras e artistas (C + MPI)
├── classificacao_musica_mpi/  # Classificação de sentimento distribuída (C + MPI + Ollama)
└── classificacao_musica/      # Classificação de sentimento serial (Python + Ollama)
```

## Requisitos

- GCC e uma implementação de MPI (OpenMPI ou MPICH), com `mpicc` e `mpirun`
- Python 3 com `pandas` e `ollama`
- [Ollama](https://ollama.com) com o modelo baixado: `ollama pull gemma3:1b`

## Dados

O CSV não fica no repositório, por causa do tamanho (cerca de 70 MB). Baixe o arquivo
`spotify_millsongdata.csv` do *Spotify Million Song Dataset* (Kaggle, ou o
[espelho no Hugging Face](https://huggingface.co/datasets/vishnupriyavr/spotify-million-song-dataset))
e coloque em `tratamento_csv/`. Depois gere a versão limpa, com as letras em uma linha só:

```bash
cd tratamento_csv
python3 tratar_csv.py   # gera spotify_millsongdata_novo.csv
```

Copie o `spotify_millsongdata_novo.csv` gerado para a pasta da análise que for rodar.

## Como executar

**Contagem de palavras e artistas**

```bash
cd contagem_palavras
./run_analysis.sh 4   # compila e roda com 4 processos; salva o resultado em resultados_analise_*.txt
```

**Classificação de sentimento com MPI**

```bash
cd classificacao_musica_mpi
make
mpirun -np 4 ./sentiment_mpi
```

**Classificação de sentimento serial**

```bash
cd classificacao_musica
pip install -r requirements.txt
python3 Sentimento_musica.py   # gera spotify_millsongdata_com_sentimento.csv
```

O arquivo `classificacao_musica/teste.csv` é uma amostra do resultado da classificação.
