# Tela de Jogos

Mostra até **10 jogos** da biblioteca do usuário, com imagem, nome, horas jogadas e última data jogada.

<img width="248" height="435" alt="Screenshot 2025-10-27 222723" src="https://github.com/user-attachments/assets/5886a253-5bbe-4542-9e61-6aeb7b2714c1" />

---

## Widgets

- **Scaffold**
  - Estrutura base da tela.
  - Fundo azul escuro.

- **AppBar**
  - Título: **"Jogos"**.

- **Carregamento dos Jogos**
  - Função `buscarJogos()`.
  - Busca até **10 jogos**.
  - Converte horas jogadas.
  - Formata última data jogada.
  - Monta URL da imagem pelo `appId`.

- **Estados da Página**
  - **Carregando:** `CircularProgressIndicator`.
  - **Erro:** texto informando o problema.
  - **Sucesso:** exibe a lista de jogos.

- **Lista (ListView.builder)**
  - Usa `listajogos` como fonte.
  - Cada item exibe:
    - Imagem do jogo.
    - Nome.
    - Horas jogadas.
    - Última vez jogado.

- **Imagem**
  - Carregada por URL.
  - `ClipRRect` com bordas arredondadas.
  - Fallback: `Icons.broken_image`.

- **Layout de Item**
  - `Container` estilizado.
  - Detalhes ao lado da imagem.
  - Separador abaixo de cada jogo.

