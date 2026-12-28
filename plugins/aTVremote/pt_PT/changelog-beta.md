---
layout: default
lang: pt_PT
title: Plugin aTVRemote - Registo de alterações (beta)
description: Registo de alterações da versão beta do plugin aTVRemote
---
Se não for indicado nada, trata-se provavelmente de uma pequena atualização ortográfica ou para compatibilidade com o Jeedom V4.x

# Registo de alterações

## 22-12-2026 - beta
- Cinema em casa de uma Apple TV: já não se perde enquanto a Apple TV recebe música por AirPlay a partir de um iPhone ou de um Mac. Antes, os seus HomePods voltavam a aparecer durante a reprodução (widgets, saídas de áudio, volume)

## 18-12-2026 - beta
- Anúncios do homepTalk: no final de um anúncio, apenas a música (ou vídeo) real que estava a ser reproduzida anteriormente é reiniciada. Um anúncio ou som que estava a ser reproduzido imediatamente antes (por exemplo, enviado por outro Jeedom ou uma notificação de alguns segundos) já não faz com que a música do HomePod recomece
- Vários Jeedom no mesmo HomePod: um anúncio interrompido pelo som de outro Jeedom (ou de um iPhone, de um Mac…) é reproduzido desde o início assim que o HomePod fica livre, durante um máximo de 30 segundos. O que estava a ser reproduzido antes do anúncio recomeça assim que o outro terminar, sem o interromper. Uma rádio interrompida por um anúncio de outro Jeedom recomeça em seguida
- Os sons reproduzidos pelo plugin (anúncios, rádios) têm o nome do Jeedom, por exemplo, «Jeedom Casa de férias»: este nome é apresentado no widget quando é outro Jeedom que está a reproduzir o som
- Anúncios do homepTalk seguidos num único HomePod: são reproduzidos diretamente a seguir uns aos outros; a rádio ou a música anterior só recomeçam após o último anúncio (sem fragmentos de rádio nem espera entre dois anúncios)

## 16-12-2026 - beta
- Um dispositivo desligado, desconectado ou que esteja a reiniciar (atualização de um HomePod ou de uma Apple TV…) já não é considerado abandonado se não for detetado imediatamente: o plugin volta a ligar-se automaticamente assim que o dispositivo regressa à rede. Antes, era necessário reiniciar o daemon

## 13-12-2026 - beta
- Notificações do homepTalk enviadas em rápida sucessão: a segunda já não reinicia, ao terminar, uma música que estava em pausa
- Demon: prioridade ligeiramente menos reduzida na máquina (nice 10 em vez de 19), para manter a capacidade de resposta quando o Jeedom está a ser carregado (comandos, notificações)
- Traduções atualizadas (inglês, alemão, espanhol, italiano, português)

## 08-12-2026 - beta
- Segurança: o daemon agora só aceita pedidos do Jeedom, na mesma máquina (127.0.0.1) e com a chave API do plugin. Antes, qualquer dispositivo da rede podia controlá-lo (executar um comando na sua Apple TV e no HomePod, um anúncio, um emparelhamento ou desligá-lo)
- Se a chave API do plugin for regenerada no Jeedom, reinicie o daemon (aparece uma mensagem a indicar isso no registo)

## 06-12-2026 - beta
- Capas: a música transmitida via AirPlay a partir da aplicação Música de um iPhone, iPad ou Mac apresenta agora a sua capa (o HomePod não a exibe: é obtida pela Apple com base na faixa), em vez da imagem predefinida após cerca de vinte segundos

