## Desenhando formas geométricas

O projeto codeblocks possui o arquivo draw.cpp que implementa várias funções para desenho de formas, tais como ellipse(), rect(), line(), point(), quad(), triangle(). Essas funções são implementadas usando os recursos da biblioteca SFML e visam facilitar a implementação do jogo.

```cpp {.line-numbers}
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

No caso do código acima, é desenhado um círculo de tamanho 100x100 e centro no pixel (400,300). Para isso, usamos a função ellipse([coordenada_centro x],[coordenada_centro y], [largura], [altura]). 

