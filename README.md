<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f6feb,100:58a6ff&height=220&section=header&text=Eliaquim&fontSize=55&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Desenvolvimento%20de%20Sistemas%20%7C%20Ciberseguran%C3%A7a&descAlignY=60&descSize=18" alt="Eliaquim - Desenvolvimento de Sistemas e Cibersegurança" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=58A6FF&center=true&vCenter=true&width=600&lines=Estudante+de+Desenvolvimento+de+Sistemas;Java+%7C+JavaScript+%7C+MySQL;Explorando+Ciberseguran%C3%A7a+%F0%9F%94%90;Construindo+projetos+reais+%F0%9F%9A%80" alt="Apresentação animada" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/SEU_LINKEDIN"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:SEU_EMAIL"><img src="https://img.shields.io/badge/E--mail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail" /></a>
  <a href="https://github.com/SEU_USUARIO?tab=followers"><img src="https://img.shields.io/github/followers/SEU_USUARIO?style=for-the-badge&logo=github&label=Seguidores&color=1f6feb" alt="Seguidores" /></a>
  <img src="https://komarev.com/ghpvc/?username=SEU_USUARIO&label=Visitas&color=1f6feb&style=for-the-badge" alt="Visitas" />
</p>

---

## 👨‍💻 Sobre Mim

```java
public class Eliaquim {
    String formacao = "Estudante de Desenvolvimento de Sistemas";
    String[] stack = {"Java", "JavaScript", "HTML", "CSS", "MySQL"};
    String[] estudando = {"Desenvolvimento Web", "Engenharia de Software", "Cibersegurança"};
    String objetivo = "Ser um desenvolvedor sólido, com um portfólio profissional forte";
}
```

## 🛠️ Tecnologias & Ferramentas

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,js,html,css,mysql,git,github,vscode&theme=dark" alt="Java, JavaScript, HTML, CSS, MySQL, Git, GitHub e VS Code" />
</p>

## 🚀 Projetos em Destaque

| Projeto | Descrição | Tecnologias |
|---|---|---|
| [Nome do projeto](https://github.com/SEU_USUARIO/repositorio) | O que ele faz, em uma frase | Java, MySQL |
| [Outro projeto](https://github.com/SEU_USUARIO/repositorio-2) | O que ele faz, em uma frase | HTML, CSS, JavaScript |

## 📊 Status no GitHub

<p align="center">
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=SEU_USUARIO&show_icons=true&theme=github_dark&include_all_commits=true&hide_border=true&locale=pt-br" alt="Estatísticas do GitHub" />
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SEU_USUARIO&layout=compact&theme=github_dark&hide_border=true&locale=pt-br" alt="Linguagens mais usadas" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=SEU_USUARIO&theme=github-dark-blue&hide_border=true&locale=pt_BR" alt="Sequência de contribuições" />
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=SEU_USUARIO&theme=github-compact&hide_border=true&area=true" alt="Gráfico de atividade" />
</p>

## 🐍 Minhas Contribuições

<p align="center">
  <img width="100%" src="https://raw.githubusercontent.com/SEU_USUARIO/SEU_USUARIO/output/snake.svg" alt="Animação da cobrinha nas contribuições" />
</p>

---

<p align="center">
  <i>"Construindo, aprendendo e evoluindo uma linha de código por vez."</i>
</p>

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f6feb,100:58a6ff&height=120&section=footer" alt="Rodapé" />
</p>
name: Gerar cobrinha

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  snake:
    runs-on: ubuntu-latest
    steps:
      - uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: dist/snake.svg?palette=github-dark

      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
