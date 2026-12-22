# Obsidiana

![O nome OBSIDIANA em letras lavanda gigantes, com um busto de vidro preto e fendas de luz violeta na frente](capa.jpg)

Uma escultura digital de vidro preto com um dia inteiro dentro. A página dura 24 horas e a rolagem é o relógio: a pedra abre os olhos, se quebra, vira pó, gravura, brasa e óleo, e volta a dormir.

## Rodar no computador

A página busca os dados da escultura em arquivos separados, então precisa de um servidor local. Abrir o `index.html` com dois cliques não basta.

```
python3 -m http.server 8000
```

Depois é só abrir `http://localhost:8000`.

## Arquivos

| Arquivo | O que tem |
| --- | --- |
| `index.html` | textos, estilo, shaders e roteiro da rolagem |
| `pedra.json` | o busto: 46 cacos, 85.163 triângulos |
| `letras.json` | contornos das letras em três larguras |
| `fonte.css` | a fonte, embutida |
| `capa.jpg` | imagem de capa, usada só aqui e em links compartilhados |

## Como é feito

WebGL 2 e JavaScript puros, sem biblioteca. Cada letra existe em três larguras (50, 100 e 150) e a placa de vídeo interpola entre elas, então qualquer palavra preenche qualquer caixa sem deformar o traço. O busto foi quebrado de antemão, e cada caco gira e viaja sozinho.

Quem prefere menos movimento no sistema vê a página sem animação contínua. Sem WebGL 2, ela vira uma versão só de texto e letra.

## Créditos

- Letra: [Anybody](https://github.com/Etcetera-Type-Co/Anybody), de Tyler Finck, licença SIL Open Font 1.1 (`OFL-Anybody.txt`)
- Busto: modelado sobre a malha base do [MakeHuman](https://github.com/makehumancommunity/makehuman), CC0
