# Novidades

## 0.5.7: segurança

- **Atualização recomendada para todos.** Um programa mal-intencionado que já estivesse no PC podia aproveitar o Kitsura para ganhar permissão de administrador. Isso foi fechado.
- **Limpeza:** pastas temporárias que são atalhos para outro lugar são puladas, com aviso.
- **Programas instalados só para o seu usuário** agora são removidos pelas Configurações do Windows, que o Kitsura abre.
- **Atualizador:** o instalador é copiado para uma pasta que só administradores alteram, conferido ali e só então executado.

## 0.5.6: cabe em qualquer tela

- **Tela pequena e escala alta:** a janela nunca nasce maior que a tela. Em 1366x768 a 125% ela ficava cortada. O aplicativo, o instalador e o desinstalador se ajustam ao trocar de monitor ou de resolução.
- **Atualização:** resposta estranha do GitHub não vira mais "em dia", download cortado e arquivo reprovado são apagados e os erros saem em português.
- O selo "NOVO" saiu do menu.

## 0.5.5: esculturas

- **Escultura nas suas mãos:** o mouse vira mão sobre a peça e fecha ao segurar. O texto que aparecia por cima saiu.
- **Giro sempre ligado:** a peça gira devagar mesmo com as animações do Windows desligadas. Para parar: Configurações, Animações, Reduzidas.
- **Desinstalar em um PC ocupado:** se um arquivo ainda estiver preso, o desinstalador insiste em vez de deixar a pasta para trás.

## 0.5.4: acabamento da família

- **Kitsura Guard por extenso** no cabeçalho, na barra da janela, na abertura, na bandeja e no Setup.
- **Acabamento novo** no fundo, nos painéis e nas janelas, igual ao do Kitsura Veil.
- **Console** com uma cor na margem para cada tipo de linha.

## 0.5.3: numeração de beta

- O Kitsura Guard ainda é beta, e a versão passa a dizer isso. A 0.5.3 vem depois da 5.2.3; as antigas mantêm o número com que saíram.
- O atualizador e o Setup entendem as duas numerações e não oferecem a volta para uma versão antiga.
- **Quem usa a 5.2.3 ou anterior** precisa baixar a 0.5.3 uma vez pela página.

## 5.2.3: família

- **Ícone redesenhado em vetor:** a mesma arte, um pouco maior, sem os riscos brancos e nítida de 16 a 1024 pixels.
- **Atalho para o Kitsura Veil** no menu. Abre o Veil ou baixa o instalador oficial e confere o SHA-256.

## 5.2.2: seu jogo fica, e o que sair volta

- **Jogos, mods e programas não vêm mais marcados** em Arquivos parados, pastas órfãs, limpeza de unidade e ameaças. Aparecem com um selo, e quem decide é você.
- **Conferir antes de tirar.** Uma última tela mostra o que sai, de onde, o motivo e o destino. Ao terminar, **Restaurar agora** traz de volta o que foi para a Lixeira ou a quarentena.
- **Pendrives não têm Lixeira:** o que sai de um pendrive fica guardado no PC e pode ser devolvido.
- **Desinstalar** nunca apaga arquivos seus que estejam na pasta do Kitsura: eles ficam, e o app avisa.
- **Neutralizar ameaças** vale só para as que você marcou. Antes, o pedido ao Defender alcançava todas as ativas.
- **Purificar sob medida** voltou a aplicar: parava com erro na 5.2.0 e na 5.2.1.
- **Histórico** restaura direto da Lixeira, sem sobrescrever nada, e devolve o que foi recolhido de um pendrive.
- **Abertura de cerca de 6 segundos** em qualquer PC, com o console mostrando as etapas. Clique ou `Esc` pula.
- **Setup:** instala mesmo com restos de uma desinstalação anterior na pasta, e a arte da gueixa ficou nítida.
- **Console** explica cada aviso, e tarefas podem entrar numa fila.
- **Esculturas refeitas:** cor e volume próprios em cada peça, nos dois temas, comandos correndo como num terminal e scanner novo. A roda do mouse aproxima; dois cliques voltam ao normal.
- **Beleza por padrão:** tudo vem ligado, e o modo Leve e as animações Reduzidas mantêm cores, sombra e scanner.

## 5.2.1: leve de novo, carregamento com a abertura e versão certa
- **Fim dos travamentos do PC.** O brilho neon das esculturas era montado de um jeito que reservava cerca de 22 GB na placa de vídeo. Agora o app inteiro usa ~0,7 GB de memória, com o mesmo visual.
- **O carregamento é a abertura do Kitsura.** As formas viram o selo 狐 e o nome KITSURA. enquanto o motor sobe, com o passo atual embaixo da marca. Toca mesmo com as animações do Windows desligadas; Modo leve e Animações "Reduzidas" usam a versão calma.
- **Versão certa** no topo e em Configurações › Sobre para quem instalou pelo Setup (aparecia 5.1).
- FAQ: como liberar o Kitsura no Avast/AVG sem desligar o antivírus.

## 5.2.0: esculturas de código, varredura rápida de verdade e menos sustos com antivírus

