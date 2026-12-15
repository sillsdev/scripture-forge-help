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

Digite sua pergunta na caixa **Pergunta**. Se você deseja adicionar uma versão de áudio da pergunta, clique no botão **Gravar**. Pode ser que você receba uma solicitação para dar acesso ao seu microfone. Quando você terminar de gravar, clique em **Parar Gravação**. Você pode então reproduzir a gravação para ouvir como ficou. Clique no botão **Tentar novamente** se não estiver satisfeito com o resultado. You can also upload an audio file instead of recording, if you prefer.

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

1. Clique na caixa de seleção no topo da lista. Isso selecionará todas as perguntas.
2. Clique em **Importar Perguntas Selecionadas**.

### Import a subset of questions {#1850d745ac9e8045aa5bd2ab9ce99fbc}

Você também pode filtrar para um subconjunto das perguntas:

1. Use as caixas de **referências de** e **referências até** para especificar os versículos em que você deseja que as questões comecem e terminem.
2. Por exemplo, se você quiser importar apenas as perguntas sobre Marcos 5:
   1. Insira **MRK 5:1** no campo **Referência de**.
   2. Insira **MRK 5:43** no campo **Referência até**.
3. Clique na caixa de seleção no topo da lista para selecionar todas as questões. Only the questions that are shown will be selected.
4. Clique em **Importar Perguntas Selecionadas**.

:::note

You don't have to remember that there are 43 verses in Mark 5 in order to filter for all the verses in the chapter. If you click the dropdown arrow in the **Reference to** box, a dialog will open allowing you to select a book, chapter, and verse. Once you select Mark 5, it will list the verses in Mark 5, and you'll be able to select the last one, which is verse 43. Alternatively you can type **MRK 5:100** in the **Reference to** box, and all the verses in Mark 5 will be included, even though there isn't actually a verse 100 in Mark 5.

:::

### Importing questions from Transcelerator {#1850d745ac9e8003815fc894b8baaeb7}

[Transcelerator](https://software.sil.org/transcelerator/) is a plugin for Paratext that has a bank of ready-made comprehension checking questions in several major languages. Those questions can be translated within Paratext, exported to Scripture Forge, and then after a sync, imported into Scripture Forge.

To import questions from Transcelerator:

1. Download and install Transcelerator from [software.sil.org/transcelerator/download](https://software.sil.org/transcelerator/download/).
2. Restart Paratext.
3. From within Paratext, launch Transcelerator.
4. Within Transcelerator, open the **File** menu and click **Produce Scripture Forge Files**.
5. Type the translations of the English questions you want to use in the **Translation** column. For each question that's ready, select the **Confirmed** check box for the questions.
6. Close Transcelerator, and do a send and receive with Paratext.
7. In Scripture Forge, in the navigation sidebar, click **Sync with Paratext**. On the page that opens, click **Sync with Paratext** to send and receive the Transcelerator questions from Paratext.
8. Click on **Manage questions** under the **Community Checking** section in the navigation sidebar. Em seguida, clique no botão **Importar**.
9. Uma caixa de diálogo abrirá pedindo que você escolha de onde você deseja importar as perguntas. Click **Import from Transcelerator**.
10. Select the questions you want to import. The steps for doing this are exactly the same as in the section above titled **Importing questions from a spreadsheet**. Refer to that section for instructions on filtering for the questions you want.
11. Click **Import Selected Questions** and your questions will be added to the project.

### Importing questions from tagged Paratext notes {#27f4373ac9934884976eacc1cc3a4a25}

You can add questions as notes in Paratext and later import them into Scripture Forge as community checking questions. In order to do this, you need to create a note tag in Paratext that you will use to identify which notes you want to import as questions.

To import questions from Paratext notes:

1. In Paratext, choose a single, consistent tag you'll add to the notes you want to import as questions.
2. Create or edit the notes you want to import. The text of the note should be the same as the content you want to become a Community Checking question. Add the tag you've designated for this purpose.
3. Do a Send/Receive to sync the notes with the Paratext server.
4. In Scripture Forge, open the project and sync with Paratext.
5. Navigate to the **Manage questions** page and click the **Import** button.
6. Select **Import from Paratext**.
7. Choose your designated tag from the dropdown list.
8. Select the questions that you want to import and click **Import Selected Questions**.

## Attach audio recording of the text {#1850d745ac9e80e795f3d611356e74d5}

Scripture Forge can play an audio recording of each passage for community checkers. To do this, you will need to upload an audio file and a timing file for each chapter. Timing files allow Scripture Forge to highlight each verse as it is being spoken.

### Recording the text {#1850d745ac9e805eb4b1c0f05d6da02a}

Scripture Forge supports audio in .mp3 and .wav file formats. Timing files are supported from HearThis, aeneas, Audacity, and Adobe Audition.

One of the simplest options is to use [HearThis](http://software.sil.org/hearthis) to record the translation. [This guide](https://software.sil.org/downloads/r/scriptureappbuilder/Scripture-App-Builder-08-Using-HearThis-for-Audio-Recording.pdf) will walk you through the process of recording scripture and producing audio and timing files. Skip the steps at the end about using Scripture App Builder.

The [resources](https://software.sil.org/scriptureappbuilder/resources/) for Scripture App Builder discuss more advanced approaches, such as using Glyssen for a dramatized audio recording.

### Creating timing files {#1850d745ac9e80c7b583c6d50193d7c9}

If you already have audio recorded, there are several options for creating timing data.

You can automatically generate timing files using aeneas by following [these instructions](https://software.sil.org/downloads/r/scriptureappbuilder/Scripture-App-Builder-07-Using-aeneas-for-Audio-Text-Synchronization.pdf).

Alternatively, you can manually create timing files using Audacity by following [this guide](https://software.sil.org/downloads/r/scriptureappbuilder/Scripture-App-Builder-06-Using-Audacity-for-Audio-Text-Synchronization.pdf). Outra opção é o Adobe Audition. Os dados de temporização do Adobe Audition são compatíveis nos formatos de tempo decimal ou em FPS. Não temos suporte para o formato “samples”.

### Attaching audio {#1850d745ac9e80668685c9ea58252d6b}

Para enviar arquivos de áudio e temporização, na barra lateral, clique em **Perguntas e respostas**, Navegue para o capítulo onde você quer anexar o áudio e, em seguida, clique no ícone **Gerenciar Áudio** no canto superior direito. Clique em **Procurar Arquivos** e selecione a gravação de áudio e o arquivo de tempo associado a esse capítulo, e então clique em **Salvar**.

![](./645317227.png)

