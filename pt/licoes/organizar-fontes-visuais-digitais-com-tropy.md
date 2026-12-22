---
title: "Organizar fontes visuais digitais com Tropy"
slug: organizar-fontes-visuais-digitais-com-tropy
layout: lesson
collection: lessons
date: 2026-12-22
authors:
- Eric Maia
reviewers:
- Daiane Rossi
- Francisco Nabais
editors:
- Daniel Alves
- Eric Brasil
review-ticket: https://github.com/programminghistorian/ph-submissions/issues/689
difficulty: 1
activity: presenting
topics: [data-management]
abstract: Esta lição demonstra como utilizar o Tropy para gerenciar fontes digitais compostas por imagens, permitindo trabalhar com descrições, organização, classificação, anotações e metadados em um corpus visual coeso e historicamente situado.
avatar_alt: Uma ilustração gravada de uma caixa de fichas em madeira com uma gaveta aberta, mostrando filas de fichas numeradas.
doi: 10.46430/phpt0056
---

<div class="alert alert-info">
  <h3>Contexto técnico da lição</h3>
  <p><em>Este quadro resume o contexto técnico da lição: o software e os dados utilizados, o hardware e os serviços necessários e os sistemas operacionais em que a lição foi testada.</em></p>
  <dl>
    <dt><b>Ambientes computacionais compatíveis:</b></dt>
    <dd>Windows, macOS e Linux.</dd>
    <dt><b>Compatibilidade testada:</b></dt>
    <dd>Windows 11 Home.</dd>
    <dt><b>Requisitos de hardware ou de outros recursos:</b></dt>
    <dd>Espaço em disco suficiente para as imagens e os arquivos do projeto.</dd>
    <dt><b>Software e dependências:</b></dt>
    <dd markdown="span">Tropy 1.17.2[^software1], Zotero 7.0.30[^software2] e plugin Tropy CSL 1.1.0[^software3].</dd>
    <dt><b>Dados:</b></dt>
    <dd markdown="span">Conjunto de exemplos de 121 cartazes políticos do Centro Pró-Memória da Constituinte (CPMC), custodiado pelo Museu da República (IBRAM)[^data].</dd>
    <dt><b>Serviços externos:</b></dt>
    <dd>Nenhum.</dd>
    <dt><b>Informações sobre os testes:</b></dt>
    <dd>Lição testada durante a revisão por pares em novembro de 2026.</dd>
  </dl>
</div>


{% include toc.html %}

## Introdução

Pesquisadores que trabalham com fontes visuais digitalizadas lidam frequentemente com conjuntos documentais extensos, compostos por imagens, dados descritivos, notas de pesquisa e diferentes critérios de classificação. Nesses casos, o uso de pastas, editores de texto, tabelas de dados ou programas voltados apenas para o armazenamento de ficheiros tende a limitar a organização sistemática das fontes, a criação de metadados eficientes e o desenvolvimento de formas mais complexas de análise documental.

O Tropy foi desenvolvido para responder a esse tipo de necessidade. Criado por pesquisadores e para pesquisadores, o software permite organizar, descrever, classificar, anotar e agrupar fontes visuais digitalizadas num mesmo ambiente de trabalho. O tratamento das imagens deixa de ser apenas uma etapa de armazenamento e passa a integrar, de modo mais direto, o processo de construção do conhecimento histórico.

Nesta lição apresento as principais funções do Tropy a partir de um estudo de caso: a pesquisa desenvolvida na minha dissertação de mestrado, defendida no Programa de Pós-Graduação em História da Universidade Federal Fluminense, intitulada *Cartazes da democracia: imagem, política e ação coletiva no Brasil republicano*. O corpus documental é composto por 121 cartazes de cunho político, produzidos por movimentos sociais no contexto da Redemocratização do Brasil.

A lição dialoga com *[Gestionar fuentes primarias digitales con Tropy](/es/lecciones/gestionar-fuentes-primarias-digitales-con-tropy)*, de Douglas McRae, publicada no *Programming Historian en español*, mas constitui uma proposta original ao mobilizar outro conjunto documental e outra experiência de pesquisa. No final, espera-se que o leitor seja capaz de: criar um projeto no Tropy; importar imagens; trabalhar com metadados, etiquetas e notas; associar múltiplas imagens a um mesmo item; realizar backups; e exportar dados para outros usos académicos. Também serão apresentados recursos avançados, como a instalação de plugins e a integração com o Zotero, que permitem aproveitar os metadados organizados no Tropy na gestão de referências bibliográficas e documentais.

## Descrição do Tropy

O Tropy é um software livre, gratuito e de código aberto de organização, descrição e gestão de fontes primárias digitalizadas. Desenvolvido, inicialmente, no Roy Rosenzweig Center for History and New Media, da George Mason University e, posteriormente, apoiado por outras instituições dedicadas à pesquisa digital, o programa foi concebido para atender às necessidades de pesquisadores que trabalham com fotografias de documentos, imagens de objetos, materiais de arquivo e coleções digitais. A sua principal proposta é oferecer um ambiente de trabalho capaz de reunir procedimentos de organização documental, descrição, classificação, anotação e recuperação de informações num único projeto.

{% include figure.html filename="pt-or-organizar-fontes-visuais-digitais-com-tropy-01.jpg" alt="Tela inicial do Tropy, com a interface do aplicativo aberta." caption="Figura 1. Imagem da tela inicial do Tropy." %}

