# Tela de Jogos

Mostra uma lista dos 4 primeiros jogos que o usuário possui, com detalhes.

<img width="248" height="435" alt="Screenshot 2025-10-27 222723" src="https://github.com/user-attachments/assets/5886a253-5bbe-4542-9e61-6aeb7b2714c1" />

## Widgets

* **`Scaffold`**
* **`AppBar`:** título "Jogos" e um botão de voltar.
* **`ListView.builder`:**
    * Constrói a lista dos jogos.
    * **Parâmetros:** `itemCount` (4, para os 4 primeiros jogos), `itemBuilder` (para construir cada item da lista).
* **`Card`:**
    * Agrupa as informações de cada jogo.
    * **Implementação:** Contém uma `Row` com a imagem e os detalhes do jogo.
* **`Row`:**
    * Organiza a imagem do jogo e a `Column` de texto lado a lado.
* **`Image.network`:**
    * Mostra o ícone do jogo.
    * **Parâmetros:** `src` (a URL da imagem de `img_icon_url`), `width`, `height`, `fit`.
* **`Column` (dentro do `Row`):**
    * Organiza os detalhes do jogo (data, tempo jogado, nome).
* **`Text`:**
    * Exibir nome do jogo (`name`), tempo jogado (`playtime_forever`) e última vez jogado (`rtime_last_played`).
    * **Implementação:** `playtime_forever` é convertido para horas. `rtime_last_played` é formatado de timestamp para data e hora.