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

A partir da versão 1.0.55, a app atualiza-se sozinha:

- **Procura:** ao abrir e de 6 em 6 horas, consulta a última Release deste repositório.
- **Transferência:** se houver uma versão nova, transfere o instalador em segundo plano e confirma o SHA-256.
- **Instalação:** cerca de dois minutos depois de fechares ou minimizares a janela, se nenhum jogo da tua biblioteca estiver aberto. Se escolheres **Sair**, instala nessa altura e não volta a abrir.
- **Os teus dados:** as contas, os jogos, os favoritos e as definições ficam como estavam.

Para não esperares, usa **Procurar agora**, **Ver o que muda…** e **Atualizar agora** em Definições › Idioma › Versões do Game Hub.

Para desligar, tira o visto de **Atualizar o Game Hub sozinho, em segundo plano**, no mesmo sítio. Com isso desligado, a app só procura e transfere versões novas quando lho pedires.

Da 1.0.52 à 1.0.54, a app pergunta antes de transferir: escolhe **Atualizar agora** uma vez. Nas versões anteriores, descarrega o instalador mais recente e executa-o.

## Privacidade

A app guarda os dados no teu PC. Os inícios de sessão são feitos nas páginas oficiais de cada loja. Na EA e na Battle.net podes escolher guardar a palavra-passe, para a app entrar sozinha: fica no teu PC, cifrada pelo Windows, e só é escrita na página oficial da loja.

## Código

O código fonte não está neste repositório.
