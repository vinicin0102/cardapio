# Pitz Burguer · Cardápio digital

Cardápio para abrir no celular pelo QR code. É um site estático (HTML, CSS e JavaScript puro), sem build.

## Como mudar preços

Abra `index.html` e procure o bloco `PREÇOS: edite aqui`, no fim do arquivo. Cada item fica numa linha, por exemplo:

```js
['01', 'HAMBÚRGUER', 'Pão, bife, alface, tomate, milho e batata palha', [19, 27, 28, 30, 38]],
```

Os cinco números dos lanches seguem a ordem dos bifes: comum, frango ou lombo, picanha, artesanal 140 g, filé mignon.

Depois de salvar e enviar para o GitHub (`git push`), a Vercel publica a nova versão sozinha.

## Pastas

- `index.html`: o cardápio digital
- `img/`: fotos de referência (Unsplash, uso comercial livre). Troque pelas fotos dos seus pratos mantendo o mesmo nome de arquivo.
- `impressao/`: cardápio A4 para a gráfica (PDF com 4 páginas), uma imagem PNG de cada página, o QR code do site e o display de mesa com o QR (4 por folha A4). Essa pasta não vai para o site.
