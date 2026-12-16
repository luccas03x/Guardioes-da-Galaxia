<h1 align="center">🚀 Guardiões da Galáxia</h1>

<p align="center">
  Um site dos Guardiões da Galáxia em que você navega entre os personagens: o fundo desliza para o próximo herói e o nome dele aparece com um efeito de letras embaralhadas.
</p>

<p align="center">
  <a href="https://luccas03x.github.io/Guardioes-da-Galaxia/"><strong>Acessar o site »</strong></a>
</p>

<p align="center">
  <img alt="Prévia do site: o Peter Quill na tela inicial, o Groot e a Mantis com o menu de personagens aberto" src="./readme/banner.jpg" width="100%">
</p>

## 📌 Sobre

Esse é um site feito só com HTML, CSS e JavaScript, sem nenhuma biblioteca. Fiz ele em 2024, acompanhando a aula [**Aprenda HTML, CSS e Javascript com esse projeto do Guardiões da Galáxia!**](https://www.youtube.com/watch?v=NdQ9k3SWrRc), do **Leo Vargas**.

O site mostra seis personagens: **Peter Quill, Gamora, Drax, Mantis, Rocket e Groot**. Cada um tem a sua imagem de fundo em preto e branco e o seu nome escrito com um degradê nas cores do personagem.

Como usar:

- ⬅️➡️ Clique nas setas do canto inferior direito para trocar de personagem
- ☰ Abra o menu no canto superior direito e clique no card de um personagem para ir direto até ele

## ✨ Funcionalidades

- **Fundo que desliza** na vertical até a imagem do personagem escolhido, com uma transição suave.
- **Nome com efeito de "decodificação"**: as letras aparecem embaralhadas e vão se revelando uma por uma.
- **Degradê próprio** no nome de cada personagem, usando uma fonte no estilo dos filmes.
- **Setas de avançar e voltar**, que ficam desativadas no primeiro e no último personagem.
- **Menu lateral** com os cards dos personagens, aberto por um botão hambúrguer que vira um "X".
- **Cards em preto e branco** que ganham cor e sobem um pouco ao passar o mouse.

## 🛠️ Tecnologias

- HTML
- CSS
- JavaScript
- Git e GitHub
- GitHub Pages (hospedagem)

## 🧠 O que eu aprendi

- Guardar os personagens num **array de objetos**, com o nome e o id de cada um
- Chamar funções direto pelo HTML com o atributo `onclick`
- Mover todas as imagens de uma vez com `transform: translateY`, calculando a posição a partir do **índice** do personagem
- Desativar os botões com a propriedade `disabled` quando chega no primeiro ou no último personagem
- Criar o efeito de letras embaralhadas com `setInterval`, `clearInterval` e `Math.random`
- Transformar texto em array e de volta em texto com `split`, `map` e `join`
- Abrir e fechar o menu com `classList.toggle`
- Animar o ícone de hambúrguer até virar um "X" usando `transform: rotate` e `translate`
- Pintar um texto com degradê usando `background-clip: text` e `color: transparent`
- Escurecer as bordas da imagem com um `radial-gradient` num pseudo-elemento (`::before`)
- Usar **variáveis CSS** (`:root`) para guardar as cores e os degradês
- Carregar uma **fonte própria** com `@font-face` e outra do **Google Fonts** (Rubik)
- Separar o CSS em vários arquivos e juntar tudo com `@import`
- Montar o menu em grade com **CSS Grid** e deixar ele com fundo desfocado usando `backdrop-filter`

## 🙏 Créditos

Projeto feito acompanhando a aula do [**Leo Vargas**](https://www.youtube.com/watch?v=NdQ9k3SWrRc) no YouTube. O layout, as imagens e a fonte vieram do material da aula.

O arquivo de licença (MIT) veio junto com o código base, com os direitos da **Rayanne Ramos**.

Os Guardiões da Galáxia e os seus personagens pertencem à **Marvel**. Esse é um projeto de estudo, sem fins comerciais.
