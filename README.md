# Open PoE

Overlay gratuito para Path of Exile 1 e 2, em português e inglês (troque no ícone ao lado do relógio). Não afiliado à Grinding Gear Games.

**Path of Exile 1:** os mesmos atalhos, com as regras do jogo: preço de itens (links, gemas, tier de mapa, influências e resistências somadas), cotações em Divine e Chaos, guia dos 10 atos, buscas por cores e links, comparação com o Path of Building, valor do baú e simulador de craft (orbes, essências, fósseis, bancada e influências; Ctrl+C traz o item do jogo). O app reconhece qual jogo está na frente; dá para trocar na janela principal ou na bandeja.

## Baixar

Pegue o instalador na [versão mais recente](https://github.com/dennysnascimento/open-poe/releases/latest) (Windows). Depois de instalado, o app se atualiza sozinho. Como o instalador não é assinado, o Windows pode avisar que o editor é desconhecido: "Mais informações" › "Executar assim mesmo".

## Como usar

O jogo precisa estar em modo janela ou janela sem borda.

| Atalho | Ação |
|---|---|
| Ctrl+Alt+Home ou ícone na bandeja | janela principal, com um botão para cada função |
| Ctrl+C sobre um item | preço (trade oficial, jogo em inglês ou português) |
| Ctrl+C sobre uma moeda | cotação e valor da pilha (poe.ninja) |
| F3 | o item sob o mouse (ou o último Ctrl+C) é melhor ou pior para a sua build? (Path of Building 2) O aviso vem em cinco cores: vermelho, laranja, cinza, azul e verde, diz com qual item comparou e, para anéis e joias, mostra as outras opções. Sem Path of Building, marque na janela principal os tipos da sua habilidade (os mesmos que aparecem na gema, e quantos quiser): o F3 diz se o item aumenta o seu dano (não quanto) |
| F6 | ir comprar: com o mouse num item, busca esse item e abre no site de trade; sem item sob o mouse, abre a última busca de preço |
| Shift+F3 | "estou usando este": aperte sobre o item equipado e o F3 (e a busca de upgrade) passam a comparar com ele, sem precisar importar de novo no Path of Building. É uma troca rápida, para testar sem abrir o PoB: vale até a build dos seus itens ser salva de novo. Apertar de novo no mesmo item desfaz (nos anéis, antes passa para o outro lado) |
| F7 | painel de preço do item sob o mouse: modos (inclusive busca de upgrade), filtros e anúncios. Com o jogo na frente, o F3 e o F7 apertam Ctrl+C nele uma vez para ler o item exato (a sua área de transferência é devolvida). Se um item não for lido, o motivo fica em `%APPDATA%\Open PoE\leitura.log`, só no seu computador, sem o texto copiado ou lido da tela; o arquivo recomeça a cada abertura do app. Mostra a taxa em gold de cada anúncio, em vermelho quando passa do seu gold. Cada anúncio tem "Comprar no site", que abre a busca no seu navegador, onde está o botão de viajar para o esconderijo |
| F8 | preço rápido, na barra, do item (ou da pilha de moedas) com a descrição aberta |
| janela principal › Preço no mouse | liga/desliga o preço ao deixar o mouse parado sobre um item |
| × na barra | fecha o aviso, ou esconde a barra (sair: ícone ao lado do relógio). A barra fica embaixo, no centro; arraste para mudar |
| F10 | economia: cotações por categoria, com gráfico dos últimos 7 dias e variação em verde/vermelho |
| F11 | simulador de craft (orbes, essências, presságios, ossos) com as chances de cada modificador; Ctrl+C num item no jogo o traz para o simulador (ou Ctrl+V), para continuar o craft nele; "Somente o que possuo" usa o que o "Meu baú" contou no baú; o [Craft of Exile](https://beta.craftofexile.com/?game=poe2) abre pela janela principal |
| Ctrl+Alt+PageDown | próximo passo |
| Ctrl+Alt+PageUp | passo anterior |
| Ctrl+Alt+Insert | regex da busca do jogo: vendedor, mapas, tablets, relíquias e bases, com biblioteca e salvos |
| — | a janela principal e as telas mostram a arte da sua classe e ascendência, lida do Path of Building instalado |
| janela principal › Meu baú | valor do baú: é só trocar de aba que as especiais (moedas, runas, essências…) são reconhecidas sozinhas, com o preço de 1 e o da pilha em cada casa, e o total em Divine da aba e de todas (quantidades lidas da tela; com o mouse sobre o baú os valores somem para não cobrir a descrição); o jogo continua recebendo mouse e teclado. Na aba de pedras-guia, mostra o valor de entrada de cada nível que você tem, pelos anúncios do trade (consulta um nível por vez e guarda por uma hora). O painel fica no centro, embaixo |
| janela principal › Filtro de itens | filtro para PoE 1 e 2 a partir do NeverSink (atualizado sozinho) ou do que você segue: perfis prontos, vários filtros na lista do jogo com o nome que você quiser, os 7 níveis do NeverSink, cores, tamanho, feixe, ícone no mapa e som (do jogo ou o seu `.mp3`/`.wav`), com cor própria por item |
| F4 | menu rápido das buscas favoritas: 1–9 ou clique já cola no campo de busca do jogo |
| janela principal › Conta do PoE | opcional, começa desligada. Abre a página oficial de login (confira o endereço no título da janela); o app não vê a senha e guarda só a sessão do site, neste computador. Com ela, os anúncios do F7 ganham "Ir ao esconderijo" e "Achar o melhor para mim" mostra o resultado dentro do app. Desligar apaga a sessão. A GGG não apoia oficialmente apps de terceiros usando a sua sessão: use sabendo disso |
| F11 › Simular | no simulador de craft (PoE 1 e 2): escolha os atributos que quer e o material, e ele diz em quantos usos costuma sair e quanto separar para ter 90% de chance |
| F5 | com o jogo na frente, vai para o esconderijo (manda `/hideout` no chat; a sua área de transferência é devolvida) |
| F9 | com o jogo na frente, sai para a seleção de personagens (manda `/exit` no chat) |
| janela principal › Botão do esconderijo | botão flutuante sobre o jogo, ligado por padrão e visível só com o jogo na frente: um clique manda `/hideout` no chat. Arraste pela borda para onde quiser |
| Ctrl+Alt+End | fechar |

**Seus itens na build que você segue:** na janela principal, "Build que sigo" é a referência (árvore e habilidades) e "Meus itens vêm de" é a build do PoB onde está o seu personagem importado. O F3 e a busca de upgrade usam as duas juntas. Trocou de equipamento: importe o personagem no PoB e salve.

**O melhor para mim:** no F7, modo "Melhorar o meu", o botão "Achar o melhor para mim" calcula quanto cada atributo vale para a build e abre no seu navegador a busca já ordenada por essa nota, até o preço que você puser (a ideia é a da busca por soma do Path of Building; o site só a aceita de quem está logado).

**Upgrade pela sua build:** com o [Path of Building 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) instalado, aperte F7 num item do tipo que quer melhorar (não precisa ser o que você usa), escolha "Melhorar o meu" e os anúncios saem ordenados pelo ganho de dano e vida efetiva sobre o que a build tem nesse lugar. A ideia de procurar primeiro os atributos que mais ajudam a build vem do [Guia do Exilado](https://github.com/zahduk/guia-do-exilado) (MIT).

Quando chega um sussurro de compra, a barra mostra quem, o quê e por quanto, com um bipe.

A etapa é detectada pela área em que você está, inclusive ao abrir o app.
Sugestões e problemas: abra uma [issue](https://github.com/dennysnascimento/open-poe/issues).

**Recompensas da campanha:** ao entrar numa área com bônus permanente (Espírito, resistência, pontos passivos…), a barra avisa; ao sair sem marcar, pergunta se você pegou. O log do jogo não diz o que foi pego, então quem marca é você, na janela principal. Entrar na primeira área (personagem novo) desmarca tudo. Os interlúdios ainda não estão na lista.

A liga é escolhida na janela principal (ou na tela de economia). Em **Auto**, vale a temporada atual informada pelo site oficial; se a liga escolhida acabar, o app volta sozinho para o automático.

## Licença e créditos

MIT (veja LICENSE; licenças de terceiros em CREDITOS.md). O motor e os dados do simulador de craft vêm do [Guia do Exilado](https://github.com/zahduk/guia-do-exilado). O `pob.lua` roda o [Path of Building 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) sem janela, no mesmo modelo do HeadlessWrapper dele (MIT). Cotações do [poe.ninja](https://poe.ninja). Path of Exile é marca da Grinding Gear Games.
