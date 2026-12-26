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
| Classes em alta: as mais usadas em cada liga (dados do poe.ninja) | ✔* | ✔ |
| Este item é melhor que o meu? (com o Path of Building) | ✔ | ✔ |
| Valor do baú | ✔ | ✔ |
| Filtros de Drops | ✔ | ✔ |
| Buscas do jogo (regex) | ✔ | ✔ |
| Simulador de craft | ✔ | ✔ |

* No PoE 2 aparece quando o poe.ninja tiver números de uma liga oficial em andamento.

**Dois idiomas:** o app inteiro fica em português ou em inglês, e nas buscas por nome você digita em qualquer um dos dois, com ou sem acento. Dá para copiar o nome de um guia em inglês e ver o item em português.

**Configurações:** a engrenagem no canto da janela principal reúne jogo, liga, idioma, o que aparece por cima do jogo. A atualização fica no menu lateral: o app procura de hora em hora e o botão pisca quando há versão nova.

**Path of Exile 1:** os mesmos atalhos, com as regras do jogo: preço de itens (links, gemas, tier de mapa, influências e resistências somadas), cotações em Divine e Chaos, guia dos 10 atos, buscas por cores e links, comparação com o Path of Building, valor do baú e simulador de craft (orbes, essências, fósseis, bancada e influências; Ctrl+C traz o item do jogo). O app reconhece qual jogo está na frente; dá para trocar nas Configurações.

## Baixar

