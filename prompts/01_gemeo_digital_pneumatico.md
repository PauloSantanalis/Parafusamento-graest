# Gêmeo digital da pneumática · mesa de alimentação de parafusos

> Para o Claude Code, aberto na pasta do repositório `Parafusamento-graest`. Escrito pelo Claude (revisor) em
> 2026-12-22, a partir das fotos, dos vídeos e dos documentos do repositório. Versão 2: sem medidas exatas; o que
> importa é a montagem, a configuração, a posição e os componentes.

## 1. Objetivo

Refazer a representação 3D da pneumática da mesa de alimentação de parafusos do Sistema de Parafusamento Automático.
O resultado é uma página web com endereço fixo (sem app), usada por três pessoas:

- **quem monta:** onde cada peça fica e como cada mangueira é ligada, passo a passo;
- **quem faz manutenção:** como isolar o ar, o que ajustar, o que trocar e onde fica;
- **quem vai programar a lógica do CLP:** cada atuador, a válvula que o comanda, o estado com a bobina desligada e
  ligada, e os sensores.

O chefe do Paulo vai ver a página, então o acabamento é de documentação técnica de fabricante, não de protótipo.

## 2. Regra de ouro: vale o que está montado

O Paulo mudou peças em relação à documentação: faltaram peças e houve substituições. A ordem das fontes é:

1. **Fotos e vídeos da máquina real** (`fotos/`, `videos/`).
2. **O que o Paulo informou:** todas as conexões e mangueiras são de 6 mm.
3. **Documentação** (`documentos/bom-pneumatica-parte-1.xlsx`, `esquemas/rev27`, `documentos/analise-do-projeto.md`):
   só como referência e para listar divergências. Ela nunca vence a foto.

**Medidas exatas não são necessárias.** O que precisa estar certo é a montagem:

- que peças existem e quantas;
- onde cada uma fica em relação às outras: lado, altura, frente ou trás, orientação;
- como estão ligadas e configuradas.

As dimensões são aproximadas: proporcionais às fotos e, quando o modelo da peça for identificado, com o tamanho do
datasheet. A página diz isso uma vez, sem marcar cada número.

Toda ligação e toda configuração na página dizem de onde vêm:

- `foto/vídeo`: com o arquivo e o tempo;
- `Paulo`: o que ele informou;
- `datasheet`: com o link;
- `projeto`: da BOM ou do esquema.

O que não se vê fica `a confirmar` e entra na lista da etapa 1. Não invente ligação, modelo de peça nem saída do CLP.

## 3. Escopo desta tarefa

- **Dentro:**
  - a estrutura da mesa e as duas bandejas vibratórias NTG;
  - a entrada de ar e a unidade de preparação (FRL);
  - os manifolds de válvulas;
  - os quatro conjuntos de escape (cilindro, sopradores e sensor);
  - todas as mangueiras e o trajeto delas.
- **Só como contexto:** a célula robótica ao lado, como um volume simples, para mostrar onde a mesa fica.
- **Fora, por enquanto:**
  - a pneumática da célula (travas, garras, alinhadores, carrossel);
  - a elétrica, exceto o que o programador do CLP precisa saber de cada válvula e sensor.

## 4. O que o revisor já viu nas fotos e vídeos (ponto de partida: confira tudo)

**Mesa.**

- Estrutura de tubo de aço pintado de preto, com tampo de chapa preta e furos por onde as mangueiras descem.
- Eletrocalhas cinza recortadas: no perímetro do tampo, uma no centro (de frente para trás) e um quadro em volta da
  bandeja 1.
- Controladores das bandejas (NTG) presos numa perna; pés niveladores e, talvez, rodízios.
- A frente da mesa é a vista da foto `mesa-frente-bandejas-1-e-2.jpg`: bandeja 1 à esquerda, bandeja 2 à direita.

**Bandejas.** Duas bandejas vibratórias NTG, com base cilíndrica e panela de inox com trilho em espiral e saída. A
bandeja 1 alimenta os conjuntos 1 e 3; a bandeja 2, os conjuntos 2 e 4.

**Conjunto de escape: o padrão é o conjunto 2, da bandeja 2.** Fontes: `bandeja-2-avanco-e-sopradores.jpg`,
`detalhe-cilindro-e-bloco-de-escape.jpg` e o fim do vídeo `…562`. Ele tem:

- coluna de perfil de alumínio com placa de base, e um suporte de alumínio;
- cilindro compacto (confira se é guiado) com duas reguladoras de fluxo em cotovelo, de parafuso serrilhado;
- bloco de escape preto com duas reguladoras em cotovelo (os sopradores) e um sensor indutivo M12 com porcas;
- o trilho de saída da bandeja chegando ao bloco.

