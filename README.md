# RagnaPartida Tools — downloads

Este repositório distribui os pacotes de instalação e atualização do RagnaPartida Tools para Windows e Brave.

## Baixar

Abra a [última versão publicada](https://github.com/mizanyan/rgtools-releases/releases/latest).

- `ragna-tools.zip`: arquivos da extensão para carregar por pasta.
- `RagnaTools-Updater.exe`: atualizador portátil Windows.
- `SHA256SUMS`: hashes SHA-256 dos dois arquivos.

## Atualizar

1. Baixe e guarde `RagnaTools-Updater.exe` fora da pasta da extensão.
2. Abra o programa e selecione a pasta já carregada no Brave, contendo `manifest.json`.
3. Clique em verificar versão. Antes de atualizar, pause as automações e exporte o diagnóstico que quiser guardar.
4. Confirme a atualização. O programa verifica o pacote, faz backup dos arquivos substituídos e atualiza a mesma pasta.
5. Recarregue a extensão em `brave://extensions` e aperte F5 nas abas do jogo.

Nas próximas versões, abra a mesma cópia do atualizador. Ele não instala serviço nem altera as configurações do navegador. Não remova a extensão para atualizar.

O executável é portátil e ainda não possui assinatura Authenticode comercial. O Windows pode solicitar uma avaliação de confiança. Os backups ficam em `%LOCALAPPDATA%\RagnaToolsUpdater\Backups`.

Este repositório contém os pacotes de distribuição e a automação de publicação. O pacote da extensão inclui os arquivos JavaScript necessários à sua execução. O ambiente de desenvolvimento e os registros de diagnóstico não fazem parte do pacote.
