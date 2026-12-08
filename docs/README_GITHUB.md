# PlayStation All-Stars Battle Royale: port nativo para PC (Windows)

**English:** [README in English](README_GITHUB_EN.md)

Port nativo para Windows x64 de PlayStation All-Stars Battle Royale (BCUS98472 / BCES01435 / NPUA80316), feito por recompilação estática a partir do fork do [ps3recomp](https://github.com/sp00nznet/ps3recomp). Usa Direct3D 12 e não depende de emulador para executar.

**Comunidade:** Discord do ps3recomp, servidor sp00nznet recomp (https://discord.gg/CRpzGWZFcu), usuário `@samukambr`.

## Sobre o projeto

O jogo original foi compilado para o processador Cell do PlayStation 3. Este projeto traduz o código do processador principal (PPU) e das unidades sinérgicas (SPU) para C, compila esse código junto com uma camada que substitui as bibliotecas do console e encaminha os comandos gráficos para o Direct3D 12. O resultado é um executável nativo, sem emulação de instruções em tempo de execução.

O port é gerado no computador do usuário a partir da cópia dele do jogo: o disco americano ou europeu (pasta ou ISO) ou a versão digital americana com a licença da própria pessoa. Este repositório não contém EBOOT, código gerado, executável do port, arquivos .psarc, texturas, áudio, vídeo, firmware, licenças ou saves.

## O que funciona

- Menus, seleção de personagens, lutas com até quatro lutadores, cenários e efeitos.
- No computador de testes (Ryzen 7 7700 e RTX 5070), as lutas de dois jogadores mantêm 60 fps com resolução interna de até 3x, FXAA e filtro anisotrópico. As lutas de quatro jogadores ficam próximas de 50 fps. O desempenho em computadores mais modestos ainda está em medição.
- DualShock 4, DualSense, controles Xbox e genéricos, inclusive vários ao mesmo tempo, além do teclado. Dá para ligar um controle com o jogo aberto, escolher o controle de cada jogador (**F3 → Controles → Jogadores**) e trocar os botões (**F3 → Controles → Trocar botões**).
- **Ícones dos botões** conforme o controle: teclado, Xbox 360 ou PS3, automático ou fixo.
- **Teclado como num jogo de PC:** setas/WASD + Enter/Esc nos menus e as suas teclas na luta. O mouse nos menus é opcional: ligue em F3 → Controles.
- **Idiomas:** o jogo em inglês, francês, espanhol, português (Brasil) e **russo** (os dois últimos pedem a 1.12; o lutador sem voz em russo fala em inglês). O launcher e o menu F3 em inglês, português, espanhol e russo.
- **Carga rápida** (ligada por padrão): as lutas carregam em cerca de 4 segundos. **O filme de abertura toca**, com som (START pula); ele usa as bibliotecas FFmpeg (LGPL), que o launcher baixa do anexo da release.
- **Opções de PC dentro do jogo (F3):** vídeo, áudio, controles e online.
- Botão **Mods** no Launcher: instalar, ligar, desligar, ordenar e remover mods (nenhum mod vem junto).
- Preparo dos shaders na última etapa do **Preparar o jogo**, que reduz as travadas. Dá para **Jogar mesmo assim** antes do fim: ele para e continua sozinho quando você fecha o jogo.
- **Online**, com o netcode do próprio jogo: **VERSUS ONLINE** no menu principal (jogo 1.12) cria, acha e entra em salas, sem digitar IP. Rede local e VPN de jogos (um programa de LAN virtual nos dois PCs). As salas pela internet estão desligadas nesta versão e voltam numa atualização. Quem criou pode fechar a sala a qualquer momento (F3 → Online).

## Requisitos

- Windows 10 ou 11, 64 bits, com placa de vídeo compatível com Direct3D 12.
- Cópia própria de PlayStation All-Stars Battle Royale, uma destas:
  - o **disco americano, BCUS98472**, ou o **disco europeu, BCES01435**, em pasta (a que tem PS3_GAME) ou em **ISO** (não precisa extrair; ISO criptografada funciona com a chave do seu próprio disco);
  - a **versão digital americana, NPUA80316**: o seu PKG e a **sua licença** (o arquivo `.rap` ou o código dele). O launcher só usa o que você fornece; nunca baixa, cria nem burla licença, e ela não sai do seu PC.
- A 1.00 do disco é só o ponto de partida: o launcher atualiza o jogo para a **1.12** sozinho, pelo servidor oficial da Sony (cada disco tem a sua atualização).
- Nada mais para decriptar o jogo: o Launcher decripta o seu EBOOT.BIN sozinho e só guarda o resultado se o SHA-256 bater. Não precisa do RPCS3 nem do firmware do PS3.
- Para compilar o port: Python 3 com Tcl/Tk e um compilador C++ (as peças do compilador da Microsoft e o LLVM clang-cl), CMake e Ninja. O Launcher baixa sozinho cópias portáteis do compilador, das fontes oficiais (cerca de 1,1 GB de download e 0,7 GB no disco, sem pedir administrador); só se isso falhar ele usa o Visual Studio Build Tools (~3 GB) e o LLVM completo (~4 GB) pelo winget. Montar o jogo pede mais uns 2 GB livres no C:. O botão "Instalar o que falta" (aba Preparar) pode instalar as ferramentas de compilação que faltam pelo `winget`, só de fontes oficiais: antes ele mostra a lista, a origem e o tamanho e pede a sua confirmação, e aceitar significa aceitar os termos de licença de cada pacote. Sem `winget`, mostra os links oficiais. Ele nunca instala o jogo nem o RPCS3. Se faltar o Python 3 com Tcl/Tk, o "Open Launcher.exe" oferece instalar do mesmo jeito.

## Como jogar

1. Instalação nova: baixe o **`AllStarsPort_completo_vX.Y.Z.zip`** (já traz o Python) em [Releases](https://github.com/samuelMadureira23/allstars-port/releases); o zip `AllStarsPort_kit` é só o pacote de atualização que o launcher usa. Extraia o zip e abra o **Open Launcher.exe**. O programa não é assinado, então o SmartScreen do Windows pode dizer "O Windows protegeu o computador". Clique em **Mais informações** e depois em **Executar assim mesmo**:

   ![SmartScreen: Mais informações e depois Executar assim mesmo](docs/img/smartscreen_run_anyway.png)

   Se faltar o Python 3, ele oferece instalar (pacote oficial do winget, sem pedir administrador) e depois abre o Launcher sozinho.
2. Na primeira vez abre um **assistente**, em 3 passos:
   1. idioma e o seu apelido (usado no online);
   2. onde está o seu jogo: **disco americano ou europeu** (pasta ou ISO; ele procura sozinho) ou **digital americana** (PKG e a sua licença);
   3. um conjunto de opções (**PC fraco**, **PC mediano**, **PC forte** ou **Personalizado**).

   O último botão, **Preparar jogo**, já começa o preparo. Ele mostra tudo o que vai fazer e o espaço livre:
   - baixar a atualização 1.12 do servidor oficial da Sony (cerca de 1,1 GB; é a versão mais nova do jogo, com o texto em português e em russo);
   - baixar os programas para montar (compilador portátil e LLVM, cerca de 1,1 GB, mais o CMake e o Ninja). Só se as cópias portáteis falharem ele instala o Visual Studio Build Tools e o LLVM pelo winget; aí o Windows pede permissão de administrador: responda **Sim** (se a janela não aparecer, procure o escudo piscando na barra de tarefas);
   - montar o jogo (de 10 a 30 minutos, conforme o seu PC, com progresso).

   Se algo der errado, aparece uma frase curta com **Tentar de novo** e **Copiar detalhes**. Se a 1.12 já estiver no RPCS3 (`dev_hdd0/game/` com o código do seu jogo), ele usa essa sozinho, sem baixar.
3. Clique em **JOGAR**. Com a 1.12 instalada aparece também **Adicionar DLC**, para quem comprou as DLC. Se o seu jogo é uma ISO e o PC foi reiniciado, o launcher monta a ISO de novo sozinho.

### Depois de atualizar o kit

Quando você atualiza o kit (botão **Atualizar** no canto de cima do menu principal, ou extraindo um zip novo por cima da pasta velha), clique em **PREPARAR O JOGO** de novo (o primeiro item do menu principal enquanto falta montar). O código do port mudou, então o jogo precisa ser montado outra vez com o código novo. O Launcher avisa na página Início, e o **JOGAR** pede isso antes de abrir o jogo. Os programas já estão instalados, então é mais rápido que na primeira vez. A sua pasta `user\` (saves e opções) fica como está.

O guia detalhado, para quem não é técnico, está em [docs/COMO_JOGAR_COM_AMIGO.md](docs/COMO_JOGAR_COM_AMIGO.md).

## Estado

Projeto em andamento, com versões novas sempre em [Releases](https://github.com/samuelMadureira23/allstars-port/releases). O port é feito e testado na **1.12**, e o launcher leva o seu jogo até ela sozinho. Os conteúdos adicionais funcionam para quem os tem.

## Problemas conhecidos

- Travadas curtas na primeira vez que um efeito ou cenário aparece, enquanto os shaders correspondentes são compilados. A pré-compilação reduz esse efeito, mas ainda restam algumas ocorrências na primeira luta de cada fase.
- Falhas visuais pontuais em casos específicos, como alguns efeitos de partículas e a intro de determinados cenários.
- O online funciona pela rede local ou por uma VPN de jogos (um programa de LAN virtual nos dois PCs); as salas pela internet estão desligadas nesta versão.
- Online entre dois PCs com versões diferentes: o convidado pode ficar sozinho no lobby. O recomendado é usar a mesma versão.
- A versão digital é mais nova no port: save, DLC e online com quem tem o disco ainda estão em teste.
- Disco europeu: testado com a ISO; a pasta extraída é suportada, mas não foi testada. A DLC europeia é aceita, mas não foi testada com uma cópia de verdade. Cada disco tem o seu save. A versão digital europeia não é suportada.

## Guias

- [Como jogar com um amigo](docs/COMO_JOGAR_COM_AMIGO.md)
- [Problemas comuns](docs/PROBLEMAS_COMUNS.md)
- [A página antiga do F2](docs/COMO_JOGAR_ONLINE_F3.md), para a 1.00 ou EBOOT modificado

## Feedback

A comunidade do ps3recomp fica no Discord deles (servidor sp00nznet recomp), onde o desenvolvimento do runtime acontece: https://discord.gg/CRpzGWZFcu. Lá, procure por `@samukambr`. Para relatos que devam ficar registrados, use as Discussions ou as Issues do repositório, ou o botão **Relatar problema** no Início do launcher: ele faz poucas perguntas, mostra tudo o que vai no arquivo, deixa desmarcar e não envia nada sozinho. Não envie EBOOT, .psarc, chaves, licenças (.rap), firmware ou qualquer arquivo do jogo.

## Créditos e licença

- Base: [ps3recomp](https://github.com/sp00nznet/ps3recomp), licença MIT, de Ned Heller (sp00nznet) e colaboradores. A licença original está em src/ps3recomp/LICENSE.
- O filme de abertura usa as bibliotecas [FFmpeg](https://ffmpeg.org), sob a LGPL, distribuídas num anexo separado da release.
- O [RPCS3](https://rpcs3.net) foi usado só como referência de comportamento durante o desenvolvimento. Não é preciso para jogar.
- PlayStation All-Stars Battle Royale é marca e propriedade da Sony Interactive Entertainment. Este projeto não é afiliado à Sony e não distribui conteúdo do jogo.

## Aviso legal

Este repositório não distribui o jogo nem qualquer arquivo extraído dele. Para usar o port, é necessário possuir uma cópia legítima do jogo (o disco, ou a versão digital com a sua licença) e usar os seus próprios arquivos. O projeto não é afiliado à Sony Interactive Entertainment e não tem como objetivo permitir o uso do jogo por quem não o possui.
