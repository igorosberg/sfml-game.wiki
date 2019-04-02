## Desenhando formas geométricas

O projeto codeblocks possui o arquivo draw.cpp que implementa várias funções para desenho de formas, tais como ellipse(), rect(), line(), point(), quad(), triangle(). Essas funções são implementadas usando os recursos da biblioteca SFML e visam facilitar a implementação do jogo.

Digite o código abaixo no seu arquivo main.cpp

```cpp
#include <SFML/Graphics.hpp>
#include <SFML/Audio.hpp>
#include "draw.h"

using namespace draw;
using namespace sf;

int main() {

    //cria a janela
    ContextSettings settings;
    settings.antialiasingLevel = 8;
    RenderWindow window(VideoMode(640, 480), "Meu jogo!", Style::Default, settings);

    //define a cor de fundo como preto
    background(0,0,0);

    //início do laço principal do jogo
    while (window.isOpen())
    {
        Event event;
        while (window.pollEvent(event))
        {
            if (event.type == Event::Closed)
                window.close();
        }

        clear(window);

        //Desenha uma ellipse
        ellipse(window, 320, 240, 100, 100);

        display(window);
    }

    return 0;
}
```

No caso do código acima, é desenhado um círculo de tamanho 100x100 e centro da tela (320,240). Para isso, usamos a função ellipse([coordenada_centro x],[coordenada_centro y], [largura], [altura]). O resultado da execução desse código aparece na imagem abaixo.

