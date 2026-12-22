<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/header.svg">
  <img src="docs/img/topo/header.svg" alt="KITSURA GUARD. Segurança do Windows, limpeza que nunca apaga sem perguntar e desempenho leve. v0.5.4 beta, gratuito, Windows 10 e 11." width="100%">
</picture>

<sub>**Português** · [English ▾](#english)</sub>

**Scanner, limpador e otimizador do Windows que mostra tudo antes de agir e roda inteiro no seu PC.**

<a href="https://github.com/yStaruck/kitsura-guard/releases"><img src="docs/img/topo/selos/versao.svg" alt="Versão 0.5.4 beta"></a> <a href="EULA.md"><img src="docs/img/topo/selos/licenca.svg" alt="Licença proprietária, uso gratuito"></a> <img src="docs/img/topo/selos/windows.svg" alt="Windows 10 · 11">

### [⬇ Baixar o Kitsura Guard](https://github.com/yStaruck/kitsura-guard/releases/latest)

<sub>Gratuito · sem conta · sem telemetria · **Microsoft Store: em breve**</sub>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/stats.svg">
  <img src="docs/img/topo/stats.svg" alt="Em números: instalador de 6,1 MB, cerca de 0,7 GB de memória em uso, 49 funcionalidades e 3 esculturas 3D." width="100%">
</picture>

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/hero-m.webp">
  <img src="docs/img/hero.webp" alt="O Kitsura Guard em ação, com dados de exemplo: uma varredura do começo ao fim, a conferência antes de tirar um arquivo, o tema claro e as telas para instalar Windows e Linux" width="86%">
</picture>

<sub>[Instalar](#instalar-em-3-passos) · [Recursos](#recursos) · [FAQ](#perguntas-frequentes) · [Novidades](CHANGELOG.md) · [Feedback](#feedback)</sub>

</div>

## Novo na 0.5.4

- **Kitsura Guard por extenso** no cabeçalho, na janela, na abertura, na bandeja e no Setup.
- **Acabamento novo:** fundo que some aos poucos, painéis com luz no alto e janelas com o fundo desfocado, iguais aos do [Kitsura Veil](https://github.com/yStaruck/kitsura-veil).
- **Console com cor na margem** para cada tipo de linha.

## Novo na 0.5.3

- **Numeração de beta.** O Kitsura Guard ainda é beta, e a versão passa a dizer isso: a 0.5.3 vem depois da 5.2.3. Se você usa a 5.2.3 ou anterior, baixe a 0.5.3 uma vez por esta página; depois as atualizações voltam a chegar pelo aplicativo.

## Novo na 5.2.3

- **Ícone redesenhado em vetor:** a mesma arte, um pouco maior e sem os riscos brancos em volta do círculo.
- **Atalho para o [Kitsura Veil](https://github.com/yStaruck/kitsura-veil)**, o aplicativo de rede e VPN da família. O menu abre o Veil ou baixa o instalador e confere o SHA-256.

## Novo na 5.2.2

- **Seu jogo fica.** O que parece jogo, mod ou programa em uso não vem mais marcado para sair. Uma última tela mostra o quê, de onde e por quê, e o aviso **Restaurar agora** traz de volta o que foi para a Lixeira ou a quarentena.
- **Purificar sob medida** voltou a aplicar o que você marca (parava com erro na 5.2.0 e na 5.2.1).
- **Abertura para ver inteira.** Cerca de 6 segundos em qualquer PC, com o console mostrando cada etapa. Um clique ou `Esc` pula.
- **Reinstalar sem erro.** O Setup aceita a pasta com restos de uma desinstalação anterior.
- **Console que explica.** Clique num aviso para saber o motivo e o que fazer; escolha outra tarefa e ela entra na fila.
- **Esculturas refeitas.** Cor e volume próprios em cada peça, comandos correndo como num terminal e um scanner que acende o que já foi conferido. A **roda do mouse** aproxima; dois cliques voltam ao normal.

## Novo na 5.2

<table>
<tr>
<td width="48%"><img src="docs/img/abertura.webp" alt="A abertura: formas gigantes atravessam a tela e viram o selo 狐 e o ponto final de KITSURA; embaixo, um console mostra cada etapa, nos temas escuro e claro" width="100%"></td>
<td>

**Esculturas de código.** Mão, lírio vermelho e caveira feitos de comandos que brilham (`ls`, `ping`, `sfc`…), no marfim, ouro e vermelho da marca, com neon e uma sombra que gira junto.

**Purificar sob medida.** Mede cada categoria, mostra quanto cada uma ocupa e só apaga o que você marcar.

**Otimizar vai mais longe.** Liga o Modo de Jogo e, em PC de mesa, oferece desligar a hibernação. Os dois se desfazem pelo Histórico.

**Varredura Rápida em 1 a 2 minutos**, e o motor inicia de um jeito que os antivírus não confundem com ameaça.

**Ajuda › Enviar feedback** abre uma issue no GitHub com versão, Windows e antivírus já preenchidos.

</td>
</tr>
</table>

<sub>Tudo no [histórico de novidades](CHANGELOG.md).</sub>

<div align="center">
<img src="docs/img/esculturas.webp" alt="As três esculturas girando: caveira no tema escuro, lírio vermelho no claro e mão no escuro" width="100%">
<br><sub>As esculturas giram devagar, reagem às tarefas e podem ser arrastadas ou aproximadas com a roda do mouse. Arte gerada em tempo real (WebGL2), sem vídeo.</sub>
</div>

## Recursos

Clique para abrir cada módulo. Todos seguem a mesma regra: **analisar, você revisar, só então aplicar.** As telas usam dados de exemplo. A [lista completa](FUNCIONALIDADES.md) tem 49 funcionalidades.

<details open>
<summary><b>1 · Varredura</b> — procura vírus e ameaças nas unidades que você escolher</summary>

<img src="docs/img/varredura.webp" alt="Varredura rápida concluída, com a escultura e o console mostrando cada etapa" width="100%">

A **Rápida** leva de 1 a 2 minutos: primeiro as verificações do próprio Kitsura, depois, se você quiser, a varredura do Microsoft Defender (ou do seu antivírus); o console pergunta antes. Nada é removido sozinho: o que for achado aparece em **Ameaças detectadas** para você revisar e vai para a **quarentena**, numa pasta só de administradores, de onde dá para restaurar ou apagar de vez.
</details>

<details>
<summary><b>2 · Purificar</b> — temporários, caches e restos do Windows</summary>

<img src="docs/img/purificar.webp" alt="Purificar sob medida: cada categoria com o espaço que ocupa e uma caixa para marcar" width="100%">

Três modos: **Rápida**, **Profunda** e **Sob medida**, que mede cada categoria (navegadores, Windows Update, GPU, apps, Teams/Slack/Zoom, lojas de jogos, caches de desenvolvimento, relatórios do kernel) e mostra quanto ocupa antes de você escolher o que sai. Senhas, cookies e Downloads ficam intactos, e a limpeza nunca esvazia a Lixeira, o Histórico de Arquivos, o `Windows.old` nem os pontos de restauração sem você marcar.
</details>

<details>
<summary><b>3 · Caça-fantasmas</b> — arquivos esquecidos, restos de programas e apps sem uso</summary>

<img src="docs/img/fantasmas.webp" alt="Conferir antes de tirar: itens de jogo e de programa sinalizados, com a origem e o destino de cada um" width="100%">

Encontra o que sobrou de programas desinstalados e o que você não usa há muito tempo. Jogos, mods e programas aparecem com um selo e desmarcados. Nada sai sem você marcar e conferir, e o que vai para a Lixeira volta por **Restaurar**.
</details>

<details>
<summary><b>4 · Processos</b> — o que está rodando agora</summary>

<img src="docs/img/processos.webp" alt="Processos ao vivo: CPU, memória, tipo e assinatura de cada programa" width="100%">

CPU, memória e assinatura digital de cada processo, para você saber o que é do Windows, o que é seu e o que merece desconfiança.
</details>

<details>
<summary><b>5 · Privacidade</b> — cookies de rastreio, site a site, sem deslogar você</summary>

<img src="docs/img/privacidade.webp" alt="Cookies site a site: rastreadores marcados e contas protegidas" width="100%">

Revisa os cookies de rastreio um a um, com **backup cifrado** antes de remover. Google, bancos e redes sociais ficam protegidos.
</details>

<details>
<summary><b>6 · Escudo</b> — nota de proteção de 0 a 100</summary>

<img src="docs/img/escudo.webp" alt="Escudo: quadro antes e depois com a nota de proteção subindo de 71 para 92 (exemplo)" width="100%">

Mede antivírus, firewall, atualizações, UAC, SmartScreen, Área de Trabalho Remota, AutoPlay, SMBv1 e portas abertas. Você marca o que corrigir e vê o **antes × depois**. Tudo tem **Desfazer** no Histórico.
</details>

<details>
<summary><b>7 · Otimizar</b> — fecha o que roda à toa</summary>

<img src="docs/img/otimizar.webp" alt="Otimizar: quadro antes e depois com memória livre, processos e itens de inicialização (exemplo)" width="100%">

Enxuga a inicialização, ajusta o **plano de energia**, liga o **Modo de Jogo**, oferece desligar a **hibernação** em PC de mesa (vários GB de volta), desativa tarefas de **atualizadores de terceiros** e passa serviços de terceiros para **Manual**. Mostra o **tempo de inicialização** do Windows antes e depois, e cada ajuste pode ser desfeito. Sistema, antivírus e drivers nunca entram na lista.
</details>

<details>
<summary><b>8 · Rede</b> — downloads e páginas mais rápidos, com medição</summary>

<img src="docs/img/rede.webp" alt="Rede: analisar e acelerar, desfazer ajustes e reparar conexão" width="100%">

Testa cabo/Wi-Fi e internet, mede o **bufferbloat** (ping com a conexão cheia), escolhe o DNS mais rápido e oferece **DNS sobre HTTPS**. Também ajusta a economia de energia do adaptador, mostra o **antes × depois** e tem o **Reparar conexão** (Winsock, TCP/IP, DHCP e cache de DNS).
</details>

<details>
<summary><b>9 · Drivers</b> — instalador inteligente, só fontes oficiais</summary>

<img src="docs/img/drivers.webp" alt="Drivers: versão atual e versão oferecida pelo Windows Update" width="100%">

Procura atualizações no Windows Update e nos sites dos fabricantes, e faz **backup dos drivers atuais** antes de instalar qualquer coisa.
</details>

<details>
<summary><b>0 · Máquina</b> — as peças do seu PC e o que dá para melhorar</summary>

<img src="docs/img/maquina.webp" alt="Máquina: processador, memória, vídeo, discos e rede num só lugar" width="100%">

Processador, memória, discos, rede e proteção num só lugar, com dicas do que vale a pena melhorar.
</details>

<details>
<summary><b>S · Sistemas</b> — instalar Windows ou Linux a partir das fontes oficiais</summary>

<img src="docs/img/sistemas.webp" alt="Sistemas: páginas oficiais da Microsoft para Windows 11, 11 ARM, 10, Enterprise e Server" width="100%">

Links oficiais para **Windows 11, 11 ARM, 10, Enterprise e Server**, mais cartões informativos sobre o fim do suporte do **Windows 7 e 8.1**. Para Linux, instala via **WSL** ou grava um pendrive depois de conferir o SHA-256 da ISO com o arquivo oficial.
</details>

<details>
<summary><b>R · Histórico</b> — a linha do tempo de tudo que foi feito</summary>

<img src="docs/img/historico.webp" alt="Histórico: linha do tempo com os botões Restaurar e Desfazer" width="100%">

Cada ação aplicada aparece com data e, quando dá, um botão **Desfazer**. Os relatórios ficam na pasta `Relatorios` e nunca levam senhas.
</details>

<details>
<summary><b>C · Check-up</b> — nota geral do PC</summary>

<img src="docs/img/checkup.webp" alt="Check-up do PC com nota geral e lista do que merece atenção" width="100%">

Lê proteção, discos, estabilidade, drivers, Windows, desempenho e bateria, e dá uma **nota de 0 a 100** com o que merece atenção. O botão *Resolver* abre a tela certa. Inclui o **Diagnóstico de falhas**, que explica em português o que o Windows registrou (placa de vídeo, tela azul, desligamentos) e o que fazer:

<img src="docs/img/diagnostico.webp" alt="Diagnóstico de falhas explicando causas prováveis e o que fazer" width="100%">
</details>

<details>
<summary><b>⚙ Configurações</b> — tema, abertura, permissões e atualização</summary>

<img src="docs/img/configuracoes.webp" alt="Configurações: Geral, Aparência, Permissões, Dados e privacidade e Sobre" width="100%">

Tema claro ou escuro, escultura e densidade (Leve, Normal, Alta), abertura completa, curta ou desligada, **Iniciar com o Windows** e, em *Sobre*, as opções de **atualização** (tecla `,` ou o ⚙ da barra).
</details>


## O que faz e o que nunca faz

| O que faz | O que nunca faz |
|---|---|
| Analisa primeiro, mostra a lista e só aplica o que você marcar | Apagar algo sem a sua confirmação |
| Manda arquivos para a **Lixeira** e ameaças para a **quarentena** | Desligar o Defender, a Proteção contra Adulteração ou o seu antivírus |
| Registra tudo no **Histórico**, com Desfazer quando possível | Ligar ou desligar o firewall do Windows por conta própria |
| Faz backup antes de mexer (cookies, drivers, rede) | Enviar dados seus: sem telemetria, sem conta, sem anúncios |
| Convive com o Defender e com antivírus de terceiros | Instalar drivers ou atualizações de fontes que não sejam oficiais |
| Roda inteiro no seu PC; só se conecta quando você pede e, uma vez por dia, para ver se há versão nova (dá para desligar) | Mexer nas suas senhas ou na restauração do sistema |

## Instalar em 3 passos

<img src="docs/img/setup.png" alt="Instalador do Kitsura Guard, tela de boas-vindas" width="560">

1. **Baixe** o `KitsuraGuard-Setup-v<versão>.exe` na **[última Release](https://github.com/yStaruck/kitsura-guard/releases/latest)** e abra.
2. **SmartScreen:** se aparecer *"O Windows protegeu o computador"*, clique em **Mais informações → Executar assim mesmo**. Depois confirme o aviso do Windows (UAC): o motor precisa de administrador para examinar e limpar o sistema.
3. Escolha **Instalação rápida**. Pronto.

> **Já tem o Kitsura?** Da 5.1 em diante, as atualizações vêm **dentro do app**. Se a sua versão não conseguir se atualizar, baixe o Setup acima e instale por cima: seus dados, a quarentena e o Histórico ficam.

**Requisitos:** Windows 10 21H2 ou superior, ou Windows 11, 64 bits, e o Microsoft WebView2 (o Setup instala se faltar, com internet). Vindo da Varredura (v4.x)? O Setup migra seus dados e nada é perdido.

Para conferir que o arquivo é exatamente o que foi publicado, compare o resultado abaixo com o `.sha256` da mesma Release (devem ser idênticos):

```powershell
(Get-FileHash .\KitsuraGuard-Setup-v0.5.4.exe -Algorithm SHA256).Hash
```

Se for diferente, não abra: baixe de novo e avise pelo [SECURITY.md](SECURITY.md).

## Perguntas frequentes

<details>
<summary><b>Por que o SmartScreen avisa?</b></summary>

O aviso aparece para programas novos, com poucos downloads e ainda sem assinatura digital paga. Não é um veredito sobre o conteúdo do arquivo. Confira o SHA-256 (acima) e use **Mais informações → Executar assim mesmo**. Quando o app for aprovado na Microsoft Store, o aviso deixa de aparecer. Atualizando de dentro do app (5.1 em diante), ele também não volta.
</details>

<details>
<summary><b>Meu antivírus bloqueou ou apagou o instalador. E agora?</b></summary>

Programa novo e ainda pouco baixado às vezes leva um alerta por reputação (falso positivo). Desde a 5.2, o motor inicia de forma comum (`-File`), sem o padrão que o Kaspersky e o Avast estranhavam. Se ainda assim acontecer, confira o SHA-256 (acima), restaure da quarentena do antivírus e [abra uma issue de Instalação/antivírus](https://github.com/yStaruck/kitsura-guard/issues/new?template=instalacao.yml) com o nome exato da detecção: com ele dá para pedir a revisão ao fabricante.

**No Avast/AVG:** em vez de desligar a proteção, libere só o Kitsura: Menu › Configurações › Geral › **Exceções** › adicione `C:\Program Files\Kitsura Guard` e o Setup baixado. Pausar os Escudos fica como último recurso: por **10 minutos**, só com o SHA-256 conferido.
</details>

<details>
<summary><b>O que o app faz com meus dados?</b></summary>

Nada sai do seu PC: não há conta, telemetria nem servidor do projeto. As únicas conexões são as que você pede (Windows Update, testes de rede, downloads de sistemas de sites oficiais) e a verificação diária de versão nova, que dá para desligar em Configurações › Sobre. Detalhes na [Política de Privacidade](PRIVACIDADE.md).
</details>

<details>
<summary><b>Como desinstalar?</b></summary>

Em **Configurações › Aplicativos** do Windows, procure por *Kitsura Guard* e desinstale. A **quarentena nunca é apagada** pela desinstalação: ela fica em `%ProgramData%\KitsuraGuard`, para você restaurar o que quiser antes de removê-la.
</details>

<details>
<summary><b>Convive com o meu antivírus?</b></summary>

Sim. Com um antivírus de terceiros ativo, o Defender fica em modo passivo, e isso é o comportamento correto do Windows, não um alerta. O Kitsura Guard não desinstala antivírus, não desliga proteção alguma e não liga nem desliga o firewall por conta própria.
</details>

<details>
<summary><b>Precisa de administrador?</b></summary>

Para o uso completo, sim: só o motor sobe elevado, pelo aviso do Windows (UAC). A janela roda sem privilégios, e o motor escuta apenas em `127.0.0.1`. Sem administrador o app abre, mas não consegue examinar nem limpar tudo.
</details>

<details>
<summary><b>É gratuito?</b></summary>

Sim. Uso **gratuito**, pessoal ou comercial, sem anúncios. Só não é permitido redistribuir nem modificar. Veja o [EULA](EULA.md).
</details>

## Próximos passos

- **Microsoft Store:** pacote pronto, aguardando a publicação (sem aviso do SmartScreen e com atualização automática).
- **Mais idiomas** além do português do Brasil.
- **Mais esculturas** de código.

## Feedback

Achou um bug ou tem uma ideia? No app, use **Ajuda › Enviar feedback**: abre uma issue já com a versão, o Windows e o antivírus preenchidos, e você revisa tudo antes de enviar. Ou [abra uma issue](https://github.com/yStaruck/kitsura-guard/issues/new/choose) direto, com o modelo de bug, sugestão ou instalação/antivírus. Se anexar relatório, apague antes qualquer linha pessoal. Falhas de segurança: use o relato privado descrito em [SECURITY.md](SECURITY.md), nunca uma issue pública.

## Licença

Software proprietário, de **uso gratuito**, pessoal ou comercial. Não é permitido redistribuir nem modificar. Leia o [EULA](EULA.md).

## Créditos

- **Esculturas:** malhas 3D cobertas com comandos curtos e genéricos, desenhadas em WebGL2, sem bibliotecas. As malhas da mão (Dan Ulrich) e da caveira (Paul Kotelevets e Tonatiuh de San Julián) são CC0; o lírio é procedural.
- **Estética:** inspirada na tradição visual japonesa (torii, washi, sumi-ê, ukiyo-e).

<div align="center"><sub>狐 · © 2025-2026 yStaruck · Todos os direitos reservados</sub></div>

<br>

---

<a id="english"></a>

<details>
<summary><b>🇺🇸 English version</b> · the same page, in English (click to expand)</summary>

<br>

<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/en/m/header.svg">
  <img src="docs/img/topo/en/header.svg" alt="KITSURA GUARD. Windows security, cleanup that never deletes without asking, and light performance. v0.5.4 beta, free, Windows 10 and 11." width="100%">
</picture>

**A Windows scanner, cleaner and optimizer that shows you everything before it acts, and runs entirely on your PC.**

<a href="https://github.com/yStaruck/kitsura-guard/releases"><img src="docs/img/topo/en/selos/versao.svg" alt="Version 0.5.4 beta"></a> <a href="EULA.md"><img src="docs/img/topo/en/selos/licenca.svg" alt="Proprietary license, free to use"></a> <img src="docs/img/topo/en/selos/windows.svg" alt="Windows 10 · 11">

### [⬇ Download Kitsura Guard](https://github.com/yStaruck/kitsura-guard/releases/latest)

<sub>Free · no account · no telemetry · **Microsoft Store: coming soon**</sub>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/en/m/stats.svg">
  <img src="docs/img/topo/en/stats.svg" alt="In numbers: 6.1 MB installer, about 0.7 GB of memory in use, 49 features and 3 3D sculptures." width="100%">
</picture>

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/hero-m.webp">
  <img src="docs/img/hero.webp" alt="Kitsura Guard in action, with sample data: a scan from start to finish, the check before a file is removed, the light theme and the screens to install Windows and Linux" width="86%">
</picture>

<sub>[Install](#install-in-3-steps) · [Features](#features) · [FAQ](#faq) · [What's new](CHANGELOG.md) · [Feedback](#feedback-1)</sub>

</div>

## New in 0.5.4

- **The full Kitsura Guard name** in the header, window, opening, tray and Setup.
- **New finish:** a background that fades out, panels lit from the top and dialogs over a blurred background, matching [Kitsura Veil](https://github.com/yStaruck/kitsura-veil).
- **Colour-coded console:** each kind of line has its own colour in the margin.

## New in 0.5.3

- **Beta numbering.** Kitsura Guard is still in beta, and the version now says so: 0.5.3 comes after 5.2.3. If you run 5.2.3 or earlier, download 0.5.3 once from this page; after that, updates arrive inside the app again.

## New in 5.2.3

- **Icon redrawn as vector art:** same design, slightly larger, without the white marks around the circle.
- **Shortcut to [Kitsura Veil](https://github.com/yStaruck/kitsura-veil)**, the family's network and VPN app. The menu opens Veil, or downloads its installer and checks the SHA-256.

## New in 5.2.2

- **Your game stays.** Anything that looks like a game, a mod or a program in use is no longer ticked for removal. A last screen shows what goes, from where and why, and **Restore now** brings back what went to the Recycle Bin or quarantine.
- **Custom Purify** applies what you tick again (it stopped with an error in 5.2.0 and 5.2.1).
- **An opening you can actually watch.** About 6 seconds on any PC, with a console showing each step. A click or `Esc` skips it.
- **Reinstall without errors.** Setup accepts a folder with leftovers from a previous uninstall.
- **A console that explains.** Click a warning to see why it matters and what to do; pick another task and it joins the queue.
- **Sculptures reworked.** Each piece has its own color and depth, commands typing like a terminal and a scanner that lights up what was checked. The **mouse wheel** zooms in; a double click resets.

## New in 5.2

<table>
<tr>
<td width="48%"><img src="docs/img/abertura.webp" alt="The opening: giant shapes sweep across and fold into the 狐 seal and the full stop of KITSURA; below, a console shows each step, in dark and light themes" width="100%"></td>
<td>

**Code sculptures.** A hand, a red lily and a skull made of glowing command-line words (`ls`, `ping`, `sfc`…), in the brand's ivory, gold and red, with neon and a shadow that turns with them.

**Purify, made to measure.** Measures every category, shows how much each one takes and deletes only what you tick.

**Optimize goes further.** Turns Game Mode on and, on desktops, offers to turn hibernation off. Both can be undone from History.

**Quick scan in 1 to 2 minutes**, and an engine launch antivirus software no longer mistakes for a threat.

**Help › Send feedback** opens a GitHub issue with version, Windows and antivirus already filled in.

</td>
</tr>
</table>

<sub>Everything in the [changelog](CHANGELOG.md).</sub>

<div align="center">
<img src="docs/img/esculturas.webp" alt="The three sculptures spinning: the skull in the dark theme, the red lily in the light theme and the hand in the dark theme" width="100%">
<br><sub>The sculptures spin slowly, react to tasks and can be dragged around or zoomed with the mouse wheel. Rendered live (WebGL2), not a video.</sub>
</div>

> The app interface is in Brazilian Portuguese for now. More languages are on the roadmap.

## Features

Click a module to expand it. They all follow the same rule: **analyze, you review, only then apply.** Screens show sample data. The [full list](FUNCIONALIDADES.md) has 49 features.

<details open>
<summary><b>1 · Scan</b> — looks for viruses and threats on the drives you choose</summary>

<img src="docs/img/varredura.webp" alt="Quick scan finished, with the sculpture and the console showing each step" width="100%">

The **Quick** scan takes 1 to 2 minutes: Kitsura's own checks first, then, if you want, a Microsoft Defender scan (or your antivirus); the console asks before starting it. Nothing is removed automatically: findings show up under **Threats detected** for you to review and go to **quarantine**, an admin-only folder where you can restore them or delete them for good.
</details>

<details>
<summary><b>2 · Purify</b> — temp files, caches and Windows leftovers</summary>

<img src="docs/img/purificar.webp" alt="Custom Purify: each category with the space it takes and a checkbox" width="100%">

Three modes: **Quick**, **Deep** and **Custom**, which measures every category (browsers, Windows Update, GPU, apps, Teams/Slack/Zoom, game stores, developer caches, kernel reports) and shows its size before you choose what goes. Passwords, cookies and Downloads are left alone, and cleanup never empties the Recycle Bin, File History, `Windows.old` or restore points unless you tick them.
</details>

<details>
<summary><b>3 · Ghost hunter</b> — forgotten files, program leftovers and unused apps</summary>

<img src="docs/img/fantasmas.webp" alt="Check before removing: game and program items flagged, with where each comes from and goes" width="100%">

Finds what uninstalled programs left behind and what you haven't used in a long time. Games, mods and programs carry a badge and start unticked. Nothing goes unless you tick and confirm it, and what goes to the Recycle Bin comes back with **Restore**.
</details>

<details>
<summary><b>4 · Processes</b> — what is running right now</summary>

<img src="docs/img/processos.webp" alt="Live processes: CPU, memory, type and signature of each program" width="100%">

CPU, memory and digital signature of every process, so you know what belongs to Windows, what is yours and what deserves suspicion.
</details>

<details>
<summary><b>5 · Privacy</b> — tracking cookies, site by site, without logging you out</summary>

<img src="docs/img/privacidade.webp" alt="Cookies site by site: trackers ticked and accounts protected" width="100%">

Reviews tracking cookies one by one, with an **encrypted backup** before removal. Google, banks and social networks stay protected.
</details>

<details>
<summary><b>6 · Shield</b> — protection score from 0 to 100</summary>

<img src="docs/img/escudo.webp" alt="Shield: before and after panel with the protection score going from 71 to 92 (example)" width="100%">

Checks antivirus, firewall, updates, UAC, SmartScreen, Remote Desktop, AutoPlay, SMBv1 and open ports. You tick what to fix and see the **before × after**. Everything can be **undone** from History.
</details>

<details>
<summary><b>7 · Optimize</b> — closes what runs for nothing</summary>

<img src="docs/img/otimizar.webp" alt="Optimize: before and after panel with free memory, processes and startup items (example)" width="100%">

Trims startup, tunes the **power plan**, turns on **Game Mode**, offers to turn off **hibernation** on desktops (several GB back), disables **third-party updater** tasks and sets third-party services to **Manual**. Shows Windows **boot time** before and after, and every tweak can be undone. System, antivirus and driver items never make the list.
</details>

<details>
<summary><b>8 · Network</b> — faster downloads and pages, measured</summary>

<img src="docs/img/rede.webp" alt="Network: analyze and speed up, undo tweaks and repair connection" width="100%">

Tests cable/Wi-Fi and internet, measures **bufferbloat** (ping under load), picks the fastest DNS and offers **DNS over HTTPS**. It also tunes the adapter's power saving, shows the **before × after** and has **Repair connection** (Winsock, TCP/IP, DHCP and DNS cache).
</details>

<details>
<summary><b>9 · Drivers</b> — smart installer, official sources only</summary>

<img src="docs/img/drivers.webp" alt="Drivers: current version and the one offered by Windows Update" width="100%">

Looks for updates in Windows Update and on manufacturer sites, and **backs up your current drivers** before installing anything.
</details>

<details>
<summary><b>0 · Machine</b> — your PC's parts and what is worth upgrading</summary>

<img src="docs/img/maquina.webp" alt="Machine: processor, memory, graphics, disks and network in one place" width="100%">

Processor, memory, disks, network and protection in one place, with tips on what is worth improving.
</details>

<details>
<summary><b>S · Systems</b> — install Windows or Linux from official sources</summary>

<img src="docs/img/sistemas.webp" alt="Systems: official Microsoft pages for Windows 11, 11 ARM, 10, Enterprise and Server" width="100%">

Official links for **Windows 11, 11 ARM, 10, Enterprise and Server**, plus info cards on the end of support for **Windows 7 and 8.1**. For Linux, installs through **WSL** or writes a USB drive after checking the ISO's SHA-256 against the official file.
</details>

<details>
<summary><b>R · History</b> — a timeline of everything that was done</summary>

<img src="docs/img/historico.webp" alt="History: a timeline with Restore and Undo buttons" width="100%">

Every applied action shows up with its date and, when possible, an **Undo** button. Reports are kept in the `Relatorios` folder and never include passwords.
</details>

<details>
<summary><b>C · Check-up</b> — an overall score for your PC</summary>

<img src="docs/img/checkup.webp" alt="PC check-up with an overall score and a list of what needs attention" width="100%">

Reads protection, disks, stability, drivers, Windows, performance and battery, and gives a **score from 0 to 100** with what needs attention. The *Fix* button opens the right screen. Includes **Crash diagnosis**, which explains in plain language what Windows logged (graphics card, blue screens, shutdowns) and what to do:

<img src="docs/img/diagnostico.webp" alt="Crash diagnosis explaining likely causes and what to do" width="100%">
</details>

<details>
<summary><b>⚙ Settings</b> — theme, opening, permissions and updates</summary>

<img src="docs/img/configuracoes.webp" alt="Settings: General, Appearance, Permissions, Data and privacy, and About" width="100%">

Light or dark theme, sculpture and density (Light, Normal, High), full, short or no opening, **Start with Windows** and, under *About*, the **update** options (`,` key or the ⚙ in the bar).
</details>


## What it does and what it never does

| What it does | What it never does |
|---|---|
| Analyzes first, shows the list and applies only what you tick | Delete anything without your confirmation |
| Sends files to the **Recycle Bin** and threats to **quarantine** | Turn off Defender, Tamper Protection or your antivirus |
| Logs everything in **History**, with Undo when possible | Turn the Windows firewall on or off on its own |
| Backs up before changing things (cookies, drivers, network) | Send your data anywhere: no telemetry, no account, no ads |
| Works alongside Defender and third-party antivirus | Install drivers or updates from unofficial sources |
| Runs entirely on your PC; it only goes online when you ask and, once a day, to check for a new version (you can turn it off) | Touch your passwords or System Restore |

## Install in 3 steps

<img src="docs/img/setup.png" alt="Kitsura Guard installer, welcome screen" width="560">

1. **Download** `KitsuraGuard-Setup-v<version>.exe` from the **[latest Release](https://github.com/yStaruck/kitsura-guard/releases/latest)** and run it.
2. **SmartScreen:** if you see *"Windows protected your PC"*, click **More info → Run anyway**. Then confirm the Windows prompt (UAC): the engine needs administrator rights to examine and clean the system.
3. Choose **Quick install**. Done.

> **Already have Kitsura?** From 5.1 on, updates come **inside the app**. If your version can't update itself, download the Setup above and install over it: your data, quarantine and History stay.

**Requirements:** Windows 10 21H2 or later, or Windows 11, 64-bit, and Microsoft WebView2 (the Setup installs it if missing, with internet). Coming from Varredura (v4.x)? The Setup migrates your data and nothing is lost.

To confirm the file is exactly what was published, compare the result below with the `.sha256` from the same Release (they must match):

```powershell
(Get-FileHash .\KitsuraGuard-Setup-v0.5.4.exe -Algorithm SHA256).Hash
```

If it differs, don't run it: download it again and report it as described in [SECURITY.md](SECURITY.md).

## FAQ

<details>
<summary><b>Why does SmartScreen warn me?</b></summary>

The warning shows up for new programs with few downloads and no paid code-signing certificate yet. It is not a verdict on the file's contents. Check the SHA-256 (above) and use **More info → Run anyway**. Once the app is approved on the Microsoft Store, the warning goes away. Updating from inside the app (5.1 onward) doesn't bring it back either.
</details>

<details>
<summary><b>My antivirus blocked or deleted the installer. What now?</b></summary>

New programs with few downloads sometimes get a reputation-based alert (a false positive). Since 5.2 the engine starts in an ordinary way (`-File`), without the pattern Kaspersky and Avast flagged. If it still happens, check the SHA-256 (above), restore the file from your antivirus quarantine and [open an Install/antivirus issue](https://github.com/yStaruck/kitsura-guard/issues/new?template=instalacao.yml) with the exact detection name: with it we can ask the vendor for a review.

**On Avast/AVG:** instead of turning protection off, allow only Kitsura: Menu › Settings › General › **Exceptions** › add `C:\Program Files\Kitsura Guard` and the downloaded Setup. Pausing the Shields is a last resort: for **10 minutes**, and only after checking the SHA-256.
</details>

<details>
<summary><b>What does the app do with my data?</b></summary>

Nothing leaves your PC: there is no account, no telemetry and no project server. The only connections are the ones you ask for (Windows Update, network tests, system downloads from official sites) and the daily check for a new version, which you can turn off under Settings › About. Details in the [Privacy Policy](PRIVACIDADE.md) (Portuguese).
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

In Windows **Settings › Apps**, look for *Kitsura Guard* and uninstall it. **Quarantine is never deleted** by the uninstaller: it stays in `%ProgramData%\KitsuraGuard` so you can restore anything you want before removing it.
</details>

<details>
<summary><b>Does it work with my antivirus?</b></summary>

Yes. With a third-party antivirus active, Defender goes into passive mode, which is correct Windows behavior, not a warning. Kitsura Guard doesn't uninstall antivirus software, doesn't turn off any protection and doesn't turn the firewall on or off on its own.
</details>

<details>
<summary><b>Does it need administrator rights?</b></summary>

For full use, yes: only the engine runs elevated, through the Windows prompt (UAC). The window runs without privileges, and the engine listens only on `127.0.0.1`. Without administrator rights the app opens, but it can't examine or clean everything.
</details>

<details>
<summary><b>Is it free?</b></summary>

Yes. **Free** for personal or commercial use, with no ads. Redistribution and modification are not allowed. See the [EULA](EULA.md) (Portuguese).
</details>

## Next steps

- **Microsoft Store:** package ready, awaiting publication (no SmartScreen warning and automatic updates).
- **More languages** besides Brazilian Portuguese.
- **More code sculptures.**

## Feedback

Found a bug or have an idea? In the app, use **Help › Send feedback**: it opens an issue with the version, Windows and antivirus already filled in, and you review everything before sending. Or [open an issue](https://github.com/yStaruck/kitsura-guard/issues/new/choose) directly, using the bug, suggestion or install/antivirus template. If you attach a report, remove any personal lines first. Security flaws: use the private report described in [SECURITY.md](SECURITY.md), never a public issue.

## License

Proprietary software, **free to use**, personally or commercially. Redistribution and modification are not allowed. Read the [EULA](EULA.md).

## Credits

- **Sculptures:** 3D meshes covered with short, generic command-line words, rendered in WebGL2 with no libraries. The hand (Dan Ulrich) and skull (Paul Kotelevets and Tonatiuh de San Julián) meshes are CC0; the lily is procedural.
- **Aesthetics:** inspired by Japanese visual tradition (torii, washi, sumi-e, ukiyo-e).

<div align="center"><sub>狐 · © 2025-2026 yStaruck · All rights reserved</sub></div>

</details>
