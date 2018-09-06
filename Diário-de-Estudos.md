06/09/2018 - Adicionei um pequeno exemplo trabalhando com TileMap, que foi um dos desafios propostos em nosso último encontro, está no arquivo dude-caminhando.html. Utilizei o software Tiled (https://www.mapeditor.org/) para gerar o JSON do map. Além de ter que entender os recursos do Phaser em relação ao uso do tilemap, destacando a seguinte sequência de código:

`game.load.tilemap();`
`var map = game.add.tilemap();`
`map.addTilesetImage();`
`var layer = map.createLayer();`
`layer.resizeWorld();`
`layer.wrap = true;`

Também foi necessário trabalhar com os recursos de "câmera" da biblioteca Phaser, ex: `game.camera.x += 5;`

Uma observação é que ao executar "diretamente" o exemplo de tilemap no Chrome irá dar um erro de "Cross Origin" ao carregar o JSON do tilemap. Isso pode ser resolvido abrindo ou arquivo no MS Edge ou melhor ainda acessando o arquivo por meio de um servidor web local, pode ser o Apache ou um mais simples o pacote http-server do npm: https://www.npmjs.com/package/http-server