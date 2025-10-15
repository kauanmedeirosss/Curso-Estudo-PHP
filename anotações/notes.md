## Sobre estrutura e pastas
* `pasta` assets -> é uma pasta para recursos estáticos, esse padrão de pasta tem como objetivo principal guardar os arquivos css (claro, tem outros tipos, mas esse é o mais comum).

## Links auxiliares
* https://fonts.google.com
  - Se trata do site oficial da google para obter fontes.
  - Para usar uma fonte é bem simples:
    * Clicamos na fonte desejada
    * Clicamos no botão `Get font`
    * Clicamos em `Get embed code`
    * Copiamos o código após selecionar o tipo de desenvolvimento (web, android...)
    * Colamos no index.html, no head, abaixo da tag meta
  - Explicação de cada linha colada:
    * 1ª -> "Avisa" pro navegador: "Ei, vamos conectar com o servidor das fonts do Google"
    * 2ª -> "Avisa" pro navegador conectar com outro servidor que tem os arquivos das fonts
    * 3ª -> Essa é a que efetivamente carrega a fonte que será usada

* https://cssgenerator.org
  - Site que auxilia na criação de elementos visuais

## Extensões interessantes do VS Code
* Material Icon Theme, de Philipp Kief
  - Deixa os ícones dos arquivos mais bonitinhos na IDE, de acordo com o tipo do arquivo
* Live Server (Five Server), de Yannick
  - Atualiza o código conforme vai salvando (Ctrl + S) o arquivo