# Tela de Perfil

Exibe as informações detalhadas do perfil Steam buscado pelo usuário.

<img width="250" height="437" alt="Screenshot 2025-10-27 222707" src="https://github.com/user-attachments/assets/8e13b0d7-cbf0-4986-9cfb-55ca8eb95999" />

## Widgets

- **Scaffold**
  - Estrutura principal.
  - Fundo azul escuro.

- **AppBar**
  - Título exibindo o nome do usuário.

- **Image.network**
  - Mostra o avatar do perfil dentro de um **Container** com bordas arredondadas.

- **Text**
  - Exibe nome, status, visibilidade e datas.

- **Icon + Text (Rows)**
  - Blocos com:
    - Status de visibilidade.
    - Último login.
    - Link do perfil.

- **InkWell**
  - Torna o link clicável para abrir o perfil no navegador.

- **Separadores (ColoredBox)**
  - Linhas brancas entre as seções.

- **Column**
  - Organiza todas as informações verticalmente.

- **TextButton**
  - Botão “Jogos” que navega para a tela de jogos do usuário.
