# 🚀 Nebula Hop

Um clone de Flappy Bird com temática espacial, desenvolvido em HTML5 Canvas + JavaScript puro. Este projeto foi criado como **exercício de vibecoding** para uma vaga de **Instrutor(a) de Programação**.

---

## 📖 Sobre o Projeto

**Nebula Hop** é um jogo de habilidade onde você controla **Lumo**, uma pequena criatura luminosa que precisa atravessar uma nebulosa repleta de cristais geométricos. O objetivo é simples: passar entre os obstáculos e acumular a maior pontuação possível.

O projeto foi construído inteiramente em um **único arquivo HTML** (sem dependências externas, sem frameworks, sem build), demonstrando que é possível criar jogos completos e visualmente atraentes usando apenas os fundamentos da web.

---

## 🎯 Contexto: Vibecoding

Este repositório faz parte de um **exercício de vibecoding** proposto durante o processo seletivo para uma vaga de **Instrutor(a)**. A ideia foi:

- Testar a capacidade de **traduzir uma ideia em código funcional** rapidamente;
- Demonstrar **domínio dos fundamentos** (lógica, física, renderização, eventos);
- Avaliar a **clareza, organização e didática** do código — habilidades essenciais para quem vai ensinar;
- Criar algo **divertido e visualmente polido** em pouco tempo.

O resultado é um jogo jogável, com estética coerente (nebulosa, cristais, estrelas) e código comentado por seções, pensado para ser **fácil de ler, entender e ensinar**.

---

## 🎮 Como Jogar

| Ação | Controle |
|------|----------|
| Impulsionar o Lumo | **ESPAÇO** ou **CLIQUE/TOQUE** na tela |
| Iniciar o jogo | ESPAÇO ou Clique |
| Reiniciar após game over | ESPAÇO ou Clique |

- Cada obstáculo ultrapassado vale **5 pontos**.
- Encostar nos cristais, no teto ou no chão encerra a partida.

---

## ✨ Funcionalidades

- 🎨 Renderização completa em **Canvas 2D** (personagem, cristais facetados, solo, estrelas, nebulosa);
- 🧠 **Física simples e ajustável** (gravidade, impulso, rotação do personagem);
- 🧱 **Geração procedural de obstáculos** com espaçamento e lacunas aleatórias;
- 💥 **Detecção de colisão** precisa entre círculo e retângulo;
- 📊 Sistema de **pontuação** e telas de *ready* / *game over*;
- 🖱️ Suporte a **teclado e toque** (responsivo em mobile);
- 🧩 **Zero dependências** — basta abrir o arquivo no navegador.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** — estrutura e Canvas
- **CSS3** — layout, estilização e responsividade
- **JavaScript (ES6+)** — toda a lógica do jogo
  - `requestAnimationFrame` para o loop principal
  - Delta time para movimentação independente de FPS
  - `createLinearGradient` / `createRadialGradient` para efeitos visuais

---

## 📁 Estrutura do Código

O arquivo `nebula-hop.html` é organizado em seções comentadas:

1. **Configurações e elementos** — constantes, variáveis e estrelas do cenário;
2. **Inicialização** — `resetGame`, `startGame`;
3. **Personagem e física** — `flap`, `updatePlayer`, `drawPlayer`;
4. **Obstáculos** — criação, atualização e desenho dos cristais;
5. **Detecção de colisões** — colisão círculo × retângulo;
6. **Cenário e interface** — fundo, solo, pontuação e mensagens;
7. **Desenho completo** — composição da cena;
8. **Atualização do jogo** — loop de lógica;
9. **Controles** — teclado e ponteiro;
10. **Loop principal** — `gameLoop` com delta time.

---

## ▶️ Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/nebula-hop.git
   ```
2. Abra o arquivo `nebula-hop.html` em qualquer navegador moderno.
3. Pronto! Não é necessário servidor ou instalação.

Ou simplesmente **baixe o arquivo** e dê duplo clique.

---

## 🧠 O que Este Projeto Demonstra

- **Didática**: código dividido em blocos comentados, fácil de explicar em aula;
- **Fundamentos**: física básica, colisões, loop de jogo, eventos;
- **Criatividade**: identidade visual própria (Lumo, cristais, nebulosa);
- **Autonomia**: tudo feito do zero, sem bibliotecas;
- **Boas práticas**: delta time, `preventDefault`, suporte a toque, código limpo.

---

## 🔮 Melhorias Futuras (Ideias para Aula)

- 🔊 Efeitos sonoros com Web Audio API;
- 🏆 Ranking local com `localStorage`;
- 🌈 Modos de dificuldade (velocidade, gravidade, gap);
- 🎞️ Animações de partículas ao colidir;
- 📱 Layout ainda mais adaptado para telas pequenas.

---

## 👨‍🏫 Sobre o Autor

Desenvolvido como exercício de **vibecoding** para o processo seletivo de **Instrutor(a) de Programação**.

> *"Ensinar é a melhor forma de aprender — e um jogo é uma ótima desculpa para praticar fundamentos."*

---

## 📄 Licença

Este projeto é de uso livre para fins educacionais. Sinta-se à vontade para estudar, modificar e usar em aulas. 🚀