![](https://github.com/igorosberg/sfml-game/blob/master/tutorial/imagem03.png) 

Podemos também brincar com a aparência dessas formas. No seu main.cpp, digite o código seguinte:

```cpp
#include <SFML/Graphics.hpp>
#include <SFML/Audio.hpp>
#include "draw.h"

using namespace draw;
using namespace sf;

int main() {

    //cria a janela
    ContextSettings settings;
    settings.antialiasingLevel = 8;
    RenderWindow window(VideoMode(640, 480), "Meu jogo!", Style::Default, settings);

    //define a cor de fundo
    background(0,0,0);

    //início do laço principal do jogo
    while (window.isOpen())
    {
        Event event;
        while (window.pollEvent(event))
        {
            if (event.type == Event::Closed)
                window.close();
        }

        clear(window);

        noFill();
        stroke(0, 0, 255);
        ellipse(window, 200, 100, 120, 60);
        noStroke();
        fill(255, 0, 0);
        rect(window, 200, 200, 80, 80);
        stroke(60, 150, 60);
        strokeWeight(3);
        line(window, 100, 300, 400, 400);

        display(window);
    }

    return 0;
}
```

O resultado da compilação e execução do código acima é mostrado na imagem abaixo

![](https://github.com/igorosberg/sfml-game/blob/master/tutorial/imagem02.png)

A linha `RenderWindow window()` cria uma janela com tamanho 640x480, e a linha `background()` define sua cor de fundo. As funções fill() e stroke(), definem as cores de preenchimento e de contorno, respectivamente. Uma vez utilizadas essas funções, seus efeitos valerão para todas as formas declaradas abaixo. noFill() e noStroke() retiram o preenchimento e o contorno, respectivamente, e strokeWeight() define uma espessura para o contorno da forma. Essas funções são implementadas no arquivo [draw.cpp](https://github.com/igorosberg/sfml-game/blob/master/codeblocks-project/smfl-game/draw.cpp) usando os recursos da biblioteca SFML e visam facilitar a implementação do jogo.

## Reconhecendo eventos do mouse

Agora vejamos algo mais interessante...

O laço `while(window.isOpen()){}` ficará se repetindo no decorrer da execução do programa. Nele poderemos fazer algo mudar seu valor ao longo do tempo. Um exemplo é a posição da ellipse, que pode ser alterada de acordo com a posição do mouse! Escreva o código abaixo no arquivo main.cpp para implementar esse comportamento.

```cpp
#include <SFML/Graphics.hpp>
#include <SFML/Audio.hpp>
#include "draw.h"

using namespace draw;
using namespace sf;

int main() {

    //cria a janela
    ContextSettings settings;
    settings.antialiasingLevel = 8;
    RenderWindow window(VideoMode(640, 480), "Meu jogo!", Style::Default, settings);

    //define a cor de fundo
    background(255,255,255);

    clear(window);
    noFill();
    stroke(0,0,0);

    //início do laço principal do jogo
    while (window.isOpen())
    {
        Event event;
        while (window.pollEvent(event))
        {
            if (event.type == Event::Closed)
                window.close();
        }

        if (Mouse::isButtonPressed(Mouse::Button::Left)) {
            ellipse(window, Mouse::getPosition(window).x, Mouse::getPosition(window).y, 100, 100);
            display(window);
        }
    }

    return 0;
}
```
O teste `if (Mouse::isButtonPressed(Mouse::Button::Left))` verifica se o usuário está pressionando o botão esquerdo do mouse. Caso esteja, é desenhado um círculo sem preenchimento e com borda preta, na posição corrente do mouse. Veja imagem abaixo.

![](https://github.com/igorosberg/sfml-game/blob/master/tutorial/imagem04.png)

## Gerando números aleatórios

A função random(min, max) também pode ser muito útil para diversas aplicações. O código abaixo desenha linhas com posições de início e fim aleatórias, enquanto o jogador mantém o botão esquerdo do mouse pressionado.

```cpp
#include <SFML/Graphics.hpp>
#include <SFML/Audio.hpp>
#include "draw.h"
#include "util.h"

using namespace draw;
using namespace sf;
using namespace util;

int main() {

    //cria a janela
    ContextSettings settings;
    settings.antialiasingLevel = 8;
    RenderWindow window(VideoMode(640, 480), "Meu jogo!", Style::Default, settings);

    //define a cor de fundo
    background(255,255,255);

    clear(window);
    noFill();
    stroke(0,0,0);

    //início do laço principal do jogo
    while (window.isOpen())
    {
        Event event;
        while (window.pollEvent(event))
        {
            if (event.type == Event::Closed)
                window.close();
        }

        if (Mouse::isButtonPressed(Mouse::Button::Left)) {
            line(window,random(0,640),random(0,480),random(0,640),random(0,480));
            display(window);
        }
    }

    return 0;
}
```

O resultado do código acima é mostrado na imagem abaixo.

![](https://github.com/igorosberg/sfml-game/blob/master/tutorial/imagem05.png)

## Reconhecendo um evento de clique por vez

O código anterior desenha várias linhas loucamente enquanto o usuário mantém o botão esquerdo do mouse pressionado. Mas e se quisermos desenhar uma única linha a cada clique do mouse? Experimente executar o código abaixo e veja o que acontece ao clicar com o botão esquerdo do mouse.

```cpp
#include <SFML/Graphics.hpp>
#include <SFML/Audio.hpp>
#include "draw.h"
#include "util.h"

using namespace draw;
using namespace sf;
using namespace util;

int main() {

    //cria a janela
    ContextSettings settings;
    settings.antialiasingLevel = 8;
    RenderWindow window(VideoMode(640, 480), "Meu jogo!", Style::Default, settings);

    //define a cor de fundo
    background(255,255,255);

    clear(window);
    noFill();
    stroke(0,0,0);

    bool drawline = true;

    //início do laço principal do jogo
    while (window.isOpen())
    {
        Event event;
        while (window.pollEvent(event))
        {
            if (event.type == Event::Closed)
                window.close();
        }

        if (Mouse::isButtonPressed(Mouse::Button::Left)) {
            if(drawline) {
                line(window,random(0,640),random(0,480),random(0,640),random(0,480));
                display(window);
                drawline = false;
            }
        } else {
            drawline = true;
        }
    }

    return 0;
}
```


