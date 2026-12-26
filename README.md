# Open PoE

Overlay gratuito para Path of Exile 1 e 2, em português e inglês, feito para quem está começando. Não afiliado à Grinding Gear Games. This product isn't affiliated with or endorsed by Grinding Gear Games in any way.

## O que ele faz

| | PoE 2 | PoE 1 |
|---|:-:|:-:|
| Preço de itens e cotações das moedas, com figura | ✔ | ✔ |
| Guia da campanha sobre o jogo, com os desenhos dos mapas | ✔ | ✔ |
| Recompensas permanentes da campanha (o que falta pegar) | ✔ | ✔ |
| Meu personagem: gemas da build com figura, seguir uma build por link | ✔ | ✔ |
| Meu personagem: árvore de passivas com ícones, zoom, busca e a ordem para pegar | ✔ | ✔ |
| Meu personagem: vida, resistências e o que melhorar | ✔ | |
| Classes em alta: as mais usadas em cada liga (dados do poe.ninja) | ✔¹ | ✔ |
| Este item é melhor que o meu? (com o Path of Building) | ✔ | ✔ |
| Valor do baú | ✔ | ✔ |
| Filtros de Drops | ✔ | ✔ |
| Buscas do jogo (regex) | ✔ | ✔ |
| Simulador de craft | ✔ | ✔ |
| Wiki: itens, únicos, gemas, passivos e modificadores | ✔ | ✔ |

<sub>¹ No PoE 2 aparece quando o poe.ninja tiver números de uma liga oficial em andamento.</sub>

**Dois idiomas:** o app inteiro fica em português ou em inglês, e nas buscas por nome você digita em qualquer um dos dois, com ou sem acento. Dá para copiar o nome de um guia em inglês e ver o item em português.

**Configurações:** a engrenagem no canto da janela principal reúne jogo, liga, idioma e o que aparece por cima do jogo. A atualização fica no menu lateral: o app procura de hora em hora e o botão pisca quando há versão nova.

**Path of Exile 1:** os mesmos atalhos, com as regras do jogo: preço de itens (links, gemas, tier de mapa, influências e resistências somadas), cotações em Divine e Chaos, guia dos 10 atos, buscas por cores e links, comparação com o Path of Building, valor do baú e simulador de craft (orbes, essências, fósseis, bancada e influências; Ctrl+C traz o item do jogo). O app reconhece qual jogo está na frente; dá para trocar nas Configurações.

## Baixar