O software tem sido amplamente utilizado por pesquisadores das Humanidades, especialmente, em investigações que envolvem grandes conjuntos de fontes visuais. Entre os seus recursos estão a criação de metadados personalizados, o agrupamento de imagens, o registo de notas de pesquisa e a exportação estruturada dos dados produzidos. Além da aplicação, o projeto disponibiliza documentação técnica, materiais de formação, um fórum de usuários e acesso público ao código-fonte. Mais informações podem ser encontradas no [website oficial do Tropy](https://tropy.org/).

## Conjunto de dados

Como mencionado anteriormente, esta lição utiliza como exemplo um conjunto específico de cartazes que integra a [Coleção de cartazes do Centro Pró-Memória da Constituinte (CPMC)](https://atom-museurepublica.museus.gov.br/index.php/29bt-t3yb-gaxa), hoje sob a guarda do Museu da República, no Rio de Janeiro, cujo acervo digital (AtoM) pode ser consultado [aqui](https://atom-museurepublica.museus.gov.br/). Este reúne materiais relacionados com a Assembleia Nacional Constituinte e com a participação da sociedade civil, incluindo cartazes de entidades e movimentos populares que atuaram nos debates em torno das Emendas Populares, da Constituinte e da Constituição de 1988. Para esta lição, foi escolhido este conjunto por oferecer um caso especialmente fértil para demonstrar o uso do Tropy no tratamento de fontes digitais compostas por imagens, permitindo trabalhar com descrição, organização, classificação, notas e metadados num corpus visual coeso e historicamente situado. Além disso, por se tratar de um conjunto documental já preservado institucionalmente, permite discutir questões metodológicas sobre a pesquisa com coleções históricas, o tratamento sistemático de fontes e a construção de procedimentos replicáveis em outros projetos.

## Instalar e configurar o projeto

Para acompanhar esta lição não é necessário possuir conhecimentos de programação ou experiência prévia com o Tropy. No entanto, recomenda-se que o leitor tenha familiaridade com operações básicas de informática, como instalar programas, organizar pastas e ficheiros, navegar na internet e transferir imagens para o computador. A lição foi estruturada de modo a permitir que usuários iniciantes conheçam as principais funcionalidades do software e desenvolvam, progressivamente, as suas habilidades de organização e tratamento de fontes visuais digitais. Além destas operações iniciais, serão apresentados procedimentos mais avançados, como a criação de modelos personalizados de metadados, a instalação de plugins e a integração com o Zotero, que podem ser explorados conforme as necessidades e os conhecimentos prévios de cada pesquisador.

### Instalação

O Tropy é um aplicativo para desktop. Para instalá-lo basta acessar ao website principal [https://tropy.org/](https://tropy.org/) e clicar no botão *Baixar Tropy para [nome do sistema detectado automaticamente]*. Em seguida, localize o instalador no seu disco rígido e siga as instruções do seu sistema operativo (Mac OS, Windows ou Linux). Encontrará a versão mais recente, juntamente com versões anteriores e beta, no repositório do [GitHub](https://github.com/tropy) (procure pela etiqueta 'Latest').

### Tipo de projeto

Um projeto no Tropy é o ficheiro onde os elementos de bancos de imagens são armazenados, juntamente com seus dados e metadados.

Ao abrir o Tropy pela primeira vez precisa de nomear e escolher o tipo de projeto. Recomenda-se categorizar o tipo de projeto da maneira mais abrangente possível: como um manuscrito de livro, uma tese de doutorado ou um tema geral que possa englobar múltiplas possibilidades. Por exemplo, para este projeto, em vez de nomeá-lo com o nome do ficheiro ou do repositório, poderia escolher um nome que reflita um tema geral, como 'Cartazes da Democracia'. Posteriormente, pode alterar o nome dentro do projeto.

{% include figure.html filename="pt-or-organizar-fontes-visuais-digitais-com-tropy-02.jpg" alt="Tela de criação de um novo projeto no Tropy, com opções de configuração." caption="Figura 2. Tela inicial do projeto novo no Tropy." %}

Também precisa de escolher entre um projeto padrão (`.tropy`) ou avançado (`.tpy`).

A diferença está em como o Tropy vincula as imagens ao ficheiro do projeto. Ao importar uma imagem, o Tropy estabelece um caminho entre o projeto e a imagem, exibindo-a na interface do projeto. Num projeto padrão, o Tropy faz cópias das imagens importadas, salvando-as no diretório do projeto, usando esse local como caminho. Já num projeto avançado, o Tropy usa o local original da imagem como caminho entre ela e o projeto, sem fazer uma cópia.

Com um projeto padrão, mudar a localização é mais fácil: basta transferir a pasta completa do projeto, incluindo as imagens armazenadas. Por sua vez, com um projeto avançado, o ficheiro exige restaurar o caminho entre as imagens e o projeto por meio de um processo de consolidação. Para consolidar uma imagem com um caminho corrompido (indicado por um ícone com um ponto de exclamação), basta clicar com o botão direito do mouse, selecionar **Consolidar Item** no menu de contexto e navegar até o novo local da imagem.

Geralmente, o Tropy solicita que vincule novamente outras imagens no mesmo diretório, caso mais imagens precisem de ser consolidadas.

### Localizar o projeto

A localização do projeto depende do tamanho previsto. Se escolheu um projeto padrão, precisa de verificar se há espaço suficiente no computador, disco rígido ou pasta na nuvem para armazená-lo.

### Idioma

O Tropy oferece diversas opções de idioma. Ao utilizar o Windows, pode escolher o idioma clicando nos três pontos no topo esquerdo, ao lado do logotipo do Tropy, e indo a **Editar > Preferências (ou *Ctrl+shift+S*) > Definições > Idioma**. Se utilizar Mac OS deve ir a **Arquivo > Preferências**. Selecione a sua preferência no menu.

## Importar imagens

O processo de importação é como o Tropy estabelece caminhos entre as imagens e o projeto para facilitar a descoberta ou localização das fontes. As imagens podem ser importadas nos seguintes formatos: JPG/JPEG, PNG, SVG, TIFF, GIF, PDF, JP2000, WEBP, HEIC e AVIF.

É possível importar catálogos inteiros em formato PDF. Antes de importar o ficheiro, é importante verificar a resolução de renderização do PDF, expressa em píxeis por polegada (ppi) no menu **Tropy > Editar > Preferências > Parâmetros**. O valor padrão é 72 ppi, o que facilita a importação rápida de PDFs. No entanto, pode reduzir a qualidade da exibição. Se for insuficiente, recomenda-se aumentar o valor para 144–288 ppi.

### Importar da rede

O Tropy pode importar imagens estáticas da internet. Arraste a imagem escolhida da janela do seu navegador para a janela principal do Tropy (a visualização do projeto). Se estiver a trabalhar num projeto padrão, o Tropy cria uma cópia da imagem. Se estiver a trabalhar num projeto avançado, o Tropy define um caminho contendo a URL da imagem estática.

No caso dos cartazes do CPMC, realizei a digitalização e o registo fotográfico dos documentos durante a pesquisa presencial, armazenando as imagens em formato JPEG no disco rígido do meu computador. Embora reproduções desses cartazes também estejam disponíveis num ficheiro PDF no catálogo digital do [Museu da República](https://atom-museurepublica.museus.gov.br/index.php/29bt-t3yb-gaxa), esse material não atendia plenamente às necessidades da pesquisa. Para compreender as condições de produção, circulação e utilização dos cartazes, era necessário examinar as suas características materiais, como dimensões, técnicas de impressão e gramagem do papel, além de registar detalhes específicos, como assinaturas de artistas, marcas de uso e outros vestígios presentes nos documentos. Também fotografei os versos dos cartazes, buscando identificar sinais de fixação em paredes ou murais e outras evidências de sua circulação. Essas informações, fundamentais para a análise histórica das fontes, só puderam ser obtidas por meio do contato direto com os documentos originais.

### Arrastar imagens

Pode arrastar imagens do seu computador ou de um dispositivo conectado (como um pen drive, um disco rígido externo ou uma pasta na nuvem) para um projeto do Tropy. Basta arrastar um ficheiro ou um conjunto de ficheiros para a interface principal (a visualização do projeto). O Tropy começará a importá-los para o projeto um por um.

Também pode selecionar as imagens para importar clicando nos três pontos localizados no canto superior esquerdo da interface do Tropy e, em seguida, acessando **Arquivo > Importar > Fotos (*Ctrl+shift+I*)**.

### Pastas

Também é possível importar uma pasta de imagens por meio do menu **Arquivo > Importar > Pasta**.

Crie, no seu computador, uma pasta contendo as imagens originais do projeto. Desta forma, é possível importá-las para o Tropy e, ao mesmo tempo, manter essa pasta como fonte dos ficheiros. Ao configurar uma pasta monitorada qualquer ficheiro compatível que lhe seja adicionado é automaticamente importado para o projeto. Diferentemente da importação manual, na qual o usuário precisa de selecionar as imagens que deseja acrescentar ao projeto, a pasta monitorada permite que novas imagens sejam incorporadas automaticamente, sem a necessidade de repetir o procedimento de importação. Este recurso é especialmente útil em pesquisas nas quais, ao longo do tempo, são digitalizados ou fotografados novos documentos, permitindo atualizar continuamente o conjunto documental. Para realizar essa configuração, utilize o botão *Buscar* (Figura 3) e selecione a pasta desejada.

{% include figure.html filename="pt-or-organizar-fontes-visuais-digitais-com-tropy-03.jpg" alt="Preferências do projeto no Tropy, com a opção para selecionar uma pasta monitorada." caption="Figura 3. Na secção **Projeto**, dentro de **Preferências**, é possível designar uma pasta monitorada para facilitar a importação." %}

## Ações em massa

Após importar um conjunto de imagens, é sempre recomendável processá-las e adicionar metadados imediatamente. Esta secção do tutorial descreve algumas das ações em massa que pode realizar após importar um grupo de imagens.

> Nota: ao importar ficheiros grandes para um projeto padrão, o Tropy cria cópias das imagens dentro da pasta do projeto. Caso seja necessário libertar espaço no computador, pode excluir os ficheiros da pasta monitorada, desde que tenha confirmado que a importação foi concluída corretamente e que os documentos originais estão preservados noutro local, com cópias de segurança. Pode visualizar as imagens importadas mais recentemente a partir da lista **Última Importação**, localizada na barra lateral esquerda da visualização do projeto.

### Orientação

Assim como em muitos aplicativos de edição de imagens, pode alterar a sua orientação. Clique com o botão direito do mouse (ou *Control+clique esquerdo* no Mac OS) numa imagem e selecione **Girar para a Direita** ou **Girar para a Esquerda** no menu de contexto. Selecionando várias imagens com a opção **Selecionar Tudo** (*Ctrl+A* no Windows ou *Command+A* no Mac OS), pode girá-las simultaneamente, facilitando a leitura e análise das fontes.

### Editar múltiplos campos de metadados

Metadados são, de forma simples, dados sobre outros dados: informações que descrevem, identificam, organizam e contextualizam um documento. No caso de fotografias utilizadas em pesquisa histórica, os metadados ajudam o pesquisador a saber o que a imagem mostra, quando foi produzida, quem a produziu, onde está preservada, em que fundo ou coleção se encontra, qual a sua referência de arquivo e quais temas mobiliza. Por exemplo, uma fotografia de uma manifestação política pode ter como metadados: o título atribuído pelo pesquisador; a data aproximada; o local do registo; o nome do fotógrafo ou da instituição responsável; a coleção de origem; a cota arquivística; palavras-chave como 'protesto', 'movimento estudantil' ou 'ditadura'; e, ainda, notas sobre elementos visíveis na cena, como faixas, cartazes ou personagens identificáveis. Em pesquisas históricas, estes dados são fundamentais porque permitem localizar a imagem com precisão, recuperar conjuntos documentais semelhantes, cruzar informações entre fontes e transformar um ficheiro de fotografias soltas num corpus organizado e analiticamente utilizável. Resumindo: trata-se de uma ficha catalográfica digital da fonte histórica. Na lateral direita da visualização do projeto encontra-se o modelo de metadados.

O modelo pré-configurado 'Tropy Generic' contém um conjunto de propriedades padrão para descrever um objeto de arquivo — outros modelos incluídos no Tropy podem ser selecionados na caixa com o título **item**, no lado superior direito da interface do aplicativo. Por exemplo, o modelo para documentos de correspondência — cartas, telegramas e similares — foi desenvolvido especificamente para esse fim. O Tropy também inclui um modelo baseado nos quinze elementos do [Dublin Core](https://perma.cc/4DSR-XE39) e outro destinado ao registo de metadados de ficheiros de imagens.

Para revisar e editar os campos de metadados de um objeto, clique numa imagem e preencha todos os campos desejados. Para revisar e editar os campos de metadados de vários objetos simultaneamente, mantenha pressionada a tecla *Ctrl* (Windows/Linux) ou *Command* (Mac OS) enquanto clica nas imagens desejadas. Para selecionar todos os objetos do projeto ou da lista ativa, utilize **Selecionar Tudo** (*Ctrl+A* no Windows/Linux, *Command+A* no Mac OS). Pode editar os campos presentes no modelo predefinido, sendo que as alterações são aplicadas a todos os objetos selecionados. Da mesma forma, se editar os campos de metadados de um objeto e, em seguida, selecioná-lo como parte de um conjunto, aparece um símbolo de *+*, indicando que há dados diferentes no mesmo campo para objetos diferentes. Se modificar esse campo, os novos dados são aplicados a todos os objetos selecionados.

Apesar dos cartazes da democracia não terem muitos campos de metadados em comum, isso pode ocorrer dependendo do corpus de pesquisa. Outros campos, como **Título**, **Criador** e **Data**, podem variar de acordo com cada documento. Por isso, o preenchimento dos metadados pode combinar ações em massa, para informações compartilhadas, com descrições individuais, para características específicas de cada cartaz. O desenvolvimento de modelos de metadados personalizados para coleções específicas será explicado posteriormente. Podem ser adicionados novos campos a um objeto individual, clicando com o botão direito do mouse (*Ctrl+clique* no Mac OS) no modelo de metadados ativo e selecionando **Novo Campo** no menu. Em seguida, use a barra de pesquisa para encontrar a propriedade mais apropriada. O Tropy contém um grande número de vocabulários de metadados, que serão discutidos posteriormente.

### Combinar/expandir

O Tropy permite mesclar imagens individuais em objetos com várias imagens. Mesclar imagens significa reunir dois ou mais registos visuais num único item do projeto, permitindo que sejam consultados em conjunto e associados à mesma descrição documental. Este procedimento é especialmente útil quando um documento possui diferentes páginas ou quando o pesquisador dispõe de fotografias da frente, do verso e de detalhes de uma mesma fonte histórica. Por exemplo, as diferentes páginas de uma carta ou de um manuscrito, fotografadas separadamente, podem ser reunidas num único item, preservando a sua sequência documental. Para mesclar, selecione as imagens no projeto, abra o menu de contexto (clique com o botão direito no Windows ou *Ctrl+clique* no Mac OS) e escolha **Combinar itens selecionados**. A primeira imagem selecionada torna-se na capa do novo objeto mesclado. Como alternativa, se arrastar uma imagem sobre a outra, estas são mescladas (com a segunda imagem a tornar-se na capa). Pode reorganizar a ordem das imagens no painel abaixo do modelo de metadados, no lado direito da interface.

{% include figure.html filename="pt-or-organizar-fontes-visuais-digitais-com-tropy-04.jpg" alt="Interface do Tropy que mostra imagens combinadas num único item." caption="Figura 4. Resultado da mesclagem de imagens." %}

No caso de um ficheiro PDF com várias páginas, as imagens são importadas como um objeto mesclado. Em alguns casos, é necessário desconstruir esse objeto, o que pode ser feito selecionando-o e escolhendo **Expandir Item** no menu de contexto. Como resultado obtém imagens individuais, preservando quaisquer metadados e anotações adicionados anteriormente.

Logo no início da pesquisa, ao acessar o catálogo digital disponibilizado pelo Museu da República, foi possível utilizar esse recurso para importar o ficheiro PDF que reúne os cartazes da coleção. Como o documento contém a reprodução integral do conjunto documental, as suas páginas puderam ser desmembradas em entradas individuais no Tropy, permitindo que cada cartaz passasse a constituir um item próprio dentro do projeto.

A partir desta organização inicial cada cartaz passou a constituir um item individual no Tropy, criado com base nas reproduções disponíveis no catálogo digital do Museu da República. Esta estrutura permitiu inserir metadados, notas e descrições específicas para cada documento. Posteriormente, as fotografias realizadas durante a pesquisa presencial, incluindo registos do verso, de assinaturas e de outros detalhes materiais, foram incorporadas nos respectivos itens, sem a necessidade de criar novas entradas para cada imagem. Desta forma, foi possível reunir diferentes registos visuais de uma mesma fonte histórica, mantendo as suas informações descritivas e anotações vinculadas a um único item e ampliando as possibilidades de análise documental.

## Descrever as imagens

Uma das funções mais importantes do Tropy é a descrição das fontes por meio de metadados e anotações. Os metadados permitem registar informações estruturadas em campos específicos, como o título, a autoria, a data e a procedência do documento; enquanto as notas possibilitam acrescentar observações e interpretações do pesquisador em texto livre. Além disso, é possível organizar as imagens com um sistema de etiquetas e listas personalizadas. As etiquetas permitem identificar características ou temas compartilhados por diferentes documentos, enquanto as listas permitem agrupá-los segundo critérios definidos pelo pesquisador. Estas funcionalidades, ilustradas na Figura 8, complementam a descrição documental e facilitam a organização, a recuperação e a análise das fontes históricas.

Clicar duas vezes num objeto (numa imagem individual ou em imagens mescladas) alterna o projeto para a visualização de objeto (clique na seta no canto superior esquerdo para retornar à visualização de galeria). Nesta visualização, além de continuar a inserir metadados, pode editar levemente as imagens do objeto e adicionar notas ou anotações.

O modelo de metadados aparece no lado esquerdo da interface na visualização de objeto.

Essa visualização facilita a análise da imagem e a adição de metadados individuais. É sempre recomendável inserir metadados de forma consistente. Por exemplo, se inserir o nome do criador (autor) de um ficheiro usando o sobrenome seguido do nome, mantenha esse formato. Da mesma forma, recomenda-se usar o formato de data ISO no campo **Data** (AAAA-MM-DD), em que 1730-02-01 se tornará em 1 de fevereiro de 1730. O Tropy renderiza a data num formato legível para organizar as colunas cronologicamente.

### Personalizar metadados

O Tropy inclui um editor para facilitar a criação de modelos de metadados personalizados. Em **Editar > Preferências > Modelos (ou *Ctrl+shift+S* > Modelos)**, pode revisar todos os modelos incluídos na instalação, bem como criar um modelo de metadados do zero, conforme ilustrado na Figura 5.

{% include figure.html filename="pt-or-organizar-fontes-visuais-digitais-com-tropy-05.jpg" alt="Editor de modelos de metadados personalizados no Tropy." caption="Figura 5. Construir metadados personalizados." %}

Para criar um novo modelo do zero, certifique-se de que **Novo Modelo** aparece no menu suspenso e insira os metadados necessários para o identificar: **Nome**, **Tipo**, **Criador** e **Descrição** (não é recomendável modificar o URI gerado pelo editor). Em seguida, clique em **Criar**. Usando os botões *( + )* e *( - )*, pode adicionar ou remover propriedades do novo modelo. Essas propriedades podem fazer parte de qualquer vocabulário instalado no Tropy: elementos e termos do [Dublin Core](https://perma.cc/4DSR-XE39), [vocabulários RDF](https://perma.cc/7QFJ-GDU5), [Modelo de Dados Europeu](https://perma.cc/2M2P-M5YW) e vocabulários relacionados. O Tropy oferece a flexibilidade de combinar diferentes vocabulários, bem como de usar elementos exclusivos do Tropy.

Ao adicionar uma propriedade, pode modificá-la para especificar o tipo de dados, atribuir um rótulo diferente do nome padrão, adicionar uma dica (por exemplo, 'Sobrenome, Nome', para se lembrar da ordem em que o nome do autor deve ser registado) e também definir um valor predefinido. Este último pode ajudar no processamento da origem, por exemplo, ao aplicar um modelo pré-preenchido a uma coleção com várias imagens semelhantes.

No caso dos cartazes do CPMC, é possível utilizar as informações disponíveis no catálogo digital do Museu da República como referência para a criação de um modelo de metadados personalizado no Tropy. Para isso, podem ser utilizadas propriedades como Descrição (`dc:description`), Extensão (`dcterms:extent`), para registrar as dimensões dos documentos, e Local de Criação (`Iptc4xmpExt:LocationCreated`), quando essa informação estiver disponível. Podem ser acrescentadas outras propriedades conforme as características do conjunto documental e as necessidades específicas da pesquisa.

Pode criar um modelo personalizado com base num modelo existente: escolha um modelo no menu suspenso e clique nos dois retângulos que aparecem à direita. O editor cria uma cópia, que pode salvar após revisar e confirmar os metadados — por exemplo, renomeando-a. O novo modelo conterá as mesmas propriedades do original e pode adicionar ou remover quaisquer outras que precisar.

Na pesquisa com os cartazes da democracia, o uso de metadados personalizados constituiu um dos pontos cruciais da metodologia. Na primeira fase do trabalho, realizei uma análise detalhada de cada cartaz, levando em conta aspectos materiais e documentais como dimensões, tipo e gramagem do papel, tipo de impressão, instituição responsável por sua produção — neste caso, em grande medida, movimentos sociais de luta popular — e, também, quando foi possível identificar, o artista ou fotógrafo responsável pela imagem. Além disso, registei marcas físicas relevantes, como fitas adesivas, furos, sinais de fixação, dobras e indícios de envio pelo correio. Este nível de organização tornou possível extrair informações que ultrapassavam o conteúdo visual mais imediato dos cartazes. A observação sistemática desses elementos permitiu levantar hipóteses sobre as condições de produção e circulação dos cartazes, inclusive sobre condições materiais dos grupos e formas de financiamento, a partir da qualidade material empregada, e sobre seus usos concretos, distinguindo, por exemplo, cartazes efetivamente expostos daqueles que permaneceram guardados. Em alguns casos, a presença de carimbos dos correios confirmou que o envio postal também integrava o universo de circulação dos cartazes políticos, ampliando a compreensão de suas formas de difusão. A Figura 6 apresenta um exemplo dos metadados personalizados utilizados na pesquisa, demonstrando como essas informações foram organizadas no Tropy.

{% include figure.html filename="pt-or-organizar-fontes-visuais-digitais-com-tropy-06.jpg" alt="Exemplo de item no Tropy com campos de metadados personalizados preenchidos." caption="Figura 6. Um exemplo de metadados personalizados." %}

### Campos obrigatórios e campos somente de leitura

Em modelos pré-configurados, existe sempre um ícone de sinalização ao lado do campo **Direitos**. Este ícone serve como um lembrete para preencher o campo. Essa preferência aparece no editor de modelos. Também pode definir um campo num modelo personalizado como obrigatório ou somente de leitura.

Todos esses parâmetros, juntamente com as dicas, podem ajudar a padronizar os metadados, lembrando quais elementos são mais importantes e como inseri-los para manter a consistência. Também podem ser úteis para outros usuários, caso decidam importar um modelo para os seus próprios projetos.

### Vocabulários controlados

Na janela **Preferências** (*Ctrl+shift+S*), pode revisar os vocabulários que acompanham o Tropy na opção **vocabulários**. Clique em qualquer esquema para visualizar os elementos. Pode adicionar outros vocabulários clicando no botão *+* na parte inferior da janela. Os esquemas devem estar nos formatos `.n3` ou `.ttl`. Pode visualizar uma extensa lista de esquemas de vocabulários controlados que podem ser facilmente importados para o Tropy no repositório de [Vocabulários Abertos Vinculados](https://perma.cc/35K5-65VS) (LOV)[^1].

## Editar e anotar imagens

Na visualização de objetos, existem várias ferramentas para alterar a aparência e a legibilidade de uma imagem. Também é possível adicionar anotações tanto a imagens quanto a seleções.

### Edições para facilitar a leitura

Na parte superior da visualização do objeto, existem diversas ferramentas para ajustar e rodar a imagem atual. No canto superior direito está o botão **Editar Foto** onde, utilizando controles deslizantes, é possível ajustar o brilho, o contraste, a tonalidade, a saturação e a nitidez — tudo com o objetivo de melhorar a legibilidade de documentos desfocados devido ao seu estado ou à qualidade da imagem original. A Figura 7 apresenta as ferramentas de edição de imagem disponíveis no Tropy, permitindo visualizar os recursos mencionados.

Há também uma opção para inverter as cores, um recurso que facilita a leitura de microfilmes ou que permite visualizar o negativo de uma fonte visual. 

{% include figure.html filename="pt-or-organizar-fontes-visuais-digitais-com-tropy-07.jpg" alt="Ferramentas de edição de imagem no Tropy, incluindo controles de ajuste da aparência." caption="Figura 7. Opções de edição da imagem." %}

### Seleção

Uma das ferramentas mais importantes é a ferramenta de seleção. Clique no quadrado pontilhado na parte superior da visualização do objeto e use a ferramenta de seleção para selecionar uma área da imagem. Após alguns segundos, a seleção aparece.

Pode revisar cada seleção clicando nela ou usando o painel de imagens à esquerda.

### Notas

No campo de notas pode adicionar qualquer anotação usando texto formatado. Esse texto também pode ser pesquisado na barra de pesquisa na visualização do projeto. Depois de adicionar uma anotação ao campo de notas, retorne à visualização do projeto e digite uma palavra ou frase que escreveu no campo de notas (por exemplo, 'alta gramagem'). Todos os objetos que contêm essa palavra ou frase (ou melhor, esse 'valor'), seja no campo de notas ou no modelo de metadados, aparecem na visualização do projeto. Para retornar à visualização com todos os objetos, limpe o valor digitado na barra de pesquisa. Usando este recurso pode descobrir e agrupar vários objetos na visualização principal, facilitando a conexão entre documentos que mencionam os mesmos termos. É também uma maneira de localizar rapidamente um documento específico com base na sua transcrição ou nas anotações que fez.

Dependendo da sua preferência, pode alterar o modo de exibição do campo de notas de horizontal para lado a lado. Também pode inserir links no campo de notas. É possível adicionar anotações tanto a seleções quanto a imagens. Para começar, basta digitar no campo de notas. As anotações são salvas automaticamente no banco de dados do projeto.

## Organizar imagens

Além dos metadados e das notas, o Tropy permite organizar as fontes a partir de listas e etiquetas. Estas ferramentas permitem agrupar os documentos de acordo com diferentes critérios, como temas de pesquisa, características compartilhadas ou etapas do trabalho. A Figura 8 apresenta as funcionalidades de organização por listas e etiquetas disponíveis no Tropy.

{% include figure.html filename="pt-or-organizar-fontes-visuais-digitais-com-tropy-08.jpg" alt="Interface do Tropy com recursos para organizar itens em listas e aplicar etiquetas." caption="Figura 8. Criar listas e etiquetas de organização." %}

### Listas

As listas funcionam com uma lógica parecida com a de um diretório de ficheiros com subníveis e objetos. Sempre que clicar em cima de uma lista específica, aparecem todos os seus elementos internos na tela do projeto. Para criar uma lista, clique com o botão direito do mouse (ou *Ctrl+clique* no Mac OS) na barra lateral esquerda. Selecione **Nova Lista** no menu de contexto e nomeie a pasta resultante (por exemplo, 'Constituinte'). Em seguida, pressione *Enter* ou clique com o botão esquerdo do mouse. A Figura 8 apresenta um exemplo da organização de documentos em listas no Tropy, permitindo visualizar a disposição dos itens na interface do programa.

Agora, pode arrastar as suas fontes da visualização do projeto para a nova lista. Pode adicionar uma fonte a várias listas, incluindo sublistas da lista principal. Para remover um item de uma lista, selecione esta opção no menu de contexto. Se escolher **Excluir Item**, o item é movido para a pasta 'Itens Excluídos'. Para criar uma sublista dentro de uma lista, clique com o botão direito do mouse (ou *Ctrl+clique* no Mac OS) na lista e selecione **Nova Lista**. Pode alterar a ordem de uma lista simplesmente arrastando-a para um local diferente dentro das listas; no entanto, os seus nomes aparecem em ordem alfabética.

### Etiquetas e rótulos

As etiquetas permitem classificar as fontes a partir de critérios definidos pelo pesquisador, sem a necessidade de utilizar campos estruturados de metadados. Podem ser usadas para identificar características temáticas relacionadas com os documentos, como 'artístico', 'fotográfico' ou 'constituinte', ou ainda para acompanhar diferentes etapas do trabalho, por meio de etiquetas como 'Transcrição ausente' e 'Metadados completos'. Desta forma, é possível estabelecer relações entre documentos que partilham determinadas características, facilitando a sua localização e análise.

Existem várias opções para se criar uma nova etiqueta. Selecione um ou mais objetos na visualização do projeto. No lado direito da visualização do projeto, clique no botão **Etiquetas** para abrir o seu editor. Clique em **Adicionar etiqueta ao objeto X** (sendo X o número de objetos selecionados) e digite um nome para a etiqueta. Um ponto aparece na barra de etiquetas e também ao lado do título (ou o título exibido na visualização da galeria). Usando o menu de contexto, pode alterar ou configurar a cor da etiqueta.

## Realizar cópias de segurança do projeto

Durante a pesquisa é recomendável realizar cópias de segurança periódicas para evitar a perda dos metadados, das notas e das imagens organizadas no Tropy. Para isso, feche o programa, localize o projeto no diretório em que foi salvo e copie os ficheiros para outro dispositivo de armazenamento, como um disco rígido externo ou um serviço de armazenamento na nuvem.

O procedimento depende do tipo de projeto utilizado. Em projetos padrão (.tropy) é necessário copiar a pasta completa do projeto, incluindo as imagens armazenadas. Em projetos avançados (.tpy), além do ficheiro do projeto, é necessário preservar cópias das imagens originais, pois o Tropy mantém vínculos com os locais em que elas estão armazenadas. Caso tenha criado modelos de metadados personalizados, também é recomendável exportá-los e guardar cópias de segurança.

É importante manter essas cópias atualizadas e verificar periodicamente a sua integridade para preservar o trabalho de organização documental desenvolvido durante a pesquisa.

## Exportar imagens

Pode exportar imagens individuais, objetos (com ou sem metadados e anotações) e seleções de imagens em vários formatos. Clique com o botão direito do mouse num objeto na visualização do projeto e selecione **Exportar Item** no menu de contexto. No submenu, pode escolher [JSON-LD](https://perma.cc/5QMP-2DD2) ou PDF (e, dentro do PDF, pode escolher a orientação retrato ou paisagem). A exportação em formato JSON-LD, com extensão `.json`, transmite apenas os metadados e as anotações associadas às imagens selecionadas. A imagem em si não será incluída. Para exportar a imagem com os metadados e as anotações deve selecionar a opção PDF.

A exportação por este método é semelhante à impressão (**Arquivo > Imprimir**) em formato PDF. Os parâmetros para imagens exportadas para PDF encontram-se em **Editar > Preferências > Definições**. É possível escolher entre incluir ou não imagens, metadados e notas, bem como ajustar a formatação: otimizar o tamanho e a qualidade das imagens, incluir apenas imagens com notas e permitir que o conteúdo ocupe mais de uma página. A Figura 9 apresenta a tela de preferências do Tropy, na qual é possível configurar os parâmetros de exportação de imagens e documentos em formato PDF.

{% include figure.html filename="pt-or-organizar-fontes-visuais-digitais-com-tropy-09.jpg" alt="Preferências de exportação em PDF no Tropy, com opções para incluir imagens, metadados e notas." caption="Figura 9. Tela de preferências no Tropy." %}

Para exportar uma seleção encontre o nome da seleção no painel **Fotos**, abaixo do modelo de metadados. Clique com o botão direito do mouse (ou *Control-clique* no Mac OS) sobre o nome na lista e escolha **Exportar Foto** no menu de contexto. Tem duas opções: exportar para um ficheiro ou para a área de transferência. A seleção é exportada em formato `.jpg`, sem metadados.

## Instalar programas adicionais (plugins)

Plugins, ou programas complementares, são extensões que pode instalar para facilitar a importação e exportação de imagens e metadados. Os plugins oficiais estão localizados no repositório [GitHub](https://github.com/tropy) do Tropy. Também pode acessá-los a partir do website do Tropy, na parte inferior da página inicial. Para instalar um plugin, navegue até ao repositório e baixe o que desejar. Em seguida, na janela de **Preferências** da sua instalação do Tropy, deve ativá-lo (veja os passos abaixo). Existem plugins disponíveis para integração com uma instalação do Omeka S, exportação de objetos para o [Zotero](https://www.zotero.org/) (CSL) e exportação em formatos como `.zip` e `.csv`. Além disso, é possível importar ficheiros [IIIF](https://perma.cc/YX2R-TMNE) e manifestos.

## Integração com o Zotero

O [Zotero](https://www.zotero.org/) é um software livre e gratuito de gerenciamento de referências bibliográficas, que permite organizar fontes de pesquisa, armazenar informações documentais e gerar citações e bibliografias durante a escrita académica.

Em alguns casos, pode ser útil converter os metadados armazenados no Tropy numa referência compatível com o Zotero. Isto pode auxiliar na organização das fontes e na sua conexão ao processo de escrita. É preciso deixar registado que este é considerado um uso avançado do Tropy, adequado apenas para determinados usuários.

Antes de começar, vale a pena perguntar se realmente precisa de importar registos do Tropy para o Zotero. Se o seu projeto contém documentos arquivados ou manuscritos com uma estrutura de metadados semelhante à de um item do Zotero, ou se o seu projeto contém uma série de objetos com nomes semelhantes que cita consecutivamente (boletins informativos, jornais, etc.), a importação do Tropy para o Zotero pode ser útil. Em outros casos, pode ser mais fácil trabalhar diretamente com a fonte no Zotero (se for um PDF, pode usar o leitor de PDF integrado) ou criar manualmente uma referência no Zotero para citá-la no seu trabalho. Os detalhes a seguir explicam como importar os metadados criados no Tropy a partir de um ficheiro para o Zotero.

### Instalar o plugin CSL

1. Faça o download da versão mais recente do repositório de plugins do [GitHub](https://github.com/tropy), à direita em **Releases** (em português, Lançamentos) (tropy-plugin-csl-vx.x.x.zip).
2. Na sua instalação do Tropy, abra a janela de **Preferências** (**Tropy** no Mac OS ou **Editar > Preferências** no Windows) e navegue até à secção **Plugins**. Selecione **Instalar Plugin**.
3. Selecione o ficheiro .zip baixado do repositório e clique em **Ativar** na janela **Preferências** quando esta aparecer.

### Que tipo de elemento deseja importar para o Zotero?

1. Abra a sua instalação do Zotero e crie um item de exemplo que represente uma das fontes utilizadas na pesquisa. No caso dos cartazes do CPMC pode selecionar **Arquivo > Novo Item > Documento** e preencher os campos com informações como o título do cartaz, a autoria, a data de produção e a instituição responsável por sua preservação, neste caso, o Museu da República.
2. No item de exemplo que criou no Zotero, preencha com valores fictícios (por exemplo, 'x') os campos que deseja importar posteriormente do Tropy para o Zotero. Estas propriedades devem ser as mais importantes para a construção de suas referências (Título, Data, Volume, etc.).
3. Clique com o botão direito do mouse no item de exemplo, selecione **Exportar item…** no menu de contexto e escolha o formato CSL JSON (.json) para realizar a exportação.
4. Abra o ficheiro `.json` exportado no seu navegador ou em outro aplicativo de sua preferência e identifique os termos CSL utilizados (em inglês) para cada campo preenchido no Zotero. Anote esses termos, pois serão utilizados na criação do modelo personalizado no Tropy, conforme se explica na próxima secção. Somente os campos preenchidos aparecem no ficheiro exportado.

### Criar um modelo personalizado no Tropy para importar objetos para o Zotero

1. Na sua instalação do Tropy, acesse a janela de **Preferências** (**Tropy** no Mac OS ou **Editar > Preferências** no Windows) e selecione **Modelos**. Escolha o modelo a usar nos objetos importados para o Zotero.
2. Crie uma cópia deste modelo de metadados.
3. Renomeie a cópia para diferenciá-la no menu **Modelos** (por exemplo, adicione 'Zotero' ao nome original).
4. Renomeie os rótulos das propriedades no novo modelo usando os termos CSL identificados no ficheiro `.json` exportado do Zotero, conforme a etapa 4 da secção anterior. Use letras minúsculas e respeite os hífens dos identificadores.
* Para importar com sucesso para o Zotero, o seu modelo deve incluir uma propriedade de metadados cujo rótulo seja `type` (em português, tipo), com um valor válido do padrão CSL, como `book` (em português, livro), `report` (em português, relatório) ou `document` (em português, documento). No caso dos cartazes do CPMC, pode ser utilizado o valor `document` (em português, documento), correspondente à categoria documental escolhida para o exemplo. Pode preencher esse campo para cada objeto que pretende importar ou atribuí-lo como um valor predefinido no editor de modelos.
* Nem todos os metadados do Tropy são importados para o Zotero no mesmo formato: por exemplo, valores de data ou a separação de sobrenomes e nomes. Para importar uma data, recomenda-se usar o termo CSL 'issued' (em português, emitido).
* Se alterar o idioma local no Tropy, precisa de renomear o seu modelo de importação do Zotero, substituindo as tags predefinidas pelas tags CSL (inglês).
* Nota: atualmente não é possível transferir o texto do campo 'Notas' do Tropy para o Zotero. Como alternativa, pode adicionar uma propriedade de metadados ao modelo de exportação com o identificador CSL 'note' (em português, nota) e, em seguida, copiar e colar manualmente as notas nesse campo. As notas aparecem no Zotero no campo **Extras** incluído em todos os itens.
5. Aplique o novo modelo aos objetos que deseja importar para o Zotero. Pouca coisa deve mudar em termos de valores, pois está mapeando novas tags em propriedades de metadados preexistentes.

#### Exportar objetos Tropy como um ficheiro json csl (para posterior importação no Zotero)

1. Em **Editar > Preferências** (*Ctrl+shift+S*), na secção **Plugins**, selecione **CSL** e, em seguida, **Parâmetros**.
2. Adicione uma nova instância do plugin e dê-lhe um nome para diferenciá-la no menu de contexto.
3. Selecione o modelo que acabou de criar.
4. Lembre-se de que pode criar vários modelos e opções de exportação para diferentes elementos do Zotero.
5. Retorne à visualização do projeto e clique com o botão direito do mouse no objeto — ou em vários objetos — que deseja exportar como um ficheiro `.json`.
6. Selecione **Exportar objeto > \[nome da instância do plugin]**.
7. Dê um nome ao ficheiro `.json` e salve-o. Se pretende criar uma nova coleção no Zotero, pode usar esse nome. Ao importar, o Zotero gera uma coleção com o nome do ficheiro.

### Importar para o Zotero

1. Na sua instalação do Zotero, selecione **Arquivo > Importar** e escolha um ficheiro.
2. Selecione o ficheiro `.json` exportado e clique em **Continuar** na caixa de diálogo de importação (pode decidir se deseja criar uma nova coleção).
3. Clique em **Concluído** quando a importação estiver finalizada e verifique se os itens recém-importados incluem os campos de metadados desejados (caso contrário, retorne à etapa 4 da secção anterior.)
4. A partir daqui pode gerenciar e citar essas referências a partir da sua instalação do Zotero.

## O Tropy e os cartazes da democracia

No desenvolvimento da pesquisa sobre os cartazes da democracia, o uso do Tropy produziu ganhos metodológicos importantes para a organização do corpus e para o tratamento documental das fontes. Ao reunir, ordenar e descrever sistematicamente os cartazes num único ambiente foi possível transformar um conjunto extenso e heterogéneo de imagens numa série documental comparável. A criação de metadados personalizados, o registo de notas analíticas, a classificação temática e a associação de múltiplas imagens a uma mesma entrada favoreceram uma leitura mais rigorosa dos documentos, especialmente no que se refere à sua materialidade, circulação e usos políticos.

Esse processo mostrou que o Tropy não serviu apenas para ordenar e recuperar documentos com mais eficiência. A estruturação dos dados tornou visíveis relações, recorrências, contrastes e ausências que dificilmente emergiriam de uma organização improvisada ou exclusivamente física. Desse modo, o tratamento digital das fontes visuais passou a integrar o próprio processo de interpretação histórica, contribuindo para a formulação de categorias analíticas mais precisas e para o amadurecimento das perguntas de pesquisa.

## Conclusão

No percurso desta lição foram apresentados os principais recursos do Tropy para importar, organizar, descrever e analisar fontes visuais digitalizadas. A criação de projetos, o uso de metadados personalizados, a associação de múltiplas imagens a um mesmo item e a utilização de notas, listas e etiquetas constituem procedimentos que podem contribuir para o tratamento sistemático de diferentes conjuntos documentais.

A experiência com os cartazes do CPMC demonstra como esses recursos podem ser incorporados na prática de pesquisa histórica, considerando as particularidades das fontes e as questões formuladas pelo pesquisador. Os procedimentos apresentados podem ser adaptados a outros acervos e problemas de investigação, permitindo que a organização digital dos documentos também contribua para a construção de novas possibilidades de análise e interpretação histórica.


### Notas de fim

[^software1]: Tropy Project. Tropy. Versão 1.17.2, 2025. [https://github.com/tropy/tropy/releases/tag/v1.17.2](https://github.com/tropy/tropy/releases/tag/v1.17.2).
[^software2]: Digital Scholar. Zotero. Versão 7.0.30, 2025. [https://www.zotero.org/support/7.0_changelog](https://www.zotero.org/support/7.0_changelog).
[^software3]: Tropy Project. Tropy CSL Plugin. Versão 1.1.0, 2025. [https://github.com/tropy/tropy-plugin-csl/releases/tag/v1.1.0](https://github.com/tropy/tropy-plugin-csl/releases/tag/v1.1.0).
[^data]: Centro Pró-Memória da Constituinte. Cartazes, adesivos e transparências diversas de movimentos populares no contexto da Constituinte e da Constituição. 1986–1988. Dossiê 029, BR RJMRAHI MC-CPMC-SOC-029. Rio de Janeiro: Museu da República (IBRAM). [https://atom-museurepublica.museus.gov.br/index.php/29bt-t3yb-gaxa](https://atom-museurepublica.museus.gov.br/index.php/29bt-t3yb-gaxa).
[^1]: Vocabulários abertos vinculados (em inglês, Linked Open Vocabularies ou LOV) são conjuntos de termos, conceitos e definições estruturados (como tesauros, taxonomias ou listas de autoridade) publicados de forma aberta e interligada na web, utilizando padrões de dados vinculados (Linked Data). Estes são fundamentais na Web Semântica, pois permitem que máquinas, e não apenas humanos, compreendam o significado dos dados e os conectem com outras fontes de informação. Baseiam-se em tecnologias W3C, como RDF (Resource Description Framework) e SKOS (Simple Knowledge Organization System), permitindo que diferentes sistemas entendam os mesmos termos.
