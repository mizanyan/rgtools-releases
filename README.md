# RagnaPartida Tools — downloads

Este repositório distribui os pacotes de instalação e atualização do RagnaPartida Tools para Windows e Brave.

## Baixar

Abra a [última versão publicada](https://github.com/mizanyan/rgtools-releases/releases/latest).

- `ragna-tools.zip`: arquivos da extensão para carregar por pasta.
- `SHA256SUMS`: hash SHA-256 para conferir o ZIP.
- Um executável legado pode acompanhar a versão de transição para compatibilidade com instalações 5.1.2. Ele não é necessário no fluxo atual.

## Atualizar

1. Na extensão, abra **Principal → Atualizações** e clique em **Baixar ZIP**. Se estiver numa versão antiga, baixe `ragna-tools.zip` na página de downloads acima.
2. Pause as automações, exporte o diagnóstico que quiser guardar e faça uma cópia da pasta atual como backup.
3. Extraia o ZIP sobre a mesma pasta carregada no Brave, substituindo os arquivos. O `manifest.json` deve permanecer na raiz dessa pasta.
4. Recarregue a extensão em `brave://extensions` e aperte F5 nas abas do jogo.

Nenhum programa separado é necessário. A extensão oferece o download; o usuário faz a extração e a recarga. Não remova a extensão nem mude o caminho da instalação para atualizar.

Este repositório contém os pacotes de distribuição e a automação de publicação. O pacote da extensão inclui os arquivos JavaScript necessários à sua execução. O ambiente de desenvolvimento e os registros de diagnóstico não fazem parte do pacote.
