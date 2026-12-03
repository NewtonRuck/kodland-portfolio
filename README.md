# Portfólio Técnico · Kodland (Game & Code)

Este repositório reúne dois projetos práticos solicitados para o processo seletivo de Tutor na **Kodland**, combinando **JavaScript interativo** no navegador e **Python com lógica / IA**.

---

## 1. Projeto Interativo em JavaScript: Coletor de Estrelas (`index.html`)

Mini-jogo 2D feito em **HTML, CSS e JavaScript puro** utilizando `<canvas>`, sem bibliotecas externas.

- **Jogar online (GitHub Pages):** `https://newtonruck.github.io/kodland-portfolio/`
- **Conceitos demonstrados:**
  - **Eventos:** captura de teclado (`keydown` / `keyup` com setas `←` `→` ou `A`/`D`) e clique de botão.
  - **Variáveis de estado:** `score` (pontuação), `lives` (3 vidas) e `bestScore` (recorde da sessão).
  - **Laços e condicionais:** loop de animação (`requestAnimationFrame`), iteração sobre listas de estrelas/meteoros (`for`), detecção de colisão e verificação de fim de jogo (`lives <= 0`).
  - **Resultado final:** tela de **Game Over** com pontuação final, recorde e botão **Jogar novamente**.

### Uso de IA e alterações manuais
- **O que a IA gerou:** estrutura inicial do HTML/CSS e esqueleto do loop de `<canvas>`, ajuste da função de colisão círculo-retângulo (*hitbox*) para evitar colisões injustas nas quinas, balanceamento progressivo de velocidade conforme a pontuação e reset limpo de todas as variáveis de estado ao clicar em *Jogar novamente*.
- **O que eu alterei e revisei:**
  - **Pausa e destaque dos controles (`fe90f00`):** adição da função de pausa com a tecla `P` (`isPaused` / `togglePause()`) e destaque visual das teclas de controle (`.tecla`) no menu inicial e na legenda inferior.
  - **Persistência do recorde (`e6b74b9`):** salvamento automático do `bestScore` no `localStorage` do navegador, preservando o recorde entre recarregamentos da página.
  - **Feedback visual de dano (`a69938a`):** borda do `<canvas>` piscando em vermelho ao colidir com um meteoro (classe `.hit` controlada com `setTimeout`).
  - **Estrela bônus e balanceamento (`75be94f`):** criação de estrelas bônus raras com troca contínua de cor (`hsl`), valendo `+30 pontos` e `+1 vida` sem limite máximo; ajuste das vidas iniciais para `5` e redução da velocidade base de estrelas e meteoros para partidas mais longas, com atualização das instruções na tela inicial.

---

## 2. Projeto em Python (Lógica + Dados/ML): `wc26-predictive_analysis`

Projeto de Ciência de Dados e *Machine Learning* em **Python** focado na modelagem preditiva da **Copa do Mundo FIFA 2026**, combinando análise exploratória, estatística aplicada e simulação computacional.

- **Repositório:** https://github.com/NewtonRuck/wc26-predictive_analysis
- **Minha atuação e conceitos demonstrados:**
  - **Lógica Preditiva (*Random Forest*):** arquitetura do classificador de confrontos diretos utilizando atributos técnicos (`GER`, `ATQ`, `MED`, `DEF`), métricas de momento recente (`form_pts`, `form_gd`) e histórico de confrontos (`h2h_pts`).
  - **Simulação de Monte Carlo:** motor de simulação em Python com **1.000 execuções completas** do chaveamento oficial de 48 seleções para estimar probabilidades de avanço de fase e título.
  - **Modelagem Estatística & EDA:** regressão linear (correlação entre Ranking FIFA e gols marcados), testes de hipóteses (*t-Student*) para validar o fator mandante e tratamento/limpeza de dados (`Pandas`, `Scikit-Learn`).
