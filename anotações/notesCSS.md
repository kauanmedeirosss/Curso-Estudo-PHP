# Entendendo comandos
* `box-sizing`
  - border-box: se uma caixa é definida como 100px por 100px, essa medida será aplicada a toda a box (conteúdo e os demais 3 elementos)
  - content-box: se uma caixa é definida como 100px por 100px, essa medida será aplicada ao conteúdo, sem levar em consideração padding, borda e margem

# Explicando algumas palavras recorrentes:
* Width - Largura
* Height - Altura
* PADDING - A "almofada" interna
* BORDA (Border) - A "moldura"
* MARGIN - O "espaço pessoal" externo

# Unidades de medida e a importância do `vh`
## px (Pixels)
* Unidade absoluta/fixa
* 1px = 1 ponto na tela
* Não muda independente do tamanho da tela

## vh (Viewport Height)
* Unidade relativa/dinâmica
* 1vh = 1% da altura da tela visível (viewport)
* 100vh = Toda a altura da tela do usuário

## Diferença prática:
* Se usar height: 800px → Sempre 800px, mesmo em telas menores
* Se usar height: 100vh → Sempre ocupa a tela toda, em qualquer dispositivo