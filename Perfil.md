# Tela de Perfil

Mostra os dados do perfil Steam buscado.

<img width="250" height="437" alt="Screenshot 2025-10-27 222707" src="https://github.com/user-attachments/assets/8e13b0d7-cbf0-4986-9cfb-55ca8eb95999" />


## Widgets

* **`Scaffold`**
* **`AppBar`:** título com o nome do perfil e um botão de voltar.
* **`SingleChildScrollView`:** Permite que o conteúdo seja rolado se for muito grande.
* **`Column`:**
* **`CircleAvatar`:**
    * Mostra a imagem de perfil do usuário.
    * **Parâmetros:** `radius` (tamanho do círculo), `backgroundImage` (carrega a URL de `avatarfull` da API).
* **`Text`:**
    * Exibe `personaname`, status (`personastate`), visibilidade (`communityvisibilitystate`) e último logoff (`lastlogoff`).
    * **Implementação:** `personastate` e `communityvisibilitystate` são convertidos de números para textos descritivos ("Online", "Privado", etc..), já que são recebidos como números. `lastlogoff` é formatado de timestamp para data e hora.
* **`Divider`:** Uma linha horizontal para separar visualmente as seções.
* **`ListTile`:**
    * Exibe "Perfil público", "Última vez online" e "Link do Perfil na Steam".
    * **Parâmetros:** `leading` (ícone), `title` (título da informação), `subtitle` (o valor da informação).
    * **Implementação para "Link do Perfil":** O `onTap` deste `ListTile` usa `url_launcher` para abrir o `profileurl` no navegador.
* **`ElevatedButton`:**
    * Botão "Jogos" para navegar para a tela `Jogos`.
    * **Parâmetros:** `onPressed` (navega para a tela de jogos), `child` (o texto "Jogos").