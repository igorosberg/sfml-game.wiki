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
    RenderWindow window(sf::VideoMode(800, 600), "Meu jogo!", Style::Default, settings);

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
        ellipse(window, 400, 300, 100, 100);

        display(window);
    }

    return 0;
}
```

No caso do código acima, é desenhado um círculo de tamanho 100x100 e centro da tela (320,240). Para isso, usamos a função ellipse([coordenada_centro x],[coordenada_centro y], [largura], [altura]). O resultado da execução desse código aparece na imagem abaixo.

![](https://github.com/igorosberg/sfml-game/blob/master/tutorial/imagem03.png) 

Podemos também brincar com a aparência dessas formas. No seu main.cpp, digite o código seguinte:

```cpp
int main() {

    //cria a janela
    ContextSettings settings;
    settings.antialiasingLevel = 8;
    RenderWindow window(sf::VideoMode(800, 600), "Meu jogo!", Style::Default, settings);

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

