---
title: Adicionando perguntas
sidebar_position: 1
slug: /adding-questions
---

import ReactPlayer from "react-player";

## Adicionar perguntas ao Projeto {#1850d745ac9e80e09444cb3564752e31}

Para receber comentários sobre sua tradução, você precisará incluir perguntas para verificar a compreensão. Você pode importar perguntas criadas por outros, ou criar a sua própria pergunta.

:::note

Atualmente, a única maneira de obter feedback dos revisores da comunidade é fazer perguntas de revisão. Alguns administradores de projetos solicitaram que os revisores pudessem adicionar comentários ao texto, mesmo que não haja uma pergunta. Se isso for algo que possa beneficiar o seu projeto, por favor, [manifeste seu apoio à proposta](https://community.scripture.software.sil.org/t/feature-request-comments-to-any-bible-verse-chosen/2506/6) no [site da comunidade Scripture Forge](https://community.scripture.software.sil.org/).

:::

<div class="player-wrapper"><ReactPlayer controls url="https://youtu.be/J-led5En3D8" /></div>

### Criando perguntas individualmente no Scripture Forge {#1850d745ac9e8031908ef693ff578eec}

Para adicionar perguntas ao seu projeto, clique em **Gerenciar perguntas** na seção **Verificação da Comunidade** na barra lateral de navegação. Em seguida, clique no botão **Adicionar pergunta**. Um diálogo abrirá e permitirá que você crie uma pergunta.

Uma pergunta pode ser aplicada a um único versículo ou a vários versículos. Digite uma referência na caixa **Referência Bíblica** ou clique na seta do menu suspenso para selecionar um livro, capítulo e versículo. Se você quiser que a pergunta abranja vários versículos, insira uma referência final na segunda caixa. Depois que você inserir uma referência, o texto será exibido, com os versículos que você escolheu destacados.

Digite sua pergunta na caixa **Pergunta**. Se você deseja adicionar uma versão de áudio da pergunta, clique no botão **Gravar**. Pode ser que você receba uma solicitação para dar acesso ao seu microfone. Quando você terminar de gravar, clique em **Parar Gravação**. Você pode então reproduzir a gravação para ouvir como ficou. Clique no botão **Tentar novamente** se não estiver satisfeito com o resultado. Se preferir, você pode enviar um arquivo de áudio ao invés de gravar.

Clique em **Salvar** e sua pergunta será adicionada à lista de perguntas para revisão da comunidade.

![](./1916935940.png)

### Importing questions from a spreadsheet {#1850d745ac9e8085960dd88b648f0c7a}

Criar perguntas uma a uma pode ser cansativo, mas você também pode importar perguntas de uma planilha. Você pode utilizar um programa como o Microsoft Excel, Google Sheets, ou o LibreOffice Calc para criar ou editar uma lista de perguntas. Se você está procurando um conjunto de perguntas prontas, considere as [perguntas de tradução unfoldingWord®️](https://git.door43.org/unfoldingWord/en_tq). Se você acessar a página do link e clicar em um dos arquivos, poderá baixá-lo, abri-lo como uma planilha e editar a lista de perguntas.

Aqui está um exemplo de como as linhas da sua planilha devem estar organizadas para que seja possível importá-la para o Scripture Forge:

| Reference                 | Question                                                     |
| ------------------------- | ------------------------------------------------------------ |
| HEB 1:1   | A que se refere a expressão “nossos pais”?                   |
| HEB 1:2   | O que significa que o Filho é "herdeiro de todas as coisas"? |
| HEB 1:2-3 | Who is the "Son" spoken of in these verses?                  |

A planilha também pode ter mais colunas, mas todas as colunas exceto as colunas "referência" e "pergunta" não serão usadas. Os arquivos TSV publicados pelo unfoldingWord têm um formato um pouco diferente, mas também podem ser importados para o Scripture Forge.

:::note

A referência deve ter o nome do livro abreviado da mesma forma que o Paratext abrevia os nomes dos livros. Por exemplo, **HEB 1:1** é a forma aceita, mas a forma **hebraico 1:1** não é aceita.

:::

Se precisar de ajuda para deixar sua planilha no formato certo para importar no Scripture Forge, teremos prazer em ajudá-lo. Apenas envie um e-mail para [help@scriptureforge.org](mailto:help@scriptureforge.org).

1. Salve sua planilha como um arquivo CSV.

   :::note

   Se você estiver usando o Microsoft Excel, lembre-se de selecionar "CSV UTF-8 (entre vírgulas) (\*.csv)" como o tipo de arquivo ao exportar como CSV.

   :::

2. Em seguida, no Scripture Forge, clique em **Gerenciar perguntas** na seção **Verificação da comunidade**, na barra lateral de navegação.

3. Em seguida, clique no botão **Importar**. Uma caixa de diálogo abrirá pedindo que você escolha de onde você deseja importar as perguntas.

4. Clique em **Importar do arquivo CSV** e selecione o arquivo.
   1. Se você tem algumas linhas em seu arquivo que não têm uma referência e pergunta válidas, será mostrado um aviso dando ciência que essas linhas serão ignoradas.
   2. Caso contrário, será apresentada uma lista de perguntas.

### Import all questions {#1850d745ac9e80b59ae8cabac1b67e7f}

Para importar todas as perguntas do arquivo CSV, siga estas etapas:

1. Marque a caixa de seleção na parte superior da lista. Isso selecionará todas as perguntas.
2. Clique em **Importar perguntas selecionadas**.

### Importar um subconjunto de perguntas {#1850d745ac9e8045aa5bd2ab9ce99fbc}

Você também pode filtrar para exibir um subconjunto das perguntas:

1. Use os campos de **referências de** e **referências até** para especificar o intervalo dos versículos onde as perguntas começam e terminam.
2. Por exemplo, se você quiser importar apenas as perguntas sobre Marcos 5:
   1. Insira **MRK 5:1** no campo **Referência de**.
   2. Insira **MRK 5:43** no campo **Referência até**.
3. Clique na caixa de seleção no topo da lista para selecionar todas as questões. Apenas as perguntas exibidas serão selecionadas.
4. Clique em **Importar perguntas selecionadas**.

:::note

Você não precisa se lembrar de que em Marcos 5 existem 43 versículos no capítulo para filtrar todos os versículos. Se você clicar na seta suspensa na caixa de **Referência a**, uma caixa de diálogo vai aparecer permitindo que você selecione um livro, capítulo e versículo. Assim que você selecionar Marcos 5, serão listados os versículos desse capítulo, e você poderá selecionar o último deles, que é o versículo 43. Alternatively you can type **MRK 5:100** in the **Reference to** box, and all the verses in Mark 5 will be included, even though there isn't actually a verse 100 in Mark 5.

:::

### Importing questions from Transcelerator {#1850d745ac9e8003815fc894b8baaeb7}

[Transcelerator](https://software.sil.org/transcelerator/) é um plugin para o Paratext que tem um banco de verificação de compreensão já feita em diversas das principais línguas. Essas perguntas podem ser traduzidas no Paratext, exportadas para o Scripture Forge e, após uma sincronização, importadas para o Scripture Forge.

Para importar perguntas do Transcelerator:

1. Baixar e instalar o Transcelerator em [software.sil.org/transcelerator/download](https://software.sil.org/transcelerator/download/).
2. Reiniciar o Paratext.
3. No Paratext, inicie o Transcelerator.
4. No Transcelerator, abra o menu **Arquivo** e clique em **Gerar arquivos do Scripture Forge**.
5. Digite as traduções das perguntas em inglês que você deseja usar na coluna **Tradução**. Para cada pergunta que estiver pronta, selecione a caixa de seleção **Confirmada** para as perguntas.
6. Feche o Transcelerator e faça um enviar e receber no Paratext.
7. No Scripture Forge, na barra lateral de navegação, clique em **Sincronizar com o Paratext**. Na página que abriu, clique em **Sincronizar com o Paratext** para enviar e receber as perguntas do Transcelerator a partir do Paratext.
8. Clique em **Gerenciar perguntas** na seção **Verificação da Comunidade** na barra lateral de navegação. Em seguida, clique no botão **Importar**.
9. Uma caixa de diálogo abrirá pedindo que você escolha de onde você deseja importar as perguntas. Clique em **Importar do Transcelerator**.
10. Selecione as perguntas que você deseja importar. As etapas para fazer isso são exatamente as mesmas da seção acima intitulada **Importando perguntas de uma planilha**. Consulte essa seção para obter instruções sobre como filtrar as perguntas que você deseja.
11. Clique em **Importar as perguntas selecionadas** e suas perguntas serão adicionadas ao projeto.

### Importação de perguntas de notas marcadas no Paratext com {#27f4373ac9934884976eacc1cc3a4a25}

Você pode adicionar perguntas como notas no Paratext e, posteriormente, importá-las para o Scripture Forge como perguntas para revisão pela comunidade. Para isso, você precisa criar uma etiqueta de nota no Paratext que servirá para identificar quais notas você deseja importar como perguntas.

Para importar perguntas das notas do Paratext:

1. No Paratext, escolha uma única etiqueta consistente para adicionar às notas que você deseja importar como perguntas.
2. Crie ou edite as notas que deseja importar. O texto da nota deve ser o mesmo que o conteúdo que você deseja que se torne uma pergunta Verificação da Comunidade. Adiciona a etiqueta que você designou para esta finalidade.
3. Faça um Enviar/Receber para sincronizar as notas com o servidor Paratext.
4. No Scripture Forge, abra o projeto e sincronize com o Paratext.
5. Navegue até a página **Gerenciar perguntas** e clique no botão **Importar**.
6. Selecione **Importar do Paratext**.
7. Escolha sua etiqueta designada na lista de seleção.
8. Selecione as perguntas que deseja importar e clique em **Importar perguntas selecionadas**.

## Attach audio recording of the text {#1850d745ac9e80e795f3d611356e74d5}

O Scripture Forge pode reproduzir uma gravação de áudio de cada passagem para os revisores da comunidade. Para isso, você precisará enviar um arquivo de áudio e um arquivo de sincronização para cada capítulo. Os arquivos de sincronização permitem que o Scripture Forge destaque cada versículo à medida que ele é lido.

### Recording the text {#1850d745ac9e805eb4b1c0f05d6da02a}

O Scripture Forge aceita arquivos de áudio nos formatos .mp3 e .wav. São compatíveis arquivos de sincronização do HearThis, do aeneas, do Audacity e do Adobe Audition.

Uma das opções mais simples de usar é [HearThis](http://software.sil.org/hearthis) para gravar a tradução. [Este guia](https://software.sil.org/downloads/r/scriptureappbuilder/Scripture-App-Builder-08-Using-HearThis-for-Audio-Recording.pdf) irá guiá-lo pelo processo de gravação de escrituras e de produção de arquivos de áudio e temporização. Pule as etapas no final sobre como usar o Scripture App Builder.

Os [recursos](https://software.sil.org/scriptureappbuilder/resources/) do Scripture App Builder usam abordagens mais avançadas, como o uso do Glyssen para uma gravação de áudio dramatizada.

### Creating timing files {#1850d745ac9e80c7b583c6d50193d7c9}

Se você já tiver uma gravação de áudio, há várias opções para criar dados de sincronização.

Você pode gerar automaticamente arquivos de sincronização usando aeneas seguindo [estas instruções](https://software.sil.org/downloads/r/scriptureappbuilder/Scripture-App-Builder-07-Using-aeneas-for-Audio-Text-Synchronization.pdf).

Como alternativa, você pode criar manualmente arquivos de sincronização usando o Audacity, seguindo [este guia](https://software.sil.org/downloads/r/scriptureappbuilder/Scripture-App-Builder-06-Using-Audacity-for-Audio-Text-Synchronization.pdf). Outra opção é o Adobe Audition. Os dados de temporização do Adobe Audition são compatíveis nos formatos de tempo decimal ou em FPS. Não temos suporte para o formato “samples”.

### Attaching audio {#1850d745ac9e80668685c9ea58252d6b}

Para enviar arquivos de áudio e temporização, na barra lateral, clique em **Perguntas e respostas**, Navegue para o capítulo onde você quer anexar o áudio e, em seguida, clique no ícone **Gerenciar Áudio** no canto superior direito. Clique em **Procurar Arquivos** e selecione a gravação de áudio e o arquivo de tempo associado a esse capítulo, e então clique em **Salvar**.

![](./645317227.png)