As mangueiras do conjunto 2 têm nome: **Avanço 2.1 e Avanço 2.2** (as duas portas do cilindro) e **Soprador 2.1 e
Soprador 2.2**. Use o mesmo padrão nos quatro conjuntos: Avanço N.1/N.2 e Soprador N.1/N.2, com N = número do conjunto.

**Conjuntos 1, 3 e 4.**

- Os conjuntos 1 e 3 (bandeja 1) estão incompletos. No modelo eles aparecem completos, iguais ao conjunto 2
  (espelhados se for o caso), com o status `previsto · aguardando peças` e cada peça que falta marcada.
- O conjunto 4 também segue o padrão do 2. Confira o que já está montado nele.

**Válvulas.** Ficam embaixo do tampo, numa travessa preta da estrutura, em pelo menos dois manifolds diferentes:

- um de válvulas 5/2 de corpo preto, com botão vermelho de acionamento manual, bobina com conector e as saídas A/B com
  conexões azuis em cima;
- outro de base de alumínio, com válvulas de rótulo aparentemente Camozzi (símbolo 5/2), conector DIN transparente com
  etiqueta (uma delas é **V13**) e silenciadores de bronze. Cada válvula tem uma conexão metálica e uma porta roscada
  aberta.

Conte as posições de cada manifold nos vídeos `…549`, `…562`, `…565` e `…574`. As etiquetas das bobinas (V1, V2… V13…)
são o nome de cada válvula no modelo e na tabela do CLP.

**Ar.**

- A entrada vem do compressor por uma mangueira vermelha.
- O FRL tem corpo cáqui, dois copos (filtro e um segundo: confira se é lubrificador ou coalescente), manômetro e
  manopla "puxe e gire". Fica preso numa barra preta (`unidade-de-ar-frl.jpg`, vídeo `…574`).
- A saída do FRL vai, em mangueira azul, para os manifolds.

**Mangueira.** PU azul translúcido 6×4, marcado no próprio tubo (visível na foto do detalhe).

