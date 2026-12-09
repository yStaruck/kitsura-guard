<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/img/banner-light.png">
  <img src="docs/img/banner-dark.png" alt="Kitsura Guard: segurança, limpeza e otimização do Windows" width="100%">
</picture>

**Scanner, limpador e otimizador do Windows que mostra tudo antes de agir e roda inteiro no seu PC.**

![versão](https://img.shields.io/badge/versão-5.0.0-e8433a?style=for-the-badge&labelColor=0b0e1a)
![status](https://img.shields.io/badge/beta-gratuita-f5b942?style=for-the-badge&labelColor=0b0e1a)
![Windows](https://img.shields.io/badge/Windows-10_·_11-22d3ee?style=for-the-badge&logo=windows11&logoColor=white&labelColor=0b0e1a)

**[Baixar o Setup v5.0.0](https://github.com/yStaruck/kitsura-guard/releases/tag/v5.0.0)** · [Instalar](#instalar-em-3-passos) · [Feedback](#feedback) · [Licença](EULA.md)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/tela-inicial-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/img/tela-inicial-light.png">
  <img src="docs/img/tela-inicial-dark.png" alt="Tela inicial do Kitsura Guard com o menu de ações e uma guardiã em ASCII" width="100%">
</picture>

## O que faz

- **Varredura de ameaças:** procura vírus nas unidades que você escolher (usa o Microsoft Defender); o que for achado vai para a **quarentena**, de onde dá para restaurar.
- **Purificar:** temporários, caches e restos do Windows. Senhas, cookies e Downloads ficam intactos.
- **Check-up do PC:** lê proteção, discos, estabilidade, drivers e desempenho e dá uma **nota de 0 a 100**, com o que merece atenção.
- **Diagnóstico de falhas:** explica em português o que o Windows registrou (placa de vídeo, tela azul, desligamentos, drivers) e o que fazer, só pelas fontes oficiais.
- **Privacidade sem deslogar:** revisa cookies de rastreio site a site, com backup. Google, bancos e redes sociais ficam protegidos.
- **Desfazer tudo pelo Histórico:** cada ação aplicada aparece numa linha do tempo com botão de desfazer.

Há ainda Caça-fantasmas, Processos, Escudo, Otimizar, Rede, Drivers, Máquina e Sistemas.

<p align="center">
  <img src="docs/img/checkup.png" alt="Check-up do PC com nota geral e lista do que merece atenção" width="49%">
  <img src="docs/img/diagnostico.png" alt="Diagnóstico de falhas explicando causas prováveis e o que fazer" width="49%">
</p>

## Instalar em 3 passos

<img src="docs/img/setup.png" alt="Instalador do Kitsura Guard, tela de boas-vindas" width="560">

1. **Baixe** o `KitsuraGuard-Setup-v5.0.0.exe` na **[Release v5.0.0](https://github.com/yStaruck/kitsura-guard/releases/tag/v5.0.0)** e abra.
2. **SmartScreen:** se aparecer *"O Windows protegeu o computador"*, clique em **Mais informações → Executar assim mesmo**. Depois confirme o aviso do Windows (UAC): o motor precisa de administrador para examinar e limpar o sistema.
3. Escolha **Instalação rápida**. Pronto.

**Por que o SmartScreen avisa?** O aviso aparece para programas novos, com poucos downloads e ainda sem assinatura digital paga. Não é um veredito sobre o conteúdo do arquivo. Por isso vale conferir que o que você baixou é exatamente o que foi publicado. Compare o resultado com o arquivo `.sha256` da mesma Release (devem ser idênticos):

```powershell
(Get-FileHash .\KitsuraGuard-Setup-v5.0.0.exe -Algorithm SHA256).Hash
```

Se for diferente, não abra: baixe de novo e avise pelo [SECURITY.md](SECURITY.md).

**Requisitos:** Windows 10 21H2 ou superior, ou Windows 11, 64 bits, e o Microsoft WebView2 (o Setup instala se faltar, com internet). Vindo da Varredura (v4.x)? O Setup migra seus dados e nada é perdido.

## Seu PC, suas regras

- **Nada é apagado sem você ver.** Toda ação tem duas fases: o Kitsura Guard analisa e mostra a lista, você marca, e só então ele aplica.
- **Arquivos vão para a Lixeira.** **Ameaças vão para a quarentena**, numa pasta só de administradores, e a desinstalação nunca a apaga.
- **Sem conta, sem telemetria, sem servidor.** Nada sai do PC. As únicas conexões são as que você pede (Windows Update, testes de rede, downloads de sistemas de sites oficiais).
- **Seu antivírus continua no comando.** Convive com o Defender e com antivírus de terceiros; não desliga proteção alguma, nem o firewall.
- **Só fontes oficiais** para drivers e atualizações, e o que importa (sistema, antivírus, saves, carteiras, cofres de senha) fica de fora.

## Feedback

Achou um bug ou tem uma ideia? [Abra uma issue](https://github.com/yStaruck/kitsura-guard/issues/new/choose) com o modelo de bug ou de sugestão. Se anexar relatório, apague antes qualquer linha pessoal. Falhas de segurança: use o relato privado descrito em [SECURITY.md](SECURITY.md), nunca uma issue pública.

## Licença

Software proprietário, de **uso gratuito**, pessoal ou comercial. Não é permitido redistribuir nem modificar. Leia o [EULA](EULA.md).

## Créditos

- **Guardiãs:** arte ASCII gerada a partir de ilustrações de uso autorizado. **Raijin:** arte original de **@Ai.goar**. **Onihime:** mantém a assinatura do autor na ilustração original.
- **Estética:** inspirada na tradição visual japonesa (torii, washi, sumi-ê, ukiyo-e).

<div align="center"><sub>狐 · © 2025-2026 yStaruck · Todos os direitos reservados</sub></div>
