# Tela Inicial

Esta é a tela inicial do aplicativo para a pesquisa dos perfis da Steam.

<img width="250" height="436" alt="Screenshot 2025-10-27 222649" src="https://github.com/user-attachments/assets/7846ee64-ba03-443a-a088-a4d66de0ce4f" />

## Widgets

* **`Scaffold`:** Estrutura básica da tela, agora com cor de fundo azul escura (`Color.fromARGB(255, 35, 72, 147)`).

* **`Appbar` (customizado):** Barra superior criada na classe `Appbar`, exibindo o título **"Perfil Steam"**.

* **`Responsive`:** Utiliza o pacote `flutter_responsivity_widget` para ajustar elementos responsivamente.

* **`Column`:** Organiza os elementos verticalmente, separando a parte superior (campo + botão) do botão de créditos na parte inferior.

* **`TextField`:**
  * Campo onde o usuário digita o **SteamID64**.
  * **Parâmetros:**
    - `controller`: captura o texto digitado.
    - `prefixIcon`: ícone de lupa.
    - `hintText`: “Digite o ID do perfil (Ex: 765611...)”.
    - `filled` e `fillColor`: cria um campo branco com bordas arredondadas.
    - `focusedBorder` e `border`: definem bordas arredondadas (50px).

* **`TextButton` – Pesquisar:**
  * Botão principal de busca.
  * Estilizado com fundo cinza escuro.
  * **Função:**  
    Verifica se o campo não está vazio e navega para a página `Perfil`, enviando o ID digitado:
    ```dart
    Perfil(steamId: _idController.text)
    ```

* **`TextButton` – Créditos da API:**
  * Botão inferior da tela.
  * Estilo transparente com borda branca grossa.
  * **Função:**  
    Navega para a página `Creditos()`.