**A página atual** (`gemeo-digital/index.html`, também em https://claude.ai/artifact/8DuqyHm15KzJXFoVjrq533):

- **Aproveite as ideias de interação:** a lista de ligações, o raio-X do trajeto, o status gravado no navegador, o
  mapa das válvulas, a ocupação das eletrocalhas e a cópia da tabela.
- **Não aproveite a geometria.** As medidas foram estimadas. Os manifolds são dois iguais, de 8 posições, numa chapa
  imaginada. As peças são caixas. Há conexões de 8 e de 10 mm.
- Guarde a versão atual em `gemeo-digital/v1/` antes de mudar qualquer coisa.

**Documentação × montado** (só para a lista de divergências):

- **BOM:** é toda SMC:
  - 16 válvulas SY5120 em 4 bases de 4;
  - cilindros MGPM20-20 e reguladoras AS2201F;
  - filtro AWD30, válvula de bloqueio VHS30 e partida suave AV3000.

  A máquina montada usa outras peças.
- **Esquema rev. 27:**
  - Folha 15, saídas de válvula ligadas à panela:
    - Y206 e Y209, as duas com o rótulo "VALV STOP 1 PARAFUSO PANELA";
    - Y207 e Y210, as duas com "VALV TRAVA 1 CARROSSEL";
    - Y208 ("sopra parafuso A") e Y211 ("sopra parafuso B").
  - Folha 15, comando das bandejas: Y204 liga o alimentador e Y205 liga a panela.
  - Folha 14: Y107 e Y108 ("válvula alimentador parafuso Y e Z").
  - Folha 16: os sensores em anel HX-DGS-22N1 (A1–A4 PNP, B1–B4 NPN) não têm endereço X.
  - Folha 27: só dois cilindros, com válvulas de duplo solenoide (V1-A/B e V2-A/B). A folha 26 chama essas bobinas de
    VALV-01, VALV-02, VALV-STOP 01 e VALV-STOP 02.

## 5. Etapa 1: levantamento do que está montado (antes de modelar)

1. **Varredura.**
   - Extraia quadros de todos os vídeos com ffmpeg e monte folhas de contato.
   - Escreva `levantamento/montado.md` com uma linha por componente: o que é, quantos, onde fica, em que arquivo e
     tempo aparece, e o que fica em dúvida.
   - Guarde no repositório só os quadros de referência que a página usa: JPEG, no máximo 50, com cerca de
     100 KB cada.
2. **Identificação.**
   - Leia o que for legível nas peças: rótulos das válvulas, do cilindro, do FRL, dos sensores e das bandejas, e as
     etiquetas V….
   - Para cada modelo identificado, busque na internet o datasheet oficial (medidas externas e posição das portas) e
     uma imagem de referência. Anote o link.
   - Peça sem modelo legível vira `não identificada`, com o tamanho tirado das fotos.
   - As imagens são referência: o modelo 3D é geometria própria. Não use foto de produto como textura.
3. **Lista de confirmação.** Gere `levantamento/confirmar.md` com o que só se resolve olhando a máquina. No mínimo:
   - em que manifold, posição e saída (2 ou 4) cada mangueira está ligada;
   - qual etiqueta V… tem cada válvula;
   - se cada soprador tem válvula própria ou se os dois dividem a mesma válvula (um na saída 2 e outro na 4);
   - se algum soprador está numa saída que fica com ar com a bobina desligada. Numa 5/2 monoestável essa é a saída 2,
     e o soprador ficaria soprando o tempo todo;
   - se o cilindro tem sensor de posição;
   - se há válvula de bloqueio com cadeado e descarga do ar antes do FRL;
   - o que é o segundo copo do FRL;
   - o que faz cada soprador.

   No fim da lista, as fotos de perto que resolveriam as dúvidas: cada rótulo, cada bobina com a etiqueta, as duas
   pontas de cada mangueira e a travessa das válvulas, de frente.
4. **Mande ao Paulo** a lista, com um resumo de cinco linhas, e siga para a etapa 2 sem esperar. Quando ele responder,
   atualize o modelo e a página.

## 6. Etapa 2: o modelo 3D

**Dados separados do desenho.** `gemeo-digital/dados/` (JSON com schema) é a fonte única: a página só desenha o que
está nos dados. Cada item tem:

- id e nome;
- tipo, fabricante e modelo (ou `não identificada`);
- posição e orientação aproximadas, em mm, com a origem no canto frontal esquerdo do tampo, na face de cima (X para a
  direita, Y para trás, Z para cima);
- a origem da informação;
- status: `instalado`, `faltando`, `substituído` ou `a confirmar`;
- a referência de foto ou vídeo e o link do datasheet.

**Componentes com a forma real.** O nível de detalhe é o que um técnico reconhece a um metro de distância. O tamanho
vem do datasheet, quando a peça for identificada, ou da proporção nas fotos:

- **válvula:** corpo, bobina, conector com tampa e LED, botão manual e conexões nas portas;
- **manifold:** base com as tampas das pontas, entrada P, silenciadores e bujões;
- **FRL:** corpo, copos com dreno, manômetro e manopla;
- **cilindro:** corpo com os rasgos, haste ou guias, placa, e as reguladoras nas portas;
- **bloco de escape:** reguladoras e sensor M12 com porcas;
- **bandeja NTG:** base, panela com trilho em espiral e saída;
- **estrutura:** perfis de alumínio com a seção ranhurada real, tubos de aço com espessura, tampo com os furos, e
  eletrocalhas com dentes e tampas.

Se o Paulo baixar o CAD oficial (STEP) de alguma peça:

- converta para glTF, por exemplo com `occt-import-js`;
- comprima com `gltf-transform` (Draco ou meshopt);
- use no lugar do modelo feito à mão.

Antes de publicar, confira se a licença do fabricante permite.

**Mangueiras.**

- Tubos de 6 mm com curvas suaves, sem dobras.
- O trajeto é o real: sai da válvula, passa pelo furo do tampo, segue dentro da eletrocalha e chega à conexão do
  atuador, com folga visível nas pontas.
- A cor padrão é o azul translúcido real; a cor por conjunto fica como opção.

**Visual e desempenho.**

- Materiais PBR (alumínio, aço pintado, latão, PU translúcido, inox) e sombra suave.
- Abre em celular e tablet, com meta de 30 fps ou mais num celular médio. Peças repetidas são instanciadas.
- three.js copiado para a pasta do site, sem CDN.
- Os dados estão em Z para cima; a conversão para o Y para cima do three.js fica num lugar só.

## 7. Etapa 3: o guia (abas da página)

- **Montagem.**
  - Passo a passo por conjunto, no padrão do conjunto 2.
  - Cada passo destaca as peças, leva a câmera para a vista certa e diz o que fazer, por exemplo: "ligue Avanço 4.1 na
    saída 4 da válvula V…".
  - Cada ligação tem status (feita ou pendente), gravado no navegador.
- **Ligações.**
  - Todas as mangueiras: de onde sai, para onde vai e o trajeto.
  - O raio-X do trajeto e a cópia da tabela, como na v1.
- **Lógica (CLP).** Uma tabela por atuador, com:
  - o conjunto e a função;
  - a válvula (etiqueta, manifold e posição) e o tipo (por exemplo, 5/2 monoestável com retorno por mola);
  - a saída usada (2 ou 4) e o estado do atuador com a bobina desligada e ligada;
  - o sensor que confirma o movimento;
  - a saída do CLP no esquema rev. 27, quando houver, ou `a definir`.

  Uma animação mostra o ar mudando de lado ao ligar e desligar a bobina. Abaixo da tabela:
  - a lista de divergências entre o montado e o esquema (seção 4);
  - por conjunto, o que cada atuador faz fisicamente;
  - separada e marcada `proposta: validar com o projetista`, uma sequência possível em GRAFCET simples. Se não der para
    inferir com segurança, deixe só as perguntas.
- **Manutenção.**
  - FRL: dreno, troca do elemento e ajuste da pressão.
  - Ajuste das reguladoras de fluxo, silenciadores e troca de válvula.
  - Como isolar e despressurizar antes de mexer. Se não houver válvula de bloqueio com cadeado e descarga, mostre isso
    como ponto de atenção, citando a NR-12 e a ISO 4414 para a equipe conferir.
- **Peças.** A lista do que está montado, com o que falta, e uma coluna "projeto (BOM)" só como informação.

Em todas as abas:

- vistas prontas: geral, mesa, embaixo do tampo (válvulas), cada conjunto e o FRL;
- vista explodida do conjunto, corte, rótulos e busca;
- um tour automático curto, para apresentar.

## 8. Verificação, em toda etapa

- **Capturas** com o Chromium e a GPU do PC (Playwright), em celular (390 × 844) e desktop (1440 × 900), salvas em
  `gemeo-digital/capturas/`.
- **Foto real × modelo**, lado a lado e na mesma vista aproximada, para cada conjunto, para os manifolds e para o FRL.
  O modelo só passa se a disposição bater com a foto.
- **Testes automáticos:**
  - os dados validam no schema;
  - cada mangueira liga dois pontos que existem;
  - nenhuma conexão fora de 6 mm;
  - toda ligação e toda configuração têm origem, ou estão em `a confirmar`.
- **Console** sem erros, e o tempo de abertura medido.
- **PDF de revisão:** ao fim de cada etapa, um PDF curto em `levantamento/revisoes/`, com as capturas, o que mudou e as
  dúvidas, para o Paulo mandar ao revisor.
- **Revisão independente:** um agente que não escreveu o código confere as capturas contra as fotos antes de cada
  entrega.

## 9. Publicação

- Publique pelo GitHub Pages do repositório, com um workflow do GitHub Actions que publica a pasta `gemeo-digital/`.
  O endereço fica parecido com `paulosantanalis.github.io/Parafusamento-graest`.
- Antes da primeira publicação, pergunte ao Paulo se a página pode ser pública. O repositório já é.
- Atualize o README com o link e duas linhas de uso.

## 10. Pronto quando

- Os quatro conjuntos estão modelados no padrão do conjunto 2, com o status certo e as peças que faltam marcadas.
- Os manifolds estão no lugar real, com o número real de posições e as etiquetas.
- O FRL e a entrada de ar estão no lugar real.
- Todas as mangueiras têm origem, destino e trajeto.
- A disposição de cada conjunto, dos manifolds e do FRL bate com as fotos.
- A aba Lógica está completa, com `a definir` onde falta informação e a lista de divergências.
- A página abre pelo endereço web, no celular e no computador, sem erros.

## 11. Como trabalhar

- **Antes de começar:** leia este arquivo inteiro, olhe o repositório e mostre ao Paulo um plano curto, com as etapas
  e o que vai precisar dele.
- **Agentes:** use agentes em paralelo onde o trabalho se divide: varrer vídeos, pesquisar datasheets, modelar
  componentes e revisar.
- **Git:**
  - commits pequenos, em português, começando pela parte que mudou (`levantamento:`, `gemeo:`, `docs:`);
  - push no `main` ao fim de cada etapa, nunca com `--force`;
  - nada de vídeo novo nem arquivo grande sem combinar.
- **Idioma:** escreva e responda em português do Brasil.
- **Dúvidas:** pare e pergunte só quando um engano não puder ser desfeito. No resto, siga com a opção mais
  conservadora e anote a dúvida em `levantamento/confirmar.md`.
