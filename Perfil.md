# Tela de Perfil

Exibe os dados detalhados de um perfil Steam consultado.


## Widgets Principais e Implementação

* **`Scaffold`:** Estrutura básica da tela.
* **`AppBar`:** Barra superior com o nome do perfil e um botão de voltar.
* **`SingleChildScrollView`:** Permite que o conteúdo seja rolado se for muito grande.
* **`Column`:** Organiza os widgets verticalmente, centralizando o avatar e o nome.
* **`CircleAvatar`:**
    * Exibe a imagem de perfil do usuário.
    * **Parâmetros:** `radius` (tamanho do círculo), `backgroundImage` (carrega a URL de `avatarfull` da API).
* **`Text`:**
    * Exibir `personaname`, status (`personastate`), visibilidade (`communityvisibilitystate`) e último logoff (`lastlogoff`).
    * **Implementação:** `personastate` e `communityvisibilitystate` são convertidos de números para textos descritivos ("Online", "Privado", etc..), já que são recebidos como números. `lastlogoff` é formatado de timestamp para data e hora.
* **`Divider`:** Uma linha horizontal para separar visualmente as seções.
* **`ListTile`:**
    * **Propósito:** Exibir "Perfil público", "Última vez online" e "Link do Perfil".
    * **Parâmetros Relevantes:** `leading` (ícone), `title` (título da informação), `subtitle` (o valor da informação).
    * **Implementação para "Link do Perfil":** O `onTap` deste `ListTile` usa `url_launcher` para abrir o `profileurl` no navegador.
* **`ElevatedButton`:**
    * **Propósito:** Botão "Jogos" para navegar para a tela `Jogos`.
    * **Parâmetros:** `onPressed` (navega para a tela de jogos), `child` (o texto "Jogos").