Pegue o instalador na [versão mais recente](https://github.com/dennysnascimento/open-poe/releases/latest) (Windows). Depois de instalado, o app se atualiza sozinho. Como o instalador não é assinado, o Windows pode avisar que o editor é desconhecido: "Mais informações" › "Executar assim mesmo".

Prefere não instalar? Baixe o **.zip portátil** (OpenPoE-portatil-X.zip) na mesma página, descompacte em qualquer pasta e abra "Open PoE.exe". Na versão portátil o app avisa quando há versão nova, mas você baixa o .zip novo (ela não se atualiza sozinha).

## Como usar

O jogo precisa estar em modo janela ou janela sem borda.

### Atalhos

| Atalho | O que faz |
|---|---|
| **F3** | Compara o item sob o mouse com o que você usa |
| **Shift+F3** | Marca o item sob o mouse como "estou usando este" |
| **F4** | Menu das buscas favoritas |
| **F5** | Vai para o esconderijo |
| **F6** | Valor do baú aberto |
| **F7** | Painel de preço do item sob o mouse |
| **F8** | Preço médio rápido, na barra |
| **F9** | Sai para a seleção de personagens |
| **Ctrl+Alt+Home** | Abre a janela principal (ou o ícone ao lado do relógio) |
| **Ctrl+Alt+PageDown** / **PageUp** | Próximo passo / passo anterior do guia |
| **Ctrl+Alt+End** | Fecha o app |

De F3 a F9, os atalhos só valem com o jogo (ou o próprio app) na frente: em outros programas as teclas funcionam normalmente. Ctrl+Alt+Home e Ctrl+Alt+End valem sempre.

### Preço de itens (F7 e F8)

**F8** mostra na barra o preço médio do item e quanto ele muda, em %, o ataque e a defesa da sua build. Também serve para pilhas de moedas. "Ajustar atributos" abre o painel para marcar e desmarcar o que conta.

**F7** abre o painel completo. O que aparece depende de você ter uma build salva no Path of Building:

- **Com build:** os anúncios são comparados com o seu personagem, com o ganho de dano e de resistência em %. Dá para ordenar pelo maior ganho ou pelo ganho pelo preço. Nas joias, vale o melhor encaixe da árvore.
- **Sem build:** você escolhe entre "Quanto vale?", "Comprar igual ou melhor", "Ver os mais fortes" e "Melhorar o meu".

No painel você também encontra:

- **Filtros:** como comprar (imediata, pessoal ou qualquer), atributos obrigatórios e bloqueados, preço máximo e outros.
- **Compra:** "Direta" leva ao esconderijo do vendedor; "Mensagem" é por conversa.
- **Comprar no site:** abre o anúncio exato no navegador, e o painel continua aberto.
- **Achar o melhor para mim:** calcula quanto cada atributo vale para a sua build e abre no navegador os itens com nota maior que a do seu, do mais barato ao mais caro. Para ver primeiro os de maior nota, clique em "Sum" num resultado. O site só aceita essa busca de quem está logado.

Para procurar uma melhora, aperte F7 em qualquer item do tipo que você quer trocar: não precisa ser o que você usa.

### Este item é melhor que o meu? (F3)

Mostra o que muda na sua build se você trocar pelo item sob o mouse, com o mesmo cálculo do Path of Building:

- uma linha por estatística, com o que você ganha ▲ e o que perde ▼ (dano, vida, escudo, mana, espírito, resistências…);
- nos anéis, duas colunas, uma para cada anel que você usa;
- sem veredito: os números falam por si.

**Trocou de equipamento?** Aperte **Shift+F3** sobre o item que você está vestindo, e as comparações passam a usar ele, sem abrir o Path of Building. Apertar de novo no mesmo item desfaz (nos anéis, antes passa para o outro lado). A marcação vale até você salvar de novo no Path of Building a build com os seus itens.

**Sem Path of Building:** marque na janela principal os tipos da sua habilidade, os mesmos que aparecem na gema. O F3 então diz se o item aumenta o seu dano, mas não quanto.

### Meu personagem

- **Como você está:** vida, resistências, dano e o maior golpe que você aguenta.
- **O que melhorar primeiro:** clique no item para ver os atributos, marcar o que importa e abrir a busca no site oficial.
- **Gemas e equipamentos** da build, com figura.
- **Árvore de passivas** como no jogo, com os próximos pontos em ordem. Arraste, aproxime, pare o mouse para ler e procure em português ou inglês.
- **Seguir esta build:** cole um link (pobb.in, maxroll, poe.ninja, poe2db ou pastebin) ou o código do Path of Building.

Você pode trocar uma gema ou um suporte da build que segue: a troca vai para uma cópia "(ajustada)", e a original não é mexida. Também pode marcar os passivos que já pegou, clicando na árvore ou em "Peguei".

**Para ver os seus números:** importe o seu personagem no Path of Building, salve e escolha essa build em "Build que sigo", na janela principal. Quando trocar de equipamento, importe e salve de novo.

### Guia da campanha

- A barra mostra a etapa da área em que você está, inclusive ao abrir o app.
- Os desenhos mostram os caminhos possíveis da área. Clique no parecido com o seu para ampliar e ver as continuações.
- No PoE 2, aparece também a recompensa da área, com a figura do item.
- O **×** fecha o aviso ou esconde a barra. Ela fica embaixo, no centro; arraste para mudar de lugar.

**Recompensas permanentes** (espírito, resistência, pontos passivos…): a barra avisa quando você entra na área e, se você sair sem marcar, pergunta se pegou.

- O jogo não informa o que foi pego. Quem importa o personagem no Path of Building 2 e salva tem os bônus de atributos marcados sozinhos; os pontos passivos e as bancadas você marca na janela principal.
- Entrar na primeira área com um personagem novo desmarca tudo. Chegar aos mapas marca todas, uma única vez.
- Os Atos 5 e 6 do PoE 2 já têm as recompensas na lista, mas ainda não têm o passo a passo.

### Valor do baú (F6)

Com o baú aberto, aperte **F6**: o app lê a aba uma vez e mostra o preço de cada pilha e o total em Divine, da aba e de todas as que você já leu.

- Abas aceitas: moedas, fenda, abismo, expedição, delírio, ritual, fragmentos e essências.
- Os preços somem sozinhos depois de 30 segundos ou com o mouse sobre o baú. Aperte F6 de novo para atualizar.

### Economia

Cotações por categoria, com o gráfico dos últimos 7 dias e a variação em verde ou vermelho.

A liga é escolhida nas Configurações ou nessa tela. Em **Auto**, vale a temporada atual informada pelo site oficial. Se a liga escolhida acabar, o app volta sozinho para o automático.

### Simulador de craft

- Mostra a chance de cada modificador ao usar orbes, essências, presságios e ossos.
- **Ctrl+C** num item do jogo o traz para o simulador, para continuar o craft nele. Ctrl+V também funciona.
- **Somente o que possuo** usa o que o "Meu baú" contou.
- **Simular:** escolha os atributos que quer e o material, e ele diz em quantos usos costuma sair e quanto separar para ter 90% de chance.

O [Craft of Exile](https://beta.craftofexile.com/?game=poe2) também abre pela janela principal.

### Buscas do jogo (F4)

Monta o texto de busca do jogo (regex) para vendedor, mapas, tablets, relíquias e bases, com biblioteca e buscas salvas. No jogo, **F4** abre as favoritas: aperte de 1 a 9 ou clique, e a busca é colada no campo.

### Filtros de Drops

Filtros para os dois jogos a partir do NeverSink, que se atualiza sozinho, ou do que você já segue.

- Os 7 níveis do NeverSink e perfis prontos.
- Cor, tamanho, feixe, ícone no mapa e som (do jogo ou o seu `.mp3`/`.wav`), com cor própria por item.
- Vários filtros na lista do jogo, com o nome que você quiser.

### Esconderijo e troca de personagem

- **F5** manda `/hideout` no chat, e **F9** manda `/exit`.
- O **botão do esconderijo** faz o mesmo que o F5 com um clique. Ele só aparece com o jogo na frente; arraste pela borda para mudar de lugar ou desligue nas Configurações.
- Quando chega um sussurro de compra, a barra mostra quem é, o que quer e por quanto, com um bipe.

### Privacidade

- O app só lê um item quando você aperta F3, F7 ou F8: ele faz um Ctrl+C e devolve o que estava na sua área de transferência. A tela é lida só quando você aperta a tecla.
- Se um item não for lido, o motivo fica em `%APPDATA%\Open PoE\leitura.log`, só no seu computador e sem o texto do item. O arquivo recomeça a cada abertura do app.

### Sugestões

Sugestões e problemas: abra uma [issue](https://github.com/dennysnascimento/open-poe/issues).

## Apoie o projeto

O Open PoE é gratuito, não tem anúncios e é feito por uma pessoa no tempo livre. Se ele te ajuda, um Pix de qualquer valor ajuda a manter o app atualizado a cada patch. É totalmente opcional: tudo funciona igual sem ele.

<p align="center"><img src="apoio-pix.png" alt="QR Code do Pix" width="220"></p>
<p align="center"><sub>Escaneie com o app do seu banco ou use o Pix copia e cola:</sub></p>

```
00020126580014br.gov.bcb.pix013679d5cb76-de39-42ed-891e-96359b99f9065204000053039865802BR5917DENNYSHNASCIMENTO6009Sao Paulo610901227-20062230519daqr1381987755894066304D899
```

## Licença e créditos

MIT (veja LICENSE; licenças de terceiros em CREDITOS.md). O motor e os dados do simulador de craft vêm do [Guia do Exilado](https://github.com/zahduk/guia-do-exilado), assim como a ideia de procurar primeiro os atributos que mais ajudam a build. O `pob.lua` roda o [Path of Building 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) sem janela, no mesmo modelo do HeadlessWrapper dele (MIT). Desenhos dos mapas e posições do baú derivados do [Exile-UI](https://github.com/Lailloken/Exile-UI) (MIT). Figuras e nomes dos itens pelo [RePoE](https://repoe-fork.github.io); as figuras são da Grinding Gear Games. Cotações e classes por liga do [poe.ninja](https://poe.ninja). Árvore do PoE 1 do [pacote oficial](https://github.com/grindinggear/skilltree-export). Path of Exile é marca da Grinding Gear Games.
