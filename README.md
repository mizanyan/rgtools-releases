# RagnaPartida Tools — downloads

Este repositório distribui os pacotes do RagnaPartida Tools para navegadores de computador compatíveis com extensões Chrome/Chromium (Manifest V3), como Chrome, Edge, Brave, Opera e Vivaldi. A extensão não é exclusiva do Brave.

A validação realizada até aqui foi no Brave. Firefox e Safari exigem análise/adaptação e não estão incluídos como compatíveis com este pacote.

## Baixar

Abra a [última versão publicada](https://github.com/mizanyan/rgtools-releases/releases/latest).

- `ragna-tools.zip`: arquivos da extensão para carregar por pasta.
- `SHA256SUMS`: hash SHA-256 para conferir o ZIP.
- Um executável legado pode acompanhar a versão de transição para compatibilidade com instalações 5.1.2. Ele não é necessário no fluxo atual.

## Atualizar

A partir da 5.1.5, a extensão verifica novas versões ao iniciar e a cada seis horas. O selo **NOVA** no ícone e um aviso no menu Principal indicam uma atualização disponível, com atalho para baixar o ZIP. Se a consulta falhar, o último aviso conhecido é mantido.

Na 5.1.6, o menu Principal também oferece **Exportar / importar configurações** (opções, personagens, teclas e calibrações) e uma previsão da **Próxima ação**. A importação permite revisar os valores e mantém as automações pausadas após aplicar. O JSON de configurações contém os nomes configurados; diagnóstico, contadores e ações em andamento não são incluídos.

Na 5.1.7, um botão **Chamar clone** que continuar disponível pode receber outra tentativa na próxima checagem geral (normalmente cerca de 5 s), sem a espera adicional de 30 s. A correção usa o ciclo existente, revalida os botões antes de clicar e não acrescenta buscas periódicas. Se a ação falhar repetidamente, haverá mais tentativas de clique; isso não garante a aceitação pelo jogo.

Na 5.1.8, **Cura e Buffs** usam uma única calibração em Prontera. As calibrações antigas de Prontera são reaproveitadas. Quando o jogo confirma buffs durante a cura, a extensão atualiza o prazo de renovação e evita outra ida só para buscar os mesmos buffs. Os NPCs da Sala VIP continuam separados.

1. Na extensão, abra **Principal → Atualizações** e clique em **Baixar ZIP**. Se estiver numa versão antiga, baixe `ragna-tools.zip` na página de downloads acima.
2. Pause as automações, exporte o diagnóstico que quiser guardar e faça uma cópia da pasta atual como backup.
3. Extraia o ZIP sobre a mesma pasta carregada no seu navegador, substituindo os arquivos. O `manifest.json` deve permanecer na raiz dessa pasta.
4. Recarregue a extensão na página de extensões do seu navegador e aperte F5 nas abas do jogo. Exemplos: `chrome://extensions`, `edge://extensions` e `brave://extensions`.

Nenhum programa separado é necessário. A extensão oferece o download; o usuário faz a extração e a recarga. Não remova a extensão nem mude o caminho da instalação para atualizar.

Este repositório contém os pacotes de distribuição e a automação de publicação. O pacote da extensão inclui os arquivos JavaScript necessários à sua execução. O ambiente de desenvolvimento e os registros de diagnóstico não fazem parte do pacote.
