# Site raiz de jc-juunior.github.io

Este repositório existe para servir o arquivo `/.well-known/assetlinks.json`,
que liga o app Android do **JK Finanças** ao site
[jc-juunior.github.io/JK-Financas](https://jc-juunior.github.io/JK-Financas/).
Com ele, o app abre em tela cheia, sem a barra de endereço.

- `.well-known/assetlinks.json`: identificação do app Android (pacote e impressão digital da chave de assinatura).
- `.nojekyll`: faz o GitHub Pages publicar a pasta `.well-known`.
- `index.html`: redireciona a raiz para o JK Finanças.

O código do app fica em [JK-Financas](https://github.com/jc-juunior/JK-Financas).
