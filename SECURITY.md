# Política de segurança

## Como reportar uma vulnerabilidade

**Não abra uma issue pública** para falhas de segurança.

1. Abra a aba **Security** deste repositório e clique em **Report a vulnerability** (GitHub Security Advisories, relato privado).
2. Descreva: versão do Kitsura Guard (Ajuda › Sobre), versão do Windows, passos para reproduzir, o impacto que você enxerga e, se tiver, uma prova de conceito mínima.
3. **Não inclua** dados pessoais, senhas, cookies nem arquivos de terceiros no relato.

## Escopo

Vale reportar:

- elevação de privilégio ou execução de código por meio do Kitsura Guard (por exemplo, no motor que roda como administrador, no instalador ou no desinstalador);
- falhas no isolamento do servidor local (`127.0.0.1`), no token de sessão ou no CSRF/CORS;
- caminhos para apagar, mover ou restaurar arquivos fora do que o usuário revisou (travessia de diretório, falha de validação da quarentena ou do histórico);
- exposição indevida de dados do usuário (cookies, histórico, relatórios);
- adulteração do instalador ou da cadeia de atualização (arquivo diferente do publicado nas Releases).

Fora do escopo: ataques que exigem administrador local já comprometido, engenharia social, falhas em componentes de terceiros (reporte ao fornecedor, como o WebView2 à Microsoft), alertas de SmartScreen por falta de assinatura (conhecido e descrito no README), e relatos sem passos reproduzíveis.

## Prazos

| Etapa | Meta |
|---|---|
| Confirmação de recebimento | até **5 dias úteis** |
| Avaliação inicial (aceita ou não, gravidade) | até **15 dias** |
| Correção ou plano de mitigação | até **90 dias**, conforme a gravidade |

Nos prazos acima, o relatante é mantido informado. Pedimos **divulgação coordenada**: aguarde a correção publicada (ou o fim dos 90 dias) antes de divulgar. Quem reporta de boa-fé e dentro destas regras não sofrerá ação legal, e é creditado no changelog se quiser.

## Versões com suporte

Só a **última versão** publicada nas Releases recebe correções de segurança.

## Conferir o que você baixou

Compare sempre o SHA-256 do instalador com o arquivo `.sha256` da mesma release (instruções no README). Se não bater, não execute e nos avise por este canal.
