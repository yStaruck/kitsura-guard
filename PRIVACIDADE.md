# Política de Privacidade do Kitsura Guard

*Versão 5.2.0 · vale para o app distribuído pelo GitHub e pela Microsoft Store.*

**Resumo:** o Kitsura Guard não coleta, não envia e não vende dados pessoais. Não há conta, anúncios, telemetria nem servidor do projeto. Tudo o que o app lê e guarda fica no seu PC.

O Kitsura Guard roda inteiro no seu PC:
- **Sem telemetria, sem conta e sem servidor nosso.**
- As únicas conexões de rede são as que você pede:
  - o **Windows Update** (Drivers e as definições do Defender);
  - os testes de rede (Rede) (ping e DNS para Cloudflare, Google e Quad9, e um download de teste de alguns segundos em `speed.cloudflare.com` para medir a latência sob carga, pulado em conexão tarifada);
  - o módulo Sistemas, quando você pede: lê o índice e o arquivo de somas (SHA-256) nos sites oficiais (releases.ubuntu.com, dl/download.fedoraproject.org, cdimage.debian.org, pub.linuxmint.io) e baixa a ISO pelo BITS do Windows; o WSL baixa a distribuição da lista oficial da Microsoft;
  - os sites oficiais que você abrir pelos links.
  - a **verificação de versão nova** (1x por dia, desligável em Configurações › Sobre): consulta a lista de Releases públicas em `api.github.com/repos/yStaruck/kitsura-guard` com um identificador genérico (`KitsuraGuard/<versão>`), sem nenhum dado seu. Se você aceitar atualizar, o instalador vem da página oficial do projeto e só roda se o SHA-256 publicado conferir. Instalado pela Microsoft Store, quem atualiza é a Store.
  - a **consulta do Kitsura Veil** (1x por dia, no mesmo ajuste da anterior e só enquanto ele não estiver instalado): verifica em `api.github.com/repos/yStaruck/kitsura-veil` se há versão publicada, com o mesmo identificador genérico. O instalador só é baixado se você clicar.

## O que fica guardado, onde e por quanto tempo
| Dado | Onde | Proteção | Por quanto tempo |
|---|---|---|---|
| Chave da sessão (token) | Só na memória da janela e do motor | Nunca vai para o disco; comparada em tempo constante | Some ao fechar |
| Relatórios | `Relatorios\` (ao lado do app; pela Microsoft Store, `%LOCALAPPDATA%\KitsuraGuard\Relatorios`) | Só contagens, caminhos e nomes de sites; nunca senhas nem conteúdo de cookies | 120 dias (os 50 últimos sempre ficam) |
| Backup de cookies | `%LOCALAPPDATA%\KitsuraGuard\backup_cookies` | Cifrado com DPAPI (só a sua conta, neste PC, abre) | 30 dias |
| Quarentena | `%ProgramData%\KitsuraGuard\Quarentena` | Só administradores; arquivo renomeado e somente leitura; SHA-256 | Até você restaurar ou apagar |
| Backups de drivers | `%LOCALAPPDATA%\KitsuraGuard\drivers-backup` | Cópia dos arquivos `.inf`/`.sys` dos drivers | Até você apagar |
| Suas escolhas (Juízo) | `%LOCALAPPDATA%\KitsuraGuard\memoria.json` | Só caminhos do que você decidiu manter | Até você apagar |
| Exceções do Otimizar | `%LOCALAPPDATA%\KitsuraGuard\excecoes.json` | Só caminhos de programas | Até você remover |
| Ajustes de rede (estado original) | `%ProgramData%\KitsuraGuard\rede-backup.json` | Só administradores; só os valores anteriores | Apagado ao desfazer |
| Histórico | `%ProgramData%\KitsuraGuard\historico.jsonl` | Só administradores: o desfazer roda como admin, então nada de fora pode plantar uma linha ali | Os ~3000 registros mais recentes |
| Perfil da máquina (peças, discos, rede) | Só na memória do motor enquanto o app está aberto | Nunca vai para o disco nem para fora | Some ao fechar |
| App instalado | `%ProgramFiles%\Kitsura Guard` | Só administradores alteram (o motor que roda elevado fica protegido) | Até desinstalar em Configurações › Aplicativos |
| ISOs baixadas (Sistemas) | `Downloads\KitsuraGuard-ISOs` | SHA-256 conferido com o arquivo oficial antes de gravar | Até você apagar |
| Preferências da interface (tema, abertura, atualização) | `%LOCALAPPDATA%\KitsuraGuard\preferencias.json` | Só escolhas da interface | Até você apagar |
| Tamanho da janela e tema | `%LOCALAPPDATA%\KitsuraGuard\janela.json` | — | — |
| Log do motor | `%LOCALAPPDATA%\KitsuraGuard\servidor.log` | Sem token e sem conteúdo de arquivos | Gira em 1 MB |

> **Atualizando da Varredura (v4.x)?** Os dados antigos (`%LOCALAPPDATA%\VarreduraKitsune` e `%ProgramData%\VarreduraKitsune`) são movidos para as pastas acima na primeira abertura. Nada é apagado; se algo não puder ser movido na hora (ex.: renomeação agendada para o próximo boot), a quarentena antiga continua legível ali até a próxima rodada.

## Como o app se protege
- **A janela roda sem administrador.** Só o motor sobe elevado, pelo aviso do Windows (UAC).
- **O motor escuta só em `127.0.0.1`.** Nunca na rede.
- **Toda chamada ao motor é conferida:** exige a chave da sessão, confere o endereço e a origem, aceita só JSON pequeno e usa política de segurança de conteúdo rígida.
- **O que o motor elevado carrega fica em pasta protegida.** As DLLs e a quarentena ficam numa pasta onde só administradores gravam, com o dono conferido antes de carregar.
- **Instale para ficar protegido.** Rodando da pasta extraída, quem puder gravar nela consegue trocar o motor e rodar algo como administrador na próxima abertura.
  - *Arquivo › Instalar no computador* leva o app para `Program Files`, onde só administradores alteram arquivos.
  - Enquanto não instalar, use uma pasta só sua (não compartilhada).

## Contato e dúvidas
Perguntas sobre privacidade: [abra uma issue](https://github.com/yStaruck/kitsura-guard/issues/new/choose). Falhas de segurança: use o relato privado descrito em [SECURITY.md](SECURITY.md), nunca uma issue pública.

*Última atualização: dezembro de 2026.*