- **Esculturas de código.** As guardiãs deram lugar a três esculturas 3D feitas de comandos curtos (`ls`, `ping`, `sfc`…): mão, lírio vermelho e caveira. Elas giram devagar, reagem às tarefas (um plano de varredura sobe com o progresso, fica vermelho no alarme) e dá para arrastar para girar. Densidade em Configurações › Aparência; em PC mais fraco o app ajusta sozinho.
- **Varredura Rápida em 1 a 2 minutos.** As verificações do Kitsura vêm primeiro; a varredura do Defender (ou do seu antivírus) fica no fim e é opcional: o console pergunta antes. O Defender não é mais interrompido sem perguntar.
- **Purificar sob medida.** Mede cada categoria (navegadores, Windows Update, GPU, apps, chat, lojas de jogos, desenvolvimento, relatórios do kernel) e mostra quanto ocupa; você marca o que sai.
- **Otimizar mais útil.** Liga o Modo de Jogo quando está desligado e, em PC de mesa, oferece desligar a hibernação para recuperar vários GB. Tudo desfaz pelo Histórico.
- **Nada é removido sozinho.** Ameaças vão para a lista de revisão e para a quarentena; a Purificação profunda nunca esvazia a Lixeira, o Histórico de Arquivos, o `Windows.old` nem os pontos de restauração sem você marcar.
- **Menos alertas de antivírus.** O motor inicia de forma comum, sem o padrão que o Kaspersky e o Avast estranhavam na instalação.
- **Abertura nova** ao voltar ao app: um arco gigante atravessa a tela, se parte num bloco e numa bola, e os dois se condensam no selo 狐 e no ponto final de "KITSURA.". Com vinheta e grão de filme, nos dois temas. Se as animações do Windows estiverem desligadas, toca uma versão calma da mesma cena.
- **Esculturas na paleta da marca:** marfim e ouro na luz, vermelho nas dobras, brilho neon no escuro e sombra projetada que gira com a peça.
- **Enviar feedback** pelo menu Ajuda: abre a issue já com versão, Windows e antivírus preenchidos.

## 5.1.0: escudo com nota, rede medida e atualização em um clique

- **Escudo com nota de proteção de 0 a 100.** Mostra o que está em ordem e o que é brecha (SMBv1, AutoPlay, conta Convidado, portas abertas...). Você marca o que corrigir e tudo pode ser desfeito pelo Histórico.
- **Otimizar mais completo.** Plano de energia, tarefas de atualizadores de terceiros e serviços de terceiros passados para Manual, tudo com Desfazer e com o tempo de inicialização do Windows mostrado antes e depois.
- **Rede com medição antes × depois.** Teste de bufferbloat (ping sob carga), DNS sobre HTTPS, economia de energia do adaptador e o novo **Reparar conexão** (Winsock, TCP/IP, DHCP e cache de DNS).
- **Sistemas:** páginas oficiais para Windows 11, 11 ARM, 10, Enterprise e Server, mais cartões informativos sobre Windows 7 e 8.1.
- **Atualização dentro do app, em um clique.** O instalador novo é baixado da página oficial e só roda se o SHA-256 conferir. Atualizando por aqui, o aviso do SmartScreen não aparece de novo.
- **Configurações › Sobre** ganhou as opções de atualização (verificar agora, verificação diária ligada ou desligada).
- **Souki redesenhada** com chifres, mechas e lâminas inteiros, e cabeçalho do app mais limpo.
- **Pacote para a Microsoft Store preparado** (MSIX): relatórios e dados ficam em `%LOCALAPPDATA%\KitsuraGuard`. A [Política de Privacidade](PRIVACIDADE.md) foi atualizada.

## 5.0.0: a Varredura agora é o Kitsura Guard

- **Novo nome e nova cara.** O app passa a se chamar **Kitsura Guard**, com identidade própria. A ação de escanear continua se chamando Varredura.
- **Atualiza sem perder nada.** Se você usava a Varredura (v4.x), o Setup instala o Kitsura Guard, remove a versão antiga e, na primeira abertura, move seus ajustes, backups, quarentena e histórico. O Desfazer de antes continua funcionando.
- **Configurações num lugar só** (tecla `,` ou o ⚙ da barra) e **suas escolhas ficam salvas** entre uma abertura e outra. As boas-vindas aparecem só na primeira vez; depois, uma abertura curta com o resumo do último check-up.
- **Check-up do PC com nota** e **Diagnóstico de falhas** em português: placa de vídeo, tela azul, desligamentos e drivers, com causas prováveis e o que fazer. Só leitura, e o pacote exportado não leva nome de usuário nem do PC.
- **Instalação mais robusta:** a troca de versão volta sozinha se algo falhar, o Setup recusa pastas de nuvem (OneDrive, Dropbox) e funciona em modo silencioso (`/silent`).
- **Mais confiável ao abrir:** o motor passa a respeitar a conta de usuário correta mesmo com UAC de outro administrador e mostra um diagnóstico claro se não conseguir subir.
- **Bandeja do Windows:** cartão de progresso sem roubar o foco e a opção **Iniciar com o Windows**.
- **Visual:** tema claro em tom creme, guardiãs em ASCII ou em gravura (*Exibir › Arte*) e aura mais suave na troca de guardiã.

## Versões anteriores

Versões anteriores (beta privada, nome Varredura).