## 02-12-2026 - beta
Rádios na Internet (HomePod):
- Configuração do plugin: nova secção **Rádios**, para criar **a sua lista de rádios**, pesquisando-as no diretório gratuito Radio Browser, por país (primeiro os francófonos, depois por idioma e, por fim, todos os outros) e por nome, e organizá-las na ordem que desejar (arrastar e largar). Cada estação de rádio é **testada sem ser reproduzida** quando é adicionada: o fluxo responde, o formato é verdadeiramente MP3, OGG ou FLAC (não AAC), e os dados são recebidos. Endereços, nomes e logótipos atualizados todas as noites
- A lista automática das rádios mais ouvidas por país da versão beta anterior foi substituída: a lista fica vazia após a atualização e deve ser preenchida na configuração
- Novo comando **Rádio** (lista de opções) para os cenários; também aceita o nome de uma estação
- Widget do HomePod: botão **Rádios** no canto superior direito da capa (o botão *i* passa para o canto inferior esquerdo), com a lista de rádios e os respetivos logótipos, uma função de pesquisa, a rádio atualmente em reprodução em destaque e um botão para a parar
- Enquanto se ouve uma estação de rádio, o seu logótipo transforma-se na imagem de capa do widget
- Um fluxo iniciado com `stream_file` (Comando Personalizado ou rádio) já não é interrompido ao fim de 10 segundos com a mensagem «sem resposta do dispositivo»: continua a ser reproduzido até se premir o **Botão Stop**, se for selecionado outro rádio ou se for reproduzido outro som no dispositivo
- Mudar de estação de rádio enquanto outra está a tocar funciona (anteriormente: «erro do dispositivo»)
- O nome da estação de rádio é apresentado no aparelho e no widget, em vez de «Streaming with pyatv»
- **Pausa** desliga a rádio, tal como o botão «Stop» (o HomePod não tem botão «Stop»)
- Durante a reprodução de uma estação de rádio, **Seguinte** / **Anterior** passam para a estação seguinte / anterior da lista
- Pesquisa de rádios: uma rádio disponível em MP3 deixa de apresentar os seus outros fluxos em AAC; uma rádio disponível apenas em AAC continua a ser apresentada uma vez, mas com o nome a cinzento
- O painel «Rádios» dos widgets apresenta corretamente «As minhas rádios» sem recarregar a página
- Pesquisa de estações de rádio em todas as estações do país, sem ter em conta maiúsculas, acentos, espaços nem hífens, bem como por estilo ou região; o resto da lista é carregado à medida que se percorre a lista (sem botão «Mais estações de rádio»)
- Rádios apenas nos HomePods: o comando **Rádio** e o botão **Rádios** foram removidos da Apple TV (quando enviado para uma Apple TV que estava a transmitir para os HomePods, a rádio ficava em pausa)
- A rádio só é reproduzida no HomePod para o qual é enviada (nem no resto de um grupo multiroom, nem no outro HomePod de um par estéreo): enquanto a rádio estiver a ser reproduzida, o painel **Saídas** fica bloqueado e os comandos de saída são rejeitados
- Um HomePod que recusa a primeira ligação de áudio (par estéreo, modo de espera) é tentado novamente uma vez
- Quando a rádio se desliga, a capa anterior volta a aparecer (o logótipo permanecia até à música seguinte)
- Mudar de rádio enquanto outro está a iniciar já não provoca o erro «Problema de comunicação com o daemon»
- A animação de reprodução do widget permanece visível enquanto a rádio estiver a tocar, mesmo quando o HomePod não indica o seu estado
- O logótipo da rádio é exibido assim que o HomePod começa a reproduzi-la (antes: 5 segundos depois)

Anúncios do homepTalk:
- Com o plugin **homepTalk**, os avisos no HomePod passam pelo aTVremote, sem necessidade de qualquer configuração: são mais rápidos e, em seguida, a música, a rádio, o som da Apple TV ou o filme no sistema de cinema em casa retomam com o mesmo volume
- Durante um anúncio: tipo de meio **Anúncio** e o ícone do homepTalk na capa
- Com o Edge-TTS, a voz do homepTalk é reproduzida à medida que é gerada: a mensagem começa a ser reproduzida em um a dois segundos, mesmo no caso de um texto longo
- Par estéreo e Home Cinema: o anúncio refere-se a um único HomePod (aquele que lidera o par, ou aquele do par que reproduz rádio; um HomePod na parte da frente do Home Cinema)
- Anúncio em vários HomePods: um HomePod que demora a ajustar o volume já não atrasa o seu anúncio em relação aos outros

