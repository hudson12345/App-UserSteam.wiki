# Tela Inicial (Perfis Steam)

Esta é a tela inicial do aplicativo para a pesquisa dos perfis.





## Widgets

* **`Scaffold`:** Gera a estrutura básica da tela.
* **`AppBar`:** Barra superior com o título "Perfis Steam".
* **`Column`:** Organiza os elementos principais verticalmente.
* **`TextField`:**
    * Campo para o usuário digitar o ID Steam.
    * **Parâmetros:** `controller` (para pegar o valor digitado), `decoration` (para o texto "Digite o ID do perfil" e o ícone de lupa).
* **`ElevatedButton`:**
    * Botão "Pesquisar" que inicia a busca na API.
    * **Parâmetros:** `onPressed` (chama a função de busca e navega para a tela de perfil), `child` (o texto "Pesquisar").
* **`TextButton`:**
    * Botão "Créditos" para navegar para a tela de créditos da API.
    * **Parâmetros:** `onPressed` (navega para a tela de créditos), `child` (o texto "Créditos da API").
