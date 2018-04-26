Welcome to the Project-I---Felipe-Brothers wiki!

Inicialmente, consideremos uma visão inicial do projeto.


O jogo inicia com mario_level_test.py, que contem a chamada da função main e contém o "game loop".
Tem-se a definição das diferentes telas de exibição:

* menu inicial
* tela de loading
* game over
* timeout
* nivel do jogo

Cada tela é definida em um arquivo .py diferente. 

O nível (assim como futuros níveis), é definido em um arquivo diferente. No qual são indicados o background desejado, os obstáculos, a distribuição de inimigos do nível, blocos para as plataformas e presença de power-ups. Naturalmente, tem-se também as colisões.

A pasta 'components' contem código para partes isoladas a serem aplicadas nas fases. O personagem a ser controlado, os inimigos e os blocos são definidos. Tem-se a obtenção das imagens a partir dos arquivos, sequência de frames para as animações e outros comportamentos desejados.

Na pasta 'resources' tem-se os gráficos utilizados diretamente ou indiretamente na construção do jogo. No caso da adição de efeitos sonoros, por exemplo, espera-se adicioná-los nesta seção para manter a organização.