Multiroom:
- **Par de HomePods**: o par aparece como uma única saída; os dois HomePods permanecem selecionados em conjunto nos painéis **Saídas** (anteriormente: a caixa de seleção era desmarcada), e ao remover um deles, o par é removido
- Uma coluna que desaparece da saída logo após ter sido adicionada (o que é frequente com um par) é adicionada novamente uma vez
- Widget do HomePod: uma **corrente** no canto inferior direito indica que um HomePod está em modo estéreo, com o outro HomePod a aparecer numa bolha informativa
- Um par criado ou desativado na aplicação «Casa» é visível imediatamente, e os dois widgets de um par apresentam a mesma música
- O **endereço IP** apresentado no equipamento acompanha as alterações na rede, e o plugin volta a ligar-se imediatamente quando um dispositivo muda de endereço
- Nova dependência: **reinicie as dependências** após a atualização (o daemon não arranca enquanto estas estiverem incompletas)
- Um Apple TV ou um HomePod compatível, detetado na rede mas ainda não adicionado, é notificado **uma vez** no centro de mensagens («Novo dispositivo detetado… Inicie uma verificação no plugin para o adicionar»). Não há adição automática

Cinema em casa:
- Os HomePods do **Home Cinema** de uma Apple TV são reconhecidos automaticamente e acompanhados em tempo real quando há alterações na aplicação «Casa». A opção de configuração que era necessário selecionar no equipamento Apple TV foi removida
- Os HomePods da **saída de áudio predefinida** de uma Apple TV sem sistema de cinema em casa (Apple TV HD…) são tratados como parte do sistema de cinema em casa (widgets ocultos, volume da Apple TV, «Reproduzir através de»), assim que a Apple TV entra em modo de suspensão

Correções no sistema multiroom:
- Volume de um par de colunas estéreo monitorizado no painel «Saídas» e a média de uma Apple TV ligada a essas colunas
- «Reprodução através de» um HomePod como saída predefinida de uma Apple TV: apenas quando este estiver realmente a reproduzir o seu som
- Painel «Saídas de um HomePod em par»: o outro HomePod do par permanece marcado, não podendo ser removido isoladamente
- Apple TV com uma saída predefinida: a linha «Saída predefinida» e a opção «Definir saídas» já não restabelecem o som da televisão
- Painéis de saídas e rádios atualizados após uma atualização do plugin, sem recarregar a página

Widgets da Apple TV:
- Título, depois artista, depois álbum, tal como no widget do HomePod; o género musical já não é apresentado
- Tipo de mídia em francês: o comando **Type Media** tem agora os valores «Musique», «Vidéo» ou «TV» (anteriormente: «Music», «Video», «TV»); **a adaptar nos vossos cenários** que testam este valor

Rapidez:
- Comandos enviados mais rapidamente: a verificação de que o daemon está a funcionar, efetuada antes de cada comando, é agora praticamente instantânea

Capas:
- A capa também é exibida quando aparece depois da música (Spotify ou outra aplicação transmitida a partir de um telemóvel via AirPlay)
- Spotify reproduzido a partir de um telemóvel: a capa da faixa é apresentada (obtida no Spotify quando o dispositivo não a fornece)
- Link **Abrir no Spotify** nos widgets para uma faixa do Spotify, em vez do link do Apple Music
- O link **Abrir no Apple Music** abre a loja do país selecionado na configuração do plugin, sendo a França a predefinição (anteriormente: sempre a loja americana)
- Anúncios no Spotify: imagem por predefinição imediata (antes: cerca de vinte segundos de espera)

Imagens:
- Página de equipamentos: os HomePod de 2.ª geração (HomePod 2 e HomePod mini 2) apresentam uma imagem com um «2» (as mesmas imagens que no homepTalk), e as Apple TV exibem o seu modelo por baixo do logótipo (3, HD, 4K, 4K (2.ª geração), 4K (3.ª geração), 4K (4.ª geração)). Os HomePod 2 já adicionados são reconhecidos aquando da atualização do plugin
- Ícone do plugin: um HomePod e um HomePod mini ao lado da Apple TV

Página de Saúde:
- Ordenação e pesquisa por coluna
- Modelo compatível com a versão do sistema («HomePod mini 2 (26.1)», «Apple TV 4K (3.ª geração) (26.1)»)
- ID do equipamento ao passar o cursor sobre o seu nome

Página dos equipamentos:
- Botão **Comunidade** para abrir um pedido de ajuda no fórum

## 29-11-2026 - beta
Novo serviço em Python, agora o único serviço do plugin (reinicie as dependências após a atualização):
- Um único programa que mantém uma ligação com cada dispositivo: muito menos memória e processador. Medições numa instalação com 13 dispositivos:

