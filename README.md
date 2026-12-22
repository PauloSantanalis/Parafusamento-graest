# Sistema de Parafusamento Automático

Registro da montagem do sistema de parafusamento automático: esquemas elétricos, documentos, fotos, vídeos e um gêmeo digital 3D da pneumática da mesa de alimentação de parafusos.

Projeto elétrico: ProVision. Robô SCARA HIWIN com controlador RC4, CLP Delta AS228P-A com expansões AS16AM10N e AS16AN01R, duas bandejas vibratórias e quatro conjuntos de escape de parafuso.

## Conteúdo

| Pasta | O que tem |
|---|---|
| [`esquemas/rev27`](esquemas/rev27) | Diagrama elétrico revisão de 27 folhas (atual) |
| [`esquemas/rev14`](esquemas/rev14) | Diagrama elétrico revisão de 14 folhas (anterior, substituída pela rev. 27) |
| [`documentos`](documentos) | Manual do controlador HIWIN RC4, BOM pneumática (parte 1), análise do projeto e árvores de peças dos modelos na Fusion |
| [`fotos/montagem`](fotos/montagem) | Fotos da mesa, das bandejas e dos conjuntos |
| [`fotos/anotadas`](fotos/anotadas) | Fotos com a identificação das portas (FRL e manifold) |
| [`videos/montagem`](videos/montagem) | Vídeos da montagem e do roteamento das mangueiras |
| [`videos/fusion`](videos/fusion) | Gravação de tela do modelo "Estrutura base fechamento" na Fusion |
| [`gemeo-digital`](gemeo-digital) | Gêmeo digital 3D da pneumática (página HTML) |

## Gêmeo digital

Baixe [`gemeo-digital/index.html`](gemeo-digital/index.html) e abra no navegador (precisa de internet para carregar a biblioteca 3D). Toque numa mangueira para ver o trajeto em raio-X, da válvula ao atuador, com tubo, comprimento e status de montagem.

As medidas do modelo foram estimadas por fotos e vídeos. A distribuição das ligações nos manifolds MV1 e MV2 é uma proposta e deve ser confirmada na montagem.

## Esquemas — revisão 27

| Folha | Título |
|---|---|
| 01 | Capa |
| 02 | Dados do projeto |
| 03 | Sumário |
| 04 | Diagrama de força |
| 05 | Fonte de comando |
| 06 | Relé parada de emergência |
| 07 | Relé segurança porta |
| 08 | Comandos de segurança |
| 09 | Cortina de entrada |
| 10 | Cortina de saída |
| 11 | Controlador Delta AS200 |
| 12 | CLP AS200 exp. entradas I |
| 13 | CLP AS200 exp. entradas II |
| 14 | CLP AS200 exp. saídas |
| 15 | CLP AS200 exp. saídas II |
| 16 | Sensores indutivos parafuso |
| 17 | Esteiras processo I |
| 18 | Driver parafusadeira |
| 19 | Alimentação controlador RC4 HIWIN |
| 20 | Conector I/O robô |
| 21 | E-stop SCARA HIWIN |
| 22 | Conector ferramenta robô |
| 23 | Relé de interface II |
| 24 | Conector de passagem |
| 25 | Módulo dispensador de parafuso |
| 26 | Sensores e válvulas |
| 27 | Pneumática |

## Observação

O primeiro vídeo (`visao-geral-montagem-2026-12-21.mp4`) foi recomprimido em H.264 para caber no limite de 100 MB por arquivo do GitHub. Os demais estão como foram gravados.
