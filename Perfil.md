# Tela de Perfil

Exibe as informações detalhadas do perfil Steam buscado pelo usuário.

<img width="250" height="437" alt="Screenshot 2025-10-27 222707" src="https://github.com/user-attachments/assets/8e13b0d7-cbf0-4986-9cfb-55ca8eb95999" />

## Widgets

### **`Scaffold`**
Estrutura da página com fundo azul escuro (`Color.fromARGB(255, 35, 72, 147)`).

### **`Appbar` (customizado)**
Exibe o nome do usuário retornado pela API.

### **`Column`**
Organiza os elementos do perfil verticalmente, centralizados.

---

## Elementos exibidos

### **Imagem do Perfil**
Substituiu o antigo `CircleAvatar`:

* Renderizada dentro de um `Container` com borda azul escura e `ClipRRect` com cantos arredondados.
* Carregada via `Image.network` usando `avatarfull` da API.
* Dimensões: **150×150**.

---

### **Text – Nome do Usuário**
Mostra o campo `personaname`.

---

### **Text – Status**
Exibe o estado atual do usuário (`personastate`), com cores dinâmicas:

* **Offline** → cinza  
* **Online** → verde  
* **Jogando/Ocupado** → azul claro  

A conversão dos números para texto é feita manualmente dentro do `setState`.

---

### **Visibilidade do Perfil**
Mostra um ícone + texto:

* "Perfil Público"  
* "Perfil Privado"  

Baseado em `communityvisibilitystate` (3 = público).

---

### **Última vez online**
Linha separadora (`ColoredBox`) + seção contendo:

* Ícone de relógio  
* Data/hora formatada (`dd/MM/yyyy HH:mm`)  
* A data vem do timestamp `lastlogoff`.

---

### **Link do Perfil**
Nova implementação usando:

* Um `Row` com ícone + texto “Link do Perfil (Toque para abrir)”.
* O link real é um `InkWell` clicável.
* Usa `url_launcher` para abrir `profileurl` no navegador.

```dart
InkWell(
  onTap: abrirLink,
  child: Text(
    profileUrl,
    decoration: TextDecoration.underline,
  ),
)