| | Novo demónio | Antigo demónio | Ganho |
|---|---|---|---|
| Processo | 1 | 29 | |
| Memória | ≈ 103 MB | ≈ 1,9 a 2 GB | ≈ 19 vezes menos |
| Processador em leitura | 0,34 % | 2,40 % | ≈ 7 vezes menos |
| Processador em repouso | 0,36 % | 1,92 % | ≈ 5 vezes menos |

- Dependências mais leves e mais rápidas de instalar; os ficheiros do antigo daemon são eliminados durante a atualização e os seus processos são encerrados
- Configuração simplificada do plugin: já não é necessário escolher o daemon nem utilizar o botão de reparação
- Apple TV 3: reprodução em curso reiniciada pelo demónio, sem ter de iniciar um novo programa de cada vez
- Volume, modo de espera e funções disponíveis recebidas em tempo real: o Jeedom já não consulta os dispositivos a cada minuto
- Capa recuperada pelo demónio assim que a música muda, uma por dispositivo
- O volume do HomePod pode ser ajustado mesmo quando não está a reproduzir
- Erros reais nos comandos: notificação caso uma função não esteja disponível com a fonte atual (por exemplo, reprodução aleatória com o Apple Music no HomePod), erro caso o dispositivo recuse
- Detecção de dispositivos pelo daemon
- Emparelhamento da Apple TV a partir do Jeedom com um guia passo a passo (também no telemóvel, com o teclado numérico ativo por predefinição), sem necessidade de SSH; um único botão e um estado global «Emparelhada / A emparelhar»; a Apple TV é ativada e fica visível assim que estiver emparelhada
- Detecção de Apple TVs demasiado recentes para o pyatv, incluindo a nova Apple TV 4K (4.ª geração) de 2026 (sistema operativo desconhecido e sem comandos criados anteriormente)
- Notificação quando se clica num botão enquanto o serviço está parado
- Apple TV: é apresentada uma mensagem de erro quando uma aplicação não pode ser iniciada (aplicação descarregada ou não instalada), em vez de simplesmente não acontecer nada
- As chaves de emparelhamento são eliminadas juntamente com o equipamento
- Na Apple TV, os emparelhamentos chamam-se «Jeedom AirPlay» e «Jeedom Companion» (em vez de dois «Jeedom»)
- Apple TV: as chaves de emparelhamento são sempre carregadas aquando da ligação (anteriormente, uma Apple TV ainda não detetada ou uma Apple TV HD podia ligar-se sem elas, daí a mensagem «app_list não suportada» e o modo de espera desconhecido), e a lista de aplicações é enviada em cada ligação
- **Debian 12, no mínimo**

Widgets da Apple TV, com as mesmas melhorias do widget do HomePod e muito mais:
- O título, o nome do artista e o nome do álbum aparecem em CSS quando são demasiado longos (também funciona no Safari)
- Animação de carregamento após «Anterior»/«Seguinte» ou quando o dispositivo está a carregar, e indicação quando o demónio está parado
- A posição avança em tempo real durante a reprodução
- As opções «Aleatório» e «Repetição» aparecem a cinzento quando a fonte não as suporta (2 novas informações: «Aleatório» disponível / «Repetição» também disponível na Apple TV 4 e versões posteriores)
- Textos traduzidos, widget utilizável através do teclado e com um leitor de ecrã
- Widget com a altura de dois widgets do HomePod; o álbum é apresentado por baixo do título; indicador de progressão por baixo da capa (posição e tempo restante ao passar o cursor ou ao tocar, além de aparecer na linha que se desloca)
- Painel de informação removido (não mostrava nada além do widget): o botão «i» passa a ser o ícone da Apple «Abrir no Apple Music», exibido quando a faixa provém do Apple Music (nova informação: ID do iTunes na Apple TV 4 e versões posteriores)
- Painel de aplicações renovado: desce desde a parte superior até acima dos botões Menu / Início (todos os botões permanecem visíveis), opaco, com a aplicação em execução, uma lista de lançamento legível e um botão «Atualizar a lista»
- Ícones em SVG, nítidos em ecrãs Retina

