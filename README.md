# Portal de Notícias

Portal estático de notícias de tecnologia desenvolvido com HTML e CSS. O projeto apresenta uma página em tema escuro, construída com CSS Grid e organizada em seções de destaques, matérias mais lidas, inteligência artificial e conteúdo complementar.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Publicado-181717?style=for-the-badge&logo=github)

**[Acessar demonstração](https://ademirsandrini.github.io/Portal-de-Noticias/)**

## Sobre o projeto

Esta página foi criada como exercício prático de desenvolvimento front-end, acompanhando a formação da [Rocketseat](https://www.rocketseat.com.br/).

O projeto utiliza HTML semântico e uma arquitetura modular de CSS, com foco em:

- Estruturação semântica da página
- CSS Grid com áreas nomeadas
- Variáveis CSS para cores, tipografia e estilos compartilhados
- Classes utilitárias para layout e tamanhos de texto
- Organização dos estilos por responsabilidade
- Biblioteca de imagens e ícones em assets locais

## Seções

| Seção                   | Conteúdo                                                              |
| ----------------------- | --------------------------------------------------------------------- |
| Cabeçalho               | Menu principal, busca e categorias de tecnologia                      |
| Destaques               | Manchete principal e grade de matérias com gradiente sobre as imagens |
| Mais lidas              | Quatro matérias em destaque com tags de categoria                     |
| Inteligência Artificial | Lista de notícias relacionadas a IA                                   |
| Barra lateral           | Banner promocional e seção "Viu isso aqui?"                           |

## Tecnologias

- HTML5
- CSS3
- CSS Grid e Flexbox
- CSS nesting
- Google Fonts — Archivo
- Prettier
- GitHub Pages

## Como executar

Não há processo de build ou dependências de runtime. O projeto pode ser aberto diretamente no navegador.

```bash
git clone https://github.com/ademirsandrini/Portal-de-Noticias.git
cd Portal-de-Noticias
```

Em seguida, abra `index.html`.

Para instalar o Prettier e formatar os arquivos do projeto:

```bash
npm install
npm run format
```

## Estrutura

```text
Portal-de-Noticias/
├── index.html
├── package.json
├── package-lock.json
├── assets/
│   ├── Ads.png
│   ├── Logo.svg
│   ├── icons/
│   └── images/
└── styles/
    ├── index.css
    ├── global.css
    ├── utility.css
    ├── header.css
    └── sections.css
```

## Personalização

- Cores, tipografia e estilos base: `styles/global.css`
- Cabeçalhos e menus: `styles/header.css`
- Seções e cards: `styles/sections.css`
- Classes reutilizáveis: `styles/utility.css`
- Conteúdo das notícias: `index.html`
- Imagens das matérias: `assets/images/`

## Publicação

O projeto está publicado pelo GitHub Pages na branch `main`, sem configuração adicional de build.

## Status

- [x] Estrutura HTML semântica
- [x] Layout principal em CSS Grid
- [x] Seções de destaques, notícias da semana e IA
- [x] Estilos organizados em arquivos modulares
- [x] Publicação no GitHub Pages
- [ ] Responsividade para dispositivos móveis e tablets
- [ ] Interações funcionais em menus e links

## Contribuição

1. Faça um fork do repositório
2. Crie uma branch para sua alteração
3. Envie um pull request descrevendo a proposta

## Autor

**Ademir Thiago Sandrini**

- [GitHub](https://github.com/ademirsandrini)
- [LinkedIn](https://www.linkedin.com/in/ademir-thiago-sandrini-2984454a/)
