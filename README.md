# Super DragonBall Jewelled

Jogo estilo *Bejeweled* (match-3) com temática de Dragon Ball desenvolvido em **C** utilizando a biblioteca **SDL 1.2**, como trabalho final da disciplina de **Computação I** do curso de Ciência da Computação da **UFRRJ/IM** (semestre 2013.1).

- **Autores:** Douglas Castro da Silva, Douglas Moraes e Renan Procopio
- **Professor:** Filipe Braida
- **Vídeo de demonstração:** https://www.youtube.com/watch?v=bO-Xd1dZOyY

## Sobre o jogo

O jogador controla um tabuleiro 8x8 de esferas coloridas e deve trocá-las de posição com o mouse para formar combinações de 3 ou mais peças iguais.

### Mecânicas e pontuação

- **Combinação de 3 peças:** 50 pontos por peça
- **Combinação de 4 ou 5 peças:** 70 pontos por peça
- **Combinação de 6 ou mais peças:** 100 pontos por peça
- **Sistema de dicas:** clicar no Mestre Kame exibe uma jogada possível ao custo de 100 pontos
- **Fim de jogo:** ocorre quando a barra de tempo se esgota (Goku atravessa a parte superior da tela) ou quando não há mais movimentos possíveis
- **Ranking de recordes:** salvo localmente em arquivo binário (`jogo/recordes.bin`) e acessível pelo menu inicial

### Recursos implementados

- Animação de introdução e efeitos gráficos de troca, explosão e queda das peças
- Menu inicial (`Play` e `Recordes`) e tela de pausa
- Trilha sonora e efeitos sonoros com `SDL_mixer`
- Renderização de texto e pontuação com `SDL_ttf`
- Persistência e ordenação dos melhores recordes

## Estrutura do repositório

| Caminho | Descrição |
|---|---|
| `jogo/Jogo.c` | Código-fonte principal do jogo em C (SDL 1.2) |
| `jogo/images/` | Sprites, cenários e elementos de interface |
| `jogo/sound/` | Músicas e efeitos sonoros (`.wav` e `.mp3`) |
| `jogo/ARIAL.TTF`, `rec.ttf`, `recorde.ttf` | Fontes utilizadas na interface |
| `jogo/recordes.bin` | Arquivo binário de persistência dos recordes |
| `jogo/back/` | Códigos intermediários e backups do desenvolvimento |
| `Manual.txt` | Manual original entregue com o trabalho |
| `Super DragonBall Jewelled.pdf` / `.pptx` | Slides de apresentação do projeto |
| `LICENSE` | Licença do repositório |

> **Nota:** Repositório preservado com fins históricos da disciplina (2013.1), mantendo os arquivos de backup e binários originais.

## Como compilar e executar (Linux)

O projeto utiliza **SDL 1.2**. Em distribuições baseadas em Debian/Ubuntu:

```bash
# Instalar dependências da SDL 1.2
sudo apt-get install libsdl1.2-dev libsdl-image1.2-dev libsdl-mixer1.2-dev libsdl-ttf2.0-dev

# Entrar na pasta do jogo e compilar
cd jogo
gcc Jogo.c -o jogo -lSDL -lSDL_image -lSDL_mixer -lSDL_ttf

# Executar
./jogo
```