As bolhas informativas dos widgets do HomePod e da Apple TV são agora menos intrusivas: já não aparecem bolhas informativas nos botões mais óbvios; as que permanecem (modelo, reprodução aleatória/repetição indisponíveis, estado de reprodução, posição, Apple Music) são as discretas do navegador.
Multiroom:
- Novidades sobre **Saídas de áudio** (HomePod, Apple TV 4 e outros) e **Reprodução através de** (HomePod): quais os dispositivos que reproduzem o som e de onde vem o som de um HomePod
- Widget do HomePod: «Reprodução através de…» no painel de informações
- A Apple TV que envia o som para os HomePods: os botões + / - e o regulador ajustam o volume desses HomePods (nem individualmente, nem ao mesmo nível), o volume apresentado corresponde à média entre eles (antes, os botões + / - não faziam nada)
- Home Cinema (Apple TV 4K de 4.ª geração): nova configuração **Home Cinema** na Apple TV, para ativar os HomePods; estes assumem o volume e exibem «Reprodução através de» quando reproduzem o som
- Nível de volume ao iniciar o serviço: mais de 50 exibido por engano numa Apple TV, nem 0 nos HomePods de um sistema de cinema em casa
- Painel **Saídas** nos widgets da Apple TV e do HomePod: selecionar os HomePods que reproduzem o som (caixa de seleção) e ajustar o volume de cada um; comandos **Adicionar uma saída**, **Remover uma saída**, **Definir as saídas** e **Volume de uma saída** para os cenários
- Um HomePod que recebe o som de outro dispositivo controla a saída desse dispositivo a partir do seu painel «Saídas»; o próprio HomePod e o sistema de cinema em casa permanecem sempre na saída; os HomePods de um sistema de cinema em casa estão reservados para a respetiva Apple TV
- Configuração do Home Cinema: guardada apenas com os 4 HomePods assinalados (ou nenhum); os respetivos widgets ficam ocultos e a opção «Visível» fica bloqueada enquanto fizerem parte desta configuração

Widgets:
- Barra de progresso do HomePod: posição ao passar o cursor, atualizada em tempo real
- Painéis «Info» (HomePod) e «Apps» (Apple TV): já não há o efeito de «salto» ao abrir; o painel «Info» só se fecha com a cruz (texto selecionável)
- O cursor do rato aponta apenas para os elementos clicáveis; já não há barra de deslocamento no painel «Info» do Firefox
- Caracteres especiais (apóstrofo, etc.) exibidos corretamente nos títulos; volume da Apple TV centrado entre + e -

- Documentação atualizada

## 27-11-2026 - beta
Muito trabalho nos widgets, sobretudo no do HomePod:
- Dispositivos móveis: o widget móvel volta a funcionar como no Dashboard (já não exibia nada)
- Fundo desfocado limpo no iPhone/iPad: sem bordas nítidas ao carregar ou ao mudar de música
- O estilo dos widgets já não é guardado na cache do Safari após uma atualização
- Ecrã tátil: já não há botões a ficar «presos» em cinzento após serem premidos; os botões «anterior» e «seguinte» permanecem a cinzento até se mudar de música
- Novo painel de informação (botão «i»): capa desfocada como fundo, título/artista/álbum numa única linha com rolagem se for demasiado longo (a opção de rolagem funciona agora também no Safari)
- Ao lado da capa: animação de carregamento após «Anterior»/«Seguinte» ou quando o dispositivo está a carregar (máximo de 20 s), e indicação quando o dispositivo está parado
- Barra de progresso por baixo da capa e no painel «Info» (ao passar o cursor por cima: posição, duração, percentagem e tempo restante)
- Ícones em SVG, nítidos nos ecrãs Retina
- Textos do widget traduzidos (inglês, alemão, espanhol, italiano, português) e widget utilizável através do teclado e com um leitor de ecrã
- As opções «Aleatório» e «Repetição» ficam a cinzento quando a fonte não as suporta (por exemplo, Apple Music reproduzido diretamente no HomePod), com duas novas informações: «Aleatório disponível» / «Repetição disponível»
- Link «Abrir no Apple Music» no painel «Informações» quando a faixa provém do Apple Music (nova informação: ID do iTunes)
- Tema preto por predefinição, caso o tema configurado já não exista
- Limpeza: modelos antigos para dispositivos móveis, imagens e código não utilizados eliminados
- Atualização das traduções e da dependência do Axios

