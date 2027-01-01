# Oregairu 1+2 — Tradução PT-BR (Switch)

## 💛 Apoie o projeto

Se esta tradução te ajudou, considere uma doação via Pix para o Obikuni:

<img src="pix-qr.png" width="220" alt="QR Code Pix">

Chave Pix (aleatória): `5a22132b-7547-4aa6-9970-a40723da073e`

Ou em Bitcoin (rede Bitcoin):

<img src="btc-qr.png" width="220" alt="QR Code Bitcoin">

Endereço BTC: `bc1qnr0synve8x6f5qpz3v4ge43r3v9cgnds327wq9`

Tradução para o português brasileiro dos dois jogos **Yahari Game demo Ore no Seishun Love Come wa Machigatteiru** (Oregairu) do Nintendo Switch — pacotes **1** e **2**, os dois já incluídos (são um pacote só, Title ID `0100E0D0154BC000`).

> ⚠️ Projeto de fã, sem afiliação com a MAGES./5pb. Você precisa do jogo original. Nenhum arquivo do jogo é distribuído aqui — só a tradução.

## Créditos

- Tradução e mod: **Obikuni** + IA "Escravo"
- Pesquisa pública de formato que ajudou no caminho: [pitifulmonkey](https://pitifulmonkey.dev/project/oregairu-english-patch/) (relato do patch inglês), Committee of Zero (sc3tools/charset), [wetor/MagesTools](https://github.com/wetor/MagesTools)
- Nenhum texto dos patches ingleses foi copiado; a tradução foi feita do japonês.
- Outra tradução: [Xenoblade Chronicles 3 PT-BR](https://github.com/obikuni/xenoblade-chronicles-3-ptbr)

## Estado das versões

| Versão | Estado | Resumo |
|---|---|---|
| Até a V1.11 | Publicada | Textos 100% no arquivo; 99,4% confirmados legíveis no jogo |

A versão mais recente documentada aqui é a **V1.11**. As 198 mensagens das cenas de escrita vertical ainda não renderizam legíveis (a fonte não tem a tabela de orientação vertical); correção em teste.

## O que cada versão traz

### Até a V1.11 — O que está traduzido

- **32.351 mensagens** dos dois jogos (diálogos, sistema, e-mails, macros)
- **651 textos de script**: escolhas, títulos de cena, cartões de tópico, menus de local
- **Menus e imagens**: título, Novo Jogo/Continuar/Carregar/Opções/Extras, menu do sistema, salvar/carregar, histórico, extras, mapa
- **Fonte original** com acentos do português adicionados às letras originais

Logos dos dois jogos traduzidos; créditos originais mantidos. Pendências conhecidas: texto dentro das imagens de fundo de algumas telas, os cartões verticais e a tradução da abertura (vídeo).

## Porcentagem traduzida por categoria

Medido em dois pontos de vista: o que está traduzido **no arquivo** e o que já foi **confirmado legível no jogo** (até a V1.11).

| Categoria | No arquivo | Confirmado no jogo |
|---|---|---|
| Textos (32.351 mensagens + 651 textos de script) | 100% | 99,4% |
| Imagens (38 arquivos) | Traduzidas* | — |

- **Textos: 100% no arquivo** — 32.351 mensagens dos dois jogos (diálogos, sistema, e-mails) + 651 textos de script (escolhas, títulos de cena, cartões de tópico, menus de local). Honoríficos e nomes mantidos por escolha.
- **Textos confirmados no jogo: 99,4%** — as 198 mensagens das cenas de escrita vertical (cena do carrinho e título "Minha mocidade…") ainda não renderizam legíveis: a fonte não tem a tabela de orientação vertical; correção em teste.
- **Imagens**: menus, título e logos dos dois jogos, opções, salvar/carregar, histórico, extras, mapa — 38 arquivos. *Texto dentro das imagens de fundo de algumas telas e os cartões verticais ainda não foram traduzidos.

## Prints

| | |
|---|---|
| ![Print 1](screenshots/print-01.jpg) | ![Print 2](screenshots/print-02.jpg) |
| ![Print 3](screenshots/print-03.jpg) | ![Print 4](screenshots/print-04.jpg) |
| ![Print 5](screenshots/print-05.jpg) | ![Print 6](screenshots/print-06.jpg) |
| ![Print 7](screenshots/print-07.jpg) | ![Print 8](screenshots/print-08.jpg) |
| ![Print 9](screenshots/print-09.jpg) | ![Print 10](screenshots/print-10.jpg) |
| ![Print 11](screenshots/print-11.jpg) | ![Print 12](screenshots/print-12.jpg) |
| ![Print 13](screenshots/print-13.jpg) | ![Print 14](screenshots/print-14.jpg) |
| ![Print 16](screenshots/print-16.jpg) | ![Print 17](screenshots/print-17.jpg) |

## Instalação

1. Baixe o zip da versão desejada (`TraduOregairuVx.zip`, onde `x` é a versão) em [Releases](https://github.com/obikuni/oregairu-ptbr/releases).
2. Passe o zip inteiro para o cartão SD — um arquivo só vai rápido; não tente passar os arquivos soltos pela rede. Nos testes foi usado o **FTPD** no Switch para transferir o zip.
3. (Opcional, recomendado) Renomeie a pasta atual `atmosphere/contents/0100E0D0154BC000` para `0100E0D0154BC000_bak`, como backup para voltar atrás em segundos.
4. No **DBI**, abra o zip com **A** — dentro dele aparece a pasta `atmosphere`. Pressione **+** sobre ela e escolha **Copy**. Volte para a **raiz do cartão SD**, pressione **+** e escolha **Paste**. A pasta `atmosphere` mescla com a sua e os arquivos caem em `atmosphere/contents/0100E0D0154BC000/...`. (Foi o método que funcionou nos testes; o NX-Shell não extraiu o zip.)
5. Reinicie no Atmosphere e abra o jogo.

Para remover, apague a pasta `atmosphere/contents/0100E0D0154BC000` do SD.

## Save 100%

[SaveOregairu100V5.zip](SaveOregairu100V5.zip) — save completo (testado) que desbloqueia a galeria, os extras e o conteúdo já lido (read) dos dois jogos (**1** e **Zoku**).

Restaure o backup pelo **Checkpoint** ou pelo **JKSV**. Antes de restaurar, faça backup do seu próprio save, pois ele será substituído.

## Detalhes técnicos

- Title ID: `0100E0D0154BC000` (os dois jogos são um pacote só)
- Instalação como mod do Atmosphere, em `atmosphere/contents/0100E0D0154BC000/...`
- **Fonte original** com acentos do português adicionados às letras originais; honoríficos e nomes mantidos por escolha
- Pendências conhecidas: texto dentro das imagens de fundo de algumas telas, os cartões verticais, a tradução da abertura (vídeo) e as 198 mensagens de escrita vertical que ainda não renderizam legíveis (a fonte não tem a tabela de orientação vertical; correção em teste)

## Arquivos e SHA-256

| Arquivo | Versão | SHA-256 |
|---|---|---|
| `TraduOregairuVx.zip` (em [Releases](https://github.com/obikuni/oregairu-ptbr/releases), onde `x` é a versão) | Até a V1.11 | — |

## Reportar problemas

Achou fala estranha, cortada ou texto estourando botão? Abra uma issue com foto da tela e onde aconteceu (cena/menu) que a correção entra numa próxima versão.
