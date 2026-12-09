# Créditos de terceiros

## Guia do Exilado (simulador de craft, regex e filtro de itens)

`craft-engine.js`, a pasta `src/craft/data/`, `regex-engine.js`, `regex-data.js` e os arquivos `filter-parser.js`, `filter-intents.js`, `filter-view.js` e `filter-paths.js` vêm de https://github.com/zahduk/guia-do-exilado.

```
MIT License

Copyright (c) 2026 Guia do Exilado contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Guia do Exilado (recompensas da campanha)

`rewards.json` reúne `campaign-bonuses.json` do Guia do Exilado (MIT, nos termos do texto acima), conferido por eles com o PoE2DB.

## Exile-UI (modificadores de mapa)

Os padrões de modificadores de mapa em `regex-data.js` derivam do Exile-UI (https://github.com/Lailloken/Exile-UI),
licença MIT, Copyright (c) 2022 Lailloken, nos mesmos termos do texto acima.

## Exile-UI (posições das casas do baú)

`stash-tabs.json` e o cálculo em `stash.js` derivam do Exile-UI, licença MIT, Copyright (c) 2022 Lailloken,
por meio do Guia do Exilado. A aba de pedras-guia foi medida neste projeto.
`stash-tabs-poe1.json` (abas do PoE 1) vem do mesmo Exile-UI.

## Arte das classes

A arte de fundo por classe e ascendência é lida da instalação do Path of Building do próprio jogador, em tempo de execução.
Ela pertence à Grinding Gear Games e não é distribuída com o Open PoE.

## Guia do Exilado e Exile-UI (desenhos das áreas)

Os desenhos em `src/campaign/layouts/` e o `zone-layouts.json` vêm do Guia do Exilado (MIT), que os traçou a partir dos mapas do Exile-UI (MIT, Copyright (c) 2022 Lailloken), nos mesmos termos do texto acima.

`scripts/craft-dados.js` lê as páginas do PoE2DB com o mesmo método do Guia do Exilado (MIT) para os demais tipos de item.

## Figuras dos itens

`src/shared/item-art.json` traz só o nome de cada item e o caminho da figura, tirados do RePoE (https://repoe-fork.github.io).
As figuras pertencem à Grinding Gear Games, não vão dentro do Open PoE e são baixadas pelo seu computador quando aparecem na tela.

No PoE 1 a arte da ascensão vem da folha de figuras do pacote oficial da árvore de passivas (https://github.com/grindinggear/skilltree-export), baixada pelo seu computador.

## Árvore de passivas

No PoE 1, os dados e os ícones vêm do pacote oficial da árvore (https://github.com/grindinggear/skilltree-export); no PoE 2, da instalação do Path of Building do próprio jogador.
Os ícones pertencem à Grinding Gear Games e não vão dentro do Open PoE.

## poe.ninja

As cotações e as classes mais usadas por liga vêm do poe.ninja (https://poe.ninja), consultado pelo seu computador. O Open PoE não é afiliado ao poe.ninja.

## Exile-UI (desenhos dos mapas do PoE 1)

Os desenhos das áreas do PoE 1 são do Exile-UI (https://github.com/Lailloken/Exile-UI), licença MIT, Copyright (c) 2022 Lailloken.
Não vão dentro do Open PoE: o seu computador os baixa de lá quando aparecem. `src/campaign/layouts-poe1.json` traz só a lista.

## PoE2DB

Os modificadores, níveis e pesos em `src/craft/data/` e os textos em `regex-data.js` foram coletados pelo Guia do Exilado em https://poe2db.tw.
Os nomes em português das bases de arcos, anéis, amuletos e cintos e dos tipos de habilidade também vêm do PoE2DB.
São dados do jogo, que pertencem à Grinding Gear Games.

`src/shared/names-pt.json` (passivas, gemas, classes, bases e os itens cotados que o site de trocas não lista, em português) é gerado por `scripts/nomes-pt.js` a partir do PoE2DB, do PoEDB (https://poedb.tw) e do RePoE.
Os textos em português das bases e modificadores do PoE 1 e os nomes das áreas da campanha vêm do RePoE (https://repoe-fork.github.io/Portuguese). O que não tinha texto oficial foi traduzido neste projeto.

## NeverSink (filtros de itens)

Os filtros base são baixados, a pedido do jogador, dos repositórios oficiais https://github.com/NeverSinkDev/NeverSink-Filter-for-PoE2
e https://github.com/NeverSinkDev/NeverSink-Filter, licença MIT, Copyright (c) NeverSink. Não são distribuídos com o Open PoE.

## exile-leveling (guia da campanha do PoE 1)

`route-poe1.json` é a rota de https://github.com/HeartofPhos/exile-leveling, com os nomes das áreas e missões de lá, convertida para este app e traduzida para o português.

```
MIT License

Copyright (c) 2025 HeartofPhos

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Path of Building (dados do simulador de craft do PoE 1)

`src/craft/data/poe1.json` reúne bases, modificadores, pesos, essências, bancada e influências de https://github.com/PathOfBuildingCommunity/PathOfBuilding. A lista de fósseis vem de https://repoe-fork.github.io (RePoE; o conteúdo é da Grinding Gear Games).
São dados do jogo, que pertencem à Grinding Gear Games.

```
Path of Building Community:

Copyright (c) 2016 David Gowor

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Wiki (dados e nomes)

`src/wiki/data-poe1.js` e `data-poe2.js` são gerados por `scripts/wiki.js` a partir dos dados do Path of Building (https://github.com/PathOfBuildingCommunity, MIT), do RePoE (https://github.com/repoe-fork) e dos nomes oficiais em português já usados pelo app (PoE2DB). Traduções de modificadores vêm do Guia do Exilado (MIT, texto acima). A arte dos itens pertence à Grinding Gear Games e é baixada do RePoE na hora de mostrar.