## 11-11-2026
- remoção das imagens dos backups, poupança de espaço considerável

## 30-10-2026
- Tem havido muitas atualizações desde 2024, mas a de hoje permite a compatibilidade com os novos HomePods Mini 2 lançados hoje e até suporta as suas novas cores :)

## 05-11-2024
- Atualização da biblioteca pyatv

## 06-10-2024
- Forçar a reinstalação do venv para resolver o problema «chacha»
- eliminou um aviso no PHP 8

## 12-09-2024
- Migração para o NodeJS 20

## 10-09-2024 - beta
- Atualização para permitir atualizações no Debian > 12.0

## 29-08-2024 - beta
- Jeedom 4.4 Obrigatório
- Debian 11 obrigatório

## 12-08-2024 - beta
- Traduções e atualização das traduções em inglês, alemão, espanhol, italiano e português

## 03-07-2024 - beta
- exclusão do venv para a cópia de segurança
- Adicionado no Market que o Debian Buster (10) já não é suportado

## 05-04-2024 - beta
- Correção para a versão 4.4 no widget

## 14-09-2023 - beta
- ATENÇÃO: ATUALIZAÇÃO DO NODEJS 18 prevista para 30 de setembro: não faça esta atualização antes dessa data se tiver outros plugins NodeJS. Está previsto que todos os plugins sejam migrados a 30 de setembro, mas se atualizar antes, corre o risco de que deixem de funcionar até lá!!!

## 02-06-2023 - beta
- Adicionar a atualização do wheel antes da instalação do plugin
- Omissões nos registos de alterações anteriores: nova versão da biblioteca para suporte ao volume em tempo real

## 03-02-2023 - beta
- Adicionado suporte para o HomePod 2 :)

## 16-08-2022 - beta

- 321 atualizações, demasiadas para enumerar aqui; trata-se de uma versão beta, por isso...

## 08-07-2022 - beta
- Atualização importante (sim, eu sei que já faz algum tempo) :)
- Compatível apenas com a Apple TV 4 e versões posteriores (já não tenho a versão 3, por isso não posso verificar e não é uma prioridade!)
- Compatível apenas com o Jeedom 4.2 e versões posteriores
- Compatível apenas com o Debian Buster e versões posteriores (10+)
- É NECESSÁRIO eliminar as vossas Apple TV existentes e voltar a descobri-las!
- É NECESSÁRIO reinstalar as suas dependências
- O modo de funcionamento mudou; é necessário efetuar dois emparelhamentos (apenas um, se for um Apple TV 3) do Apple TV via SSH (um para o AirPlay e outro para comandos avançados, como o desligamento total e não apenas uma combinação de teclas, além da possibilidade futura de iniciar determinadas aplicações) (o comando a introduzir está visível no equipamento; copie-o e cole-o no SSH; em seguida, será exibido um código na sua Apple TV; introduza-o no prompt de comando e, depois, copie a longa sequência exibida após «You may now use these credentials:» e cole-a no equipamento e guarde.)
- **Não é preciso enviar comentários sobre se isto ou aquilo funciona ou não. Já sabemos tudo o que não funciona. Mas esta versão serve apenas para vos permitir ter um mínimo «essencial»**
- No aTV4 e outras versões: criação dos comandos «Abrir a aplicação xxxxx», que permitem abrir as aplicações em questão na Apple TV (é obrigatório emparelhar com a aplicação complementar!)

## 01-06-2022 - beta
- utiliza o Node.js 16

## 21-05-2020 - beta
Projeto totalmente renovado!!
- Novo widget! (Obrigado a @Wators)
- Demónio para tempo quase real no aTV4+
- Painel (Obrigado a @Wators)
- Muitas pequenas novidades aqui e ali e estabilização do conjunto (Obrigado a @Wators)

Erros conhecidos:
- A função «Repeat» apresenta problemas; se estiver desativada («OFF»), a reprodução pára.
- Os estados de repetição não correspondem aos estados reais (desfasamento).

## 19-04-2020 - beta

- Revisita com @Wators


## 23-08-2018 - beta

- Inicialização

