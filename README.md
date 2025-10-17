# 🌌 Projeto Mundo Invertido (Semana Front-end)

Este projeto é uma **landing page temática inspirada na série _Stranger Things_**, desenvolvida com o objetivo de praticar conceitos de **HTML, CSS e JavaScript**, com foco especial em **técnicas modernas de estilização e interatividade**.

---

## 🚀 Aprendizados e Técnicas Utilizadas

### 🎨 Principais Conceitos de CSS Aplicados

- **Variáveis CSS (Custom Properties):**  
  A arquitetura do projeto é baseada em variáveis (`--primary-color`, `--page-background`, etc.) definidas no `:root`.  
  Isso permitiu criar um sistema de temas de forma eficiente.

- **Tematização (Light/Dark Mode):**  
  O conceito central do projeto.  
  Usando classes no `<body>` (`.light-theme` e `.dark-theme`), os valores das variáveis CSS são sobrescritos, alterando completamente a aparência da página (cores, fontes e até imagens).

- **CSS Masking (`mask` e `-webkit-mask`):**  
  Técnica avançada usada para exibir as silhuetas dos personagens (`kids-on-the-bike` e `inverted-world-monster`).  
  Em vez de uma `<img>`, um `<div>` é “mascarado” com a forma de um arquivo SVG/PNG, e o `background-color` preenche a forma.

- **Pseudo-elementos (`::before` e `::after`):**  
  Usados para adicionar elementos decorativos (como o fundo da floresta no header, as fitas cassete no footer e as “sombras” no formulário) **sem poluir o HTML**.

- **Layout com Flexbox:**  
  `display: flex` foi o principal sistema de layout para organizar seções, galeria e itens do formulário.

- **CSS Transforms (`transform`):**  
  Essencial para o “Mundo Invertido”:  
  `transform: rotateZ(180deg) scaleX(-1)` é usada para virar elementos de cabeça para baixo quando o tema escuro é ativado.

- **CSS Transitions (`transition`):**  
  Aplicada no seletor universal (`*`) para que as mudanças (como `background-color` ou `transform`) ocorram suavemente em 1s, criando um efeito de **“fade” entre os mundos**.

- **Importação de Fontes (`@import url`):**  
  Uso do **Google Fonts** para trazer fontes customizadas — `Archivo`, `Libre Baskerville` e `Rubik Glitch` — dando a personalidade correta para cada tema.

- **Múltiplos Backgrounds:**  
  A tag `<main>` utiliza múltiplas imagens de fundo (um gradiente e uma imagem da floresta) em uma única declaração.

- **Boas Práticas (Reset):**  
  O uso de:
  ```css
  * {
    margin: 0;
    box-sizing: border-box;
  }

  ---

## ⚙️ Interatividade com JavaScript

- **Manipulação de DOM (`classList.toggle`):**  
  O JavaScript alterna as classes `.light-theme` e `.dark-theme` no elemento `<body>`.

- **Troca de Áudio:**  
  O script detecta qual tema está ativo e altera o `src` da tag `<audio>`, trocando a música de fundo para combinar com o “mundo” selecionado.

- **Organização de Scripts:**  
  O código JavaScript foi extraído do arquivo HTML principal e movido para um arquivo dedicado: `script.js`.

---

## ⚠️ Desafios e Problemas Conhecidos

Durante o desenvolvimento, um desafio específico permaneceu sem solução:

### ❌ Imagem `kids-on-the-bike.png` não renderiza

As máscaras para as silhuetas das crianças **não aparecem em nenhum dos temas** — nem no claro (`.light-theme`), nem no escuro (`.dark-theme`). 

#### 🔍 Tentativas de Correção

1. O caminho do arquivo (`../images/characters/kids-on-the-bike.png`) foi verificado várias vezes e parece correto.  
2. O arquivo original (um `.svg`) foi convertido para `.png` para testar o formato, mas a falha persistiu.  
3. Foram testados caminhos absolutos (`/assets/...`) e relativos (`../...`) sem sucesso.  

A causa raiz desse problema de carregamento ainda está **pendente de identificação**.