Pegue o instalador na [versão mais recente](https://github.com/dennysnascimento/open-poe/releases/latest) (Windows). Depois de instalado, o app se atualiza sozinho. Como o instalador não é assinado, o Windows pode avisar que o editor é desconhecido: "Mais informações" › "Executar assim mesmo".

Prefere não instalar? Baixe o **.zip portátil** (OpenPoE-portatil-X.zip) na mesma página, descompacte em qualquer pasta e abra "Open PoE.exe". Na versão portátil o app avisa quando há versão nova, mas você baixa o .zip novo (ela não se atualiza sozinha).

## Como usar

O jogo precisa estar em modo janela ou janela sem borda.

Os atalhos de F3 a F9 só valem com o jogo (ou o próprio app) na frente: em outros programas as teclas funcionam normalmente. Ctrl+Alt+Home (abrir o app) e Ctrl+Alt+End (fechar) valem sempre.

| Atalho | Ação |
|---|---|
| Ctrl+Alt+Home ou ícone na bandeja | janela principal, com um botão para cada função |
| janela principal › Meu personagem | as gemas e os equipamentos com figura; vida, resistências, dano e o maior golpe que você aguenta; o que melhorar primeiro (clique no item para ver os atributos como no jogo, marcar o que importa, ajustar mínimo e máximo e abrir a busca no site oficial); gemas e suportes da build; a árvore de passivas como no jogo (arraste, aproxime, pare o mouse para ler, procure em português ou inglês) com os próximos pontos em ordem; e "Seguir esta build" colando um link (pobb.in, maxroll, poe.ninja, poe2db, pastebin) ou o código do PoB. Dá para ajustar a build que você segue: trocar uma gema ou um suporte (a troca vai para uma cópia "(ajustada)"; a original não é mexida) e marcar os passivos que você já pegou, clicando no desenho da árvore ou em "Peguei" (o app guarda a marcação e o arquivo do PoB não é tocado) |
| F3 | o item sob o mouse (ou o último Ctrl+C): o que muda na sua build se você trocar por ele? (Path of Building). Lista, uma estatística por linha, o que você ganha ▲ e perde ▼ (dano, vida efetiva, vida, escudo, mana, espírito, resistências...), com o mesmo cálculo do próprio Path of Building. Nos anéis, duas colunas: uma para cada anel, com o nome do que você usa ali. Sem veredito: os números falam por si. F3 sobre um item que você está vestindo anota que você o usa (o mesmo que o Shift+F3), para as próximas comparações. Sem Path of Building, marque na janela principal os tipos da sua habilidade (os mesmos que aparecem na gema, e quantos quiser): o F3 diz se o item aumenta o seu dano (não quanto) |
| Shift+F3 | "estou usando este": aperte sobre o item equipado e o F3 (e a busca de upgrade) passam a comparar com ele, sem precisar importar de novo no Path of Building. É uma troca rápida, para testar sem abrir o PoB: vale até a build dos seus itens ser salva de novo. Apertar de novo no mesmo item desfaz (nos anéis, antes passa para o outro lado) |
| F7 | painel de preço do item sob o mouse. Com uma build salva no Path of Building, toda busca compara os anúncios com o seu personagem (ganho de dano e de resistência em %, ordenado por maior ganho ou ganho pelo preço), inclusive para joias, que usam os encaixes da árvore; sem build, há os modos de preço (quanto vale, igual ou melhor, os mais fortes). Filtros: como comprar (imediata, pessoal, qualquer), atributos obrigatórios e bloqueados (lista com busca em português e inglês), preço máximo e outros. Com o jogo na frente, o F3, o F7 e o F8 apertam Ctrl+C nele uma vez para ler o item exato (a sua área de transferência é devolvida). Se um item não for lido, o motivo fica em `%APPDATA%\Open PoE\leitura.log`, só no seu computador, sem o texto copiado ou lido da tela; o arquivo recomeça a cada abertura do app. Sem build (ou aberto por "Ajustar atributos" na barra) aparecem os modos Quanto vale?, Comprar igual ou melhor, Ver os mais fortes e Melhorar o meu, e cada anúncio mostra a taxa em gold. Com build, as colunas são ganho de dano, ganho de resistência e Compra (Direta, que leva ao esconderijo do vendedor, ou Mensagem). "Comprar no site" abre o anúncio exato no seu navegador, onde está o botão de viajar para o esconderijo, e o painel continua aberto |
| F8 | preço médio, na barra, do item sob o mouse (lido com um Ctrl+C, como o F7; também para pilhas de moedas), e quanto ele muda o ataque e a defesa da sua build em %. "Ajustar atributos" abre o painel para marcar e desmarcar o que conta |

| × na barra | fecha o aviso, ou esconde a barra (sair: ícone ao lado do relógio). A barra fica embaixo, no centro; arraste para mudar |
| Economia (menu) | cotações: cotações por categoria, com gráfico dos últimos 7 dias e variação em verde/vermelho (também é o que a janela principal mostra) |
| Simulador de Craft (menu) | simulador de craft (orbes, essências, presságios, ossos) com as chances de cada modificador; Ctrl+C num item no jogo o traz para o simulador (ou Ctrl+V), para continuar o craft nele; "Somente o que possuo" usa o que o "Meu baú" contou no baú; o [Craft of Exile](https://beta.craftofexile.com/?game=poe2) abre pela janela principal |
| Ctrl+Alt+PageDown | próximo passo |
| Ctrl+Alt+PageUp | passo anterior |
| Buscas (menu) | regex da busca do jogo: vendedor, mapas, tablets, relíquias e bases, com biblioteca e salvos |
| — | a janela principal e as telas mostram a arte da sua classe e ascendência, lida do Path of Building instalado |
| Configurações › Meu baú | valor do baú: com o baú aberto, aperte F6: a aba aberta (moedas, fenda, abismo, expedição, delírio, ritual, fragmentos, essências) é lida uma vez, com o preço de 1 e o da pilha em cada casa, e o total em Divine da aba e de todas (quantidades lidas da tela só no F6; somem sozinhos depois de 30 s ou com o mouse sobre o baú; aperte F6 de novo para atualizar); o jogo continua recebendo mouse e teclado. O painel fica no centro, embaixo |
| janela principal › Filtros de Drops | filtro para PoE 1 e 2 a partir do NeverSink (atualizado sozinho) ou do que você segue: perfis prontos, vários filtros na lista do jogo com o nome que você quiser, os 7 níveis do NeverSink, cores, tamanho, feixe, ícone no mapa e som (do jogo ou o seu `.mp3`/`.wav`), com cor própria por item; a busca acha o item em português ou inglês |
| F4 | menu rápido das buscas favoritas: 1–9 ou clique já cola no campo de busca do jogo |
| Simulador de Craft › Simular | no simulador de craft (PoE 1 e 2): escolha os atributos que quer e o material, e ele diz em quantos usos costuma sair e quanto separar para ter 90% de chance |
| F5 | com o jogo na frente, vai para o esconderijo (manda `/hideout` no chat; a sua área de transferência é devolvida) |
| barra da campanha | os desenhos dos caminhos possíveis da área (clique no parecido com o seu: ele amplia e mostra as continuações); no PoE 2, também a recompensa da área com a figura do item |
| F9 | com o jogo na frente, sai para a seleção de personagens (manda `/exit` no chat) |
| Configurações › Botão do esconderijo | botão flutuante sobre o jogo, ligado por padrão e visível só com o jogo na frente: um clique manda `/hideout` no chat. Arraste pela borda para onde quiser |
| Ctrl+Alt+End | fechar |

**Seus itens na build que você segue:** na janela principal, "Build que sigo" é a referência (árvore e habilidades) e "Meus itens vêm de" é a build do PoB onde está o seu personagem importado. O F3 e a busca de upgrade usam as duas juntas. Trocou de equipamento: importe o personagem no PoB e salve.

**O melhor para mim:** no F7 com uma build salva, o botão "Achar o melhor para mim" calcula quanto cada atributo vale para a build e abre no seu navegador os itens com nota maior que a do seu, do mais barato ao mais caro, até o preço que você puser; para ver os de maior nota primeiro, clique em "Sum" num resultado (a ideia é a da busca por soma do Path of Building; o site só a aceita de quem está logado).

**Upgrade pela sua build:** com o [Path of Building 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) instalado, aperte F7 num item do tipo que quer melhorar (não precisa ser o que você usa), e os anúncios saem ordenados pelo ganho de dano e de resistência sobre o que a build tem nesse lugar (nas joias, sobre o melhor encaixe da árvore). A ideia de procurar primeiro os atributos que mais ajudam a build vem do [Guia do Exilado](https://github.com/zahduk/guia-do-exilado) (MIT).

Quando chega um sussurro de compra, a barra mostra quem, o quê e por quanto, com um bipe.

A etapa é detectada pela área em que você está, inclusive ao abrir o app.
Sugestões e problemas: abra uma [issue](https://github.com/dennysnascimento/open-poe/issues).

**Recompensas da campanha:** ao entrar numa área com bônus permanente (Espírito, resistência, pontos passivos…), a barra avisa; ao sair sem marcar, pergunta se você pegou. O log do jogo não diz o que foi pego. Quem importa o personagem no Path of Building 2 e salva tem os bônus de atributos marcados sozinhos; pontos passivos e bancadas você marca na janela principal, onde também há o desenho dos caminhos de cada área pendente. Entrar na primeira área (personagem novo) desmarca tudo. Os Atos 5 e 6 do 1.0 já têm recompensas na lista (ainda sem o guia passo a passo). Ao chegar aos mapas, todas as recompensas da campanha são marcadas sozinhas, uma única vez.

A liga é escolhida nas Configurações (ou na tela de economia). Em **Auto**, vale a temporada atual informada pelo site oficial; se a liga escolhida acabar, o app volta sozinho para o automático.

## Apoie o projeto

O Open PoE é gratuito, não tem anúncios e é feito por uma pessoa no tempo livre. Se ele te ajuda, um Pix de qualquer valor ajuda a manter o app atualizado a cada patch. É totalmente opcional: tudo funciona igual sem ele.

<p align="center"><img src="apoio-pix.png" alt="QR Code do Pix" width="220"></p>
<p align="center"><sub>Escaneie com o app do seu banco ou use o Pix copia e cola:</sub></p>

```
00020126580014br.gov.bcb.pix013679d5cb76-de39-42ed-891e-96359b99f9065204000053039865802BR5917DENNYSHNASCIMENTO6009Sao Paulo610901227-20062230519daqr1381987755894066304D899
```

## Licença e créditos

MIT (veja LICENSE; licenças de terceiros em CREDITOS.md). O motor e os dados do simulador de craft vêm do [Guia do Exilado](https://github.com/zahduk/guia-do-exilado). O `pob.lua` roda o [Path of Building 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) sem janela, no mesmo modelo do HeadlessWrapper dele (MIT). Desenhos dos mapas e posições do baú derivados do [Exile-UI](https://github.com/Lailloken/Exile-UI) (MIT). Figuras e nomes dos itens pelo [RePoE](https://repoe-fork.github.io); as figuras são da Grinding Gear Games. Cotações e classes por liga do [poe.ninja](https://poe.ninja). Árvore do PoE 1 do [pacote oficial](https://github.com/grindinggear/skilltree-export). Path of Exile é marca da Grinding Gear Games.
