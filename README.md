# Fox: Robô para Robocode

Robô de batalha escrito em Java para o [Robocode](https://robocode.sourceforge.io/), jogo em que robôs programados competem em uma arena.

## Estratégia

- **Movimento:** segue até a parede e percorre as bordas da arena, virando 90 graus nos cantos
- **Radar:** gira de forma independente do corpo e acompanha o inimigo encontrado
- **Mira:** aponta o canhão para a posição atual do inimigo
- **Tiro:** ajusta a potência de acordo com a precisão da mira, a distância e a energia restante

## Como usar

Pré-requisito: Robocode instalado.

1. Na pasta de instalação do Robocode, crie a pasta `robots/Fox`.
2. Copie o arquivo `Fox.java` para ela.
3. Abra o Robocode e compile o robô em **Robot > Source Editor**.
4. Crie uma batalha em **Battle > New** e adicione o `Fox`.

A pasta precisa se chamar `Fox`, porque esse é o nome do pacote no código.

## Estrutura

| Arquivo | Conteúdo |
| --- | --- |
| `Fox.java` | Código do robô |
| `Fox.class` | Versão compilada |

## Autor

**Gustavo Henrique Alves Maciel** · [GitHub](https://github.com/gus7avoh) · [LinkedIn](https://www.linkedin.com/in/gustavoham/)
