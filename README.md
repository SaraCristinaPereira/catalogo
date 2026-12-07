# 🎬 Catálogo de Filmes 2026

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

## 👨‍💻 Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em desenvolvimento web front-end no curso de **Desenvolvimento de Sistemas**.

O propósito do **Catálogo de Filmes** é oferecer uma plataforma web organizada e intuitiva para consultar informações detalhadas sobre lançamentos cinematográficos. Mais do que uma página estática simples, o projeto foi estruturado para integrar dados complexos e recursos multimídia — como cartazes, trailers e narração em áudio — de forma responsiva, semântica e acessível.

---

## 📋 O que o Projeto Faz

A aplicação reúne em um só lugar as principais informações das produções em destaque, oferecendo:

- **Cartazes ilustrativos** e **sinopses completas**.
- **Elenco principal** organizado em listas estruturadas.
- **Trailers** incorporados para visualização direta na página.
- **Datas de estreia** e **período em cartaz**.
- **Player de áudio nativo** com a narração da sinopse de cada filme.

---

## 🛠️ Tecnologias e Recursos Utilizados

- **HTML5:** Estruturação semântica do conteúdo, tabelas de exibição e players nativos de mídia (`<audio>`, `<iframe>`).
- **CSS3:** Estilização, layout responsivo e identidade visual da página.
- **Git & GitHub:** Versionamento de código e hospedagem do repositório.
- **TMDb (The Movie Database):** Fonte de referência para imagens, cartazes e informações técnicas dos filmes.
- **Placehold:** Geração de imagens temporárias/placeholders durante a prototipação do layout.
- **Inteligência Artificial (IA):** Ferramenta utilizada para gerar as narrações em áudio das sinopses dos filmes.

### Por que optei por HTML5 e CSS3 puros?
Decidi construir este projeto **sem depender de frameworks ou bibliotecas externas** para consolidar os fundamentos nativos da web, garantindo:
1. **Domínio total da base:** Compreensão real de como o navegador renderiza tabelas, mídias e estilos.
2. **Performance e leveza:** Carregamento rápido, sem dependências externas pesadas.
3. **Código limpo e manutenível:** Controle direto sobre a semântica e a estilização.

---

## ♿ Boas Práticas: HTML Semântico e Acessibilidade (`aria-label`)

Durante o desenvolvimento, priorizei a qualidade estrutural do código pensando tanto em motores de busca (SEO) quanto na experiência de usuários que dependem de tecnologias assistivas:

- **HTML Semântico:** Emprego de tags com significado real para o navegador — como cabeçalhos, seções temáticas, listas (`<ul>`, `<li>`), reprodutores nativos (`<audio>`) e tabelas estruturadas (`<table>`, `<thead>`, `<tbody>`, `<th>`, `<td>`) usadas exclusivamente para dados tabulares.
- **Acessibilidade com `aria-label`:** Além de textos alternativos (`alt`) nas imagens dos cartazes, utilizei o atributo **`aria-label`** para dar contexto claro a leitores de tela, permitindo identificar facilmente a qual filme pertence cada player de áudio e diferenciar as seções da página.

---

## 📁 Estrutura de Pastas

*(Ajuste os nomes abaixo caso suas pastas ou arquivos tenham nomes diferentes no repositório)*

```text
📦 catalogo
 ┣ 📂 src
 ┃  ┣ 📂 audios
 ┃  ┃ ┣ 📜 jogos_vorazes_amanhecer.mp3
 ┃  ┃ ┣ 📜 jogos_vorazes_cantiga.mp3
 ┃  ┃ ┣ 📜 jogos_vorazes_chamas.mp3
 ┃  ┃ ┣ 📜 jogos_vorazes_esperanca.mp3
 ┃  ┃ ┣ 📜 jogos_vorazes_final.mp3
 ┃  ┃ ┣ 📜 jogos_vorazes.mp3
 ┃  ┣ 📂 img
 ┃  ┃ ┣ 📜 jogos_vorazes_amanhecer.mp3
 ┃  ┃ ┣ 📜 jogos_vorazes_cantiga.mp3
 ┃  ┃ ┣ 📜 jogos_vorazes_chamas.mp3
 ┃  ┃ ┣ 📜 jogos_vorazes_esperanca.mp3
 ┃  ┃ ┣ 📜 jogos_vorazes_final.mp3
 ┃  ┃ ┣ 📜 jogos_vorazes.mp3
 ┣ 📜 index.html
 ┣ 📂 css
 ┃  ┃ ┣ 📜 global.css
 ┃  ┃ ┣ 📜 reset.css
 ┃  ┃ ┣ 📜 design_system.css
 ┗ 📜 README.md