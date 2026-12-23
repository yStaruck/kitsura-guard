<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/header.svg">
  <img src="docs/img/topo/header.svg" alt="KITSURA GUARD. Segurança do Windows, limpeza que nunca apaga sem perguntar e desempenho leve. v0.5.6 beta, gratuito, Windows 10 e 11." width="100%">
</picture>

<sub>**Português** · [English](README.en.md)</sub>

**Scanner, limpador e otimizador do Windows que mostra tudo antes de agir e roda inteiro no seu PC.**

<a href="https://github.com/yStaruck/kitsura-guard/releases"><img src="docs/img/topo/selos/versao.svg" alt="Versão 0.5.6 beta"></a> <a href="EULA.md"><img src="docs/img/topo/selos/licenca.svg" alt="Licença proprietária, uso gratuito"></a> <img src="docs/img/topo/selos/windows.svg" alt="Windows 10 · 11">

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

<details>
<summary><b>Abertura</b> — cada etapa do início, à vista</summary>

<img src="docs/img/abertura.webp" alt="A abertura: formas gigantes atravessam a tela e viram o selo 狐 e o ponto final de KITSURA; embaixo, um console mostra cada etapa, nos temas escuro e claro" width="100%">

Leva cerca de 6 segundos e mostra o que está carregando. Um clique ou `Esc` pula; em Configurações dá para encurtar ou desligar.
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
(Get-FileHash .\KitsuraGuard-Setup-v0.5.6.exe -Algorithm SHA256).Hash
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
