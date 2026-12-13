# Portal de Notícias

**Protótipo de um portal de notícias de tecnologia**, desenvolvido em HTML e CSS puros. Layout em grade com tema escuro, cabeçalho com categorias, seção de destaques, "mais lidas da semana", destaques de inteligência artificial e barra lateral com sugestões.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![CSS Grid](https://img.shields.io/badge/CSS-Grid-0f766e?style=flat-square)
![Status](https://img.shields.io/badge/Status-Desktop%20e%20responsivo%20concluídos-2ea44f?style=flat-square)

**[Acessar página publicada](https://ademirsandrini.github.io/Portal-de-Noticias/)**

> **English version:** A responsive tech news portal prototype built with semantic HTML and modular CSS — CSS Grid layout, dark theme, design tokens and reusable utility classes.

---

## 📋 Sobre o projeto

Página de prática desenvolvida com acompanhamento da formação **Rocketseat (Discover/Explorer)**, com foco em:

- Estruturação de página com HTML semântico
- Organização de CSS em arquivos por responsabilidade
- Sistema de variáveis (design tokens) para cores e tipografia
- Layout com **CSS Grid** e `grid-template-areas`
- Classes utilitárias para reaproveitar estilos (abordagem utility-first)

O layout adapta-se a telas menores com breakpoints para tablets e celulares, incluindo navegação horizontal para as categorias.

## 🗞️ Seções da página

| Seção                    | Conteúdo                                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------- |
| **Header**               | Menu principal (busca e categorias) com navegação secundária de temas de tecnologia         |
| **Destaques**            | Manchete em largura ampla + grade de matérias menores com overlay de gradiente              |
| **Mais lidas da semana** | Grade de quatro matérias que se adapta a telas menores, com tag de categoria sobre a imagem |
| **Destaques de IA**      | Matérias com texto e imagem em linhas alternadas                                            |
| **Barra lateral**        | Banner de divulgação + seção "Viu isso aqui?" com sugestões curtas                          |

## 🛠️ Tecnologias e técnicas aplicadas

- **HTML5 semântico** — `header`, `nav`, `main`, `aside`, `figure`, `figcaption`, `article`
- **CSS3** — variáveis no `:root`, Grid Layout com áreas nomeadas, Flexbox, `object-fit`, `aspect-ratio`, pseudo-elementos e transições de hover
- **CSS modular** — separação em `global`, `utility`, `header` e `sections`, importados pelo `index.css`
- **Layout responsivo** — breakpoints em `768px` e `480px` para adaptar as seções, os artigos e o menu de categorias
- **Tipografia** — fonte Archivo carregada do Google Fonts, com escala definida em variáveis
- **Acessibilidade básica** — textos `alt` descritivos nas imagens e idioma definido em `pt-BR`
- **Publicação** — hospedado no GitHub Pages

## ▶️ Como executar localmente

Não há dependências para instalar:

```bash
# 1. Clone o repositório
git clone https://github.com/ademirsandrini/Portal-de-Noticias.git

# 2. Acesse a pasta
cd Portal-de-Noticias

# 3. Abra o arquivo index.html no navegador
```

## 📁 Estrutura de arquivos

```
Portal-de-Noticias/
├── index.html            # Estrutura completa da página
├── styles/
│   ├── index.css         # Entrada: importa os demais arquivos CSS
│   ├── global.css        # Reset, variáveis (tokens) e base do layout
│   ├── utility.css       # Classes utilitárias (grid, gaps, tamanhos de texto)
│   ├── header.css        # Estilos dos menus principal e secundário
│   └── sections.css      # Estilos de cada seção (featured, weekly, ai, aside)
└── assets/
    ├── Logo.svg
    ├── icons/            # Ícones de menu, busca e setas
    ├── images/           # Capas das matérias
    └── Ads.png           # Banner lateral
```

## 🎨 Como personalizar

- **Cores e tipografia:** edite as variáveis no `:root` de `styles/global.css`
- **Textos e matérias:** altere os conteúdos diretamente em `index.html`
- **Imagens:** substitua os arquivos dentro de `assets/images/` mantendo os nomes referenciados no HTML

## 🧭 Status e próximos passos

- [x] Estrutura HTML completa
- [x] Estilização das seções no layout desktop
- [x] Organização modular do CSS
- [x] Publicação no GitHub Pages
- [x] Adaptação responsiva (breakpoints mobile/tablet)
- [x] Menu de categorias com rolagem horizontal em telas pequenas
- [x] README atualizado
- [ ] Descrição do repositório

## 🤝 Contribuição

Sugestões e pull requests são bem-vindos: faça um fork, crie uma branch com a alteração e abra um PR explicando a mudança.

## 📄 Licença

Distribuído sob a licença **MIT** — utilize e adapte o projeto mantendo os créditos ao autor.

## 👤 Autor

**Ademir Thiago Sandrini** — Desenvolvedor front-end em formação

- GitHub: [@ademirsandrini](https://github.com/ademirsandrini)
- LinkedIn: [in/ademir-thiago-sandrini](https://www.linkedin.com/in/ademir-thiago-sandrini-2984454a/)

---

🖥️ Projeto desenvolvido com acompanhamento da [Rocketseat](https://www.rocketseat.com.br/).
