# Game Hub: instaladores

Este repositório guarda só os instaladores do **Game Hub**, uma app para Windows que junta as bibliotecas de jogos de várias lojas (Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net e outras) num só sítio.

## Como instalar

1. Abre a página de [Releases](https://github.com/joaosaraiva1998/GameCenter-releases/releases/latest).
2. Descarrega o ficheiro `Game-Hub-Setup-X.Y.Z.exe` da versão mais recente.
3. Confirma a integridade (opcional, ver [SECURITY.md](SECURITY.md)).
4. Executa o instalador.

## Aviso do Windows

O instalador ainda não está assinado digitalmente, por isso o Windows (SmartScreen) pode mostrar um aviso. Escolhe **Mais informações** e depois **Executar mesmo assim**, apenas se tiveres descarregado o ficheiro desta página.

## Atualizações

Ao abrir, a app consulta a última Release deste repositório. A partir da versão 1.0.52, quando há uma versão nova, uma janela mostra as novidades e pergunta o que queres fazer:

- **Atualizar agora:** transfere o instalador, confirma o SHA-256 e abre-o.
- **Agora não:** não transfere nada e volta a perguntar na próxima vez que abrires a app.

Nada é transferido antes de aceitares. Podes desligar esta procura em Definições › Idioma › Versões do Game Hub.

## Privacidade

A app guarda os dados no teu PC. Os inícios de sessão são feitos nas páginas oficiais de cada loja. Na EA e na Battle.net podes escolher guardar a palavra-passe, para a app entrar sozinha: fica no teu PC, cifrada pelo Windows, e só é escrita na página oficial da loja.

## Código

O código fonte não está neste repositório.
