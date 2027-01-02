# Game Hub: instaladores

Este repositório guarda só os instaladores do **Game Hub**, uma app para Windows que junta as bibliotecas de jogos de várias lojas (Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net e outras), os jogos retro e os que adicionas à mão num só sítio.

**Requisitos:** Windows 10 ou 11, 64 bits. Não é preciso ser administrador. A app está em português e inglês.

## Como instalar

1. Abre a página de [Releases](https://github.com/joaosaraiva1998/GameCenter-releases/releases/latest).
2. Descarrega o ficheiro `Game-Hub-Setup-X.Y.Z.exe` da versão mais recente. O `.zip` tem o mesmo instalador e o guia da app; o `.sha256` serve para confirmar o ficheiro. O `.sig` é a assinatura que a app confirma quando se atualiza; não precisas de o descarregar.
3. Confirma a integridade (opcional, ver [SECURITY.md](SECURITY.md)).
4. Executa o instalador.

## Aviso do Windows

O instalador ainda não está assinado digitalmente, por isso o Windows (SmartScreen) pode mostrar um aviso. Escolhe **Mais informações** e depois **Executar mesmo assim**, apenas se tiveres descarregado o ficheiro desta página.

## Atualizações

A partir da versão 1.0.62, a app avisa quando há uma versão nova e tu decides:

- **Procura:** ao abrir e de 6 em 6 horas, consulta a última Release deste repositório.
- **Aviso:** se houver uma versão nova, aparece um aviso num canto da janela, com **Atualizar agora**, **Ver o que muda…** e **Mais tarde**. A app não transfere nem instala nada sem pedires.
- **Atualizar agora:** transfere o instalador, confirma o SHA-256 e, a partir da 1.0.65, também a assinatura do Game Hub, instala e volta a abrir a app.
- **Os teus dados:** as contas, os jogos, os favoritos e as definições ficam como estavam.

Também podes usar **Procurar agora** em **Definições › Ajuda e Privacidade › Versões do Game Hub**.

Se preferires que a app se atualize sozinha, liga **Atualizar o Game Hub automaticamente** no mesmo sítio. A app transfere a versão nova em segundo plano e instala-a cerca de dois minutos depois de fechares ou minimizares a janela, se nenhum jogo da tua biblioteca estiver aberto. Se escolheres **Sair**, instala nessa altura e não volta a abrir.

Depois de atualizar, a janela **Novidades** mostra o que mudou na versão atual e nas duas anteriores. As outras estão nas [Releases](https://github.com/joaosaraiva1998/GameCenter-releases/releases).

**Versões anteriores:** da 1.0.55 à 1.0.61, a app atualiza-se sozinha, a não ser que o tenhas desligado nas Definições. Da 1.0.52 à 1.0.54, pergunta antes de transferir: escolhe **Atualizar agora** uma vez. Nas mais antigas, descarrega o instalador mais recente e executa-o.

## Reportar um erro

A partir da versão 1.0.61, usa **Reportar um erro…**, em **Definições › Ajuda e Privacidade › Erros e Diagnóstico**, ou **Reportar…** numa mensagem de erro. Descreves o problema, vês e mudas o texto todo, e a app abre aqui uma [Issue](https://github.com/joaosaraiva1998/GameCenter-releases/issues) já preenchida. Só tu a envias, com a tua conta do GitHub. As Issues são públicas: não escrevas dados pessoais. Para uma falha de segurança, segue o [SECURITY.md](SECURITY.md).

## Privacidade

A app guarda os dados no teu PC. Os inícios de sessão são feitos nas páginas oficiais de cada loja. Na EA e na Battle.net podes escolher guardar a palavra-passe, para a app entrar sozinha: fica no teu PC, cifrada pelo Windows, e só é escrita na página oficial da loja.

## Código

O código-fonte não está neste repositório.
