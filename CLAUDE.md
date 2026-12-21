# The Sentry: The Game: guia do projeto

Jogo de fã do Sentry (Robert Reynolds), feito como trabalho de escola por Matheus Pereira, vale bolsa num curso de tecnologia e IA. Roda no navegador em three.js r149 e é publicado no GitHub Pages: https://matheuspereira-droid.github.io/sentry-game/

O dono escreve em português do Brasil, informal. Responda sempre em português.

## Regras do projeto
- Nada de modelos 3D tirados de jogos oficiais (Marvel etc.) nem quadrinhos piratas. Use só modelos com licença livre (CC0, Royalty Free) e coloque o crédito no README.
- Não deixe designs com marca registrada mais parecidos com o original (por exemplo, a Torre do Sentinela fica com design próprio).
- Commits terminam com `Co-Authored-By: Claude <noreply@anthropic.com>`.
- Teste antes de dizer que está pronto: carregar a página sem erro e passar pelas partes que mudaram.

## Arquivos
- `index.html`: o jogo inteiro (cerca de 870 KB). Todo o código fica num único bloco `<script>{ ... }</script>`. As funções sobem para o topo do bloco (hoisting); os `const` só existem depois da linha onde são declarados, então usar um `const` antes da declaração quebra o carregamento.
- `three.min.js`, `fbxlib.js`, `gltflib.js`: motor 3D e leitores de modelo.
- `sentry_assets.js`, `hulk_data.js`: modelos e dados do Sentry e do Hulk.
- `m_*.js`: modelos embutidos em base64:
  - `m_thor.js`, `m_hulk.js`, `m_carn.js` (Carnificina), `m_meph.js` (Mefisto), `m_gob.js` (Duende), `m_cap.js` (Capitão), `m_doom.js` (Doutor Destino, de otonkart/CGTrader).
  - `m_cable.js`, `m_people.js`, `m_people2.js`: pessoas e capangas (Quaternius, CC0).
  - `m_crowd.js`: multidão animada (`window.CROWDQ`).
  - `m_ground.js`: texturas de chão asfalto/concreto/calçada (`window.GTEX`).

## Capítulos (EDS no index.html)
| # | Título | Mundo | Resumo |
|---|---|---|---|
| 1 | O Homem que Esqueceu | city (noite) | Bob lembra que é o Sentry, sobe a Torre e enfrenta o Void |
| 2 | Fúria na Amazônia | forest | rastro do Hulk na mata, luta contra o Hulk |
| 3 | A Fuga | city | fuga do Raft, Carnificina |
| 4 | Guerra Mundial Hulk | city (guerra) | Hulk na arena, prédio tombando, evacuação |
| 5 | A Era de Ouro | city (dia) | desfile, avião caindo, meteoros, Molecular |
| 6 | Vingadores Sombrios | city | Torre de Osborn, Morgana, incêndio, o Void |
| 7 | O Cerco | fields (Broxton, Oklahoma) | Asgard caindo, H.A.M.M.E.R., Ares |
| 8 | Deus Está Morto (final) | fields + vazio | funeral, Quarto Branco, laboratório, quartel, Sentry Perfeito, dois finais |

## Estrutura do código (nomes para buscar)
- **Partes da história:** `STEPS` (enter/tick/check/done), `ORDER`, `EDS[n].ord`, `goStep(i)`, `startEd(n)`.
- **Modelos de parte:** `S_talk`, `S_go`, `S_fight`, `S_catch`, `S_carry`, `S_defend`, `S_stop`, `S_tg`, `S_boss`, `S_rings`, `S_lift`, `S_fire`, `S_plane`.
- **Falas:** `say(quem, texto, duração)` e a tabela `WHO`.
- **Chefes:** `BOSSES`, `BS`, `MOVES`, `MCOL`, `BPERS`, `bossIntro`, `bossDown`, `hitBeast`.
- **Capangas:** `MIN`, `spawnMin`, `hurtMin`.
- **Herói:**
  - estado e movimento: `H`, `update(dt)`;
  - voo em 3 velocidades: `H.flyT`, `H.flyLv`, `H.flySp`;
  - golpes: Punho Solar (segurar soco), Meteoro (C + soco no ar), V rajada, Z lança, T agarrar, X finalizador, R Mil Sóis.
- **Terreno:**
  - `hgt(x,z)` dá a altura; `hgtMesh` é a altura igual à da malha desenhada;
  - `PADS` são os platôs planos de Broxton e do capítulo 8.
- **Cidade:** `CB` (prédios), `facadeW` (shader de fachada), `LIFE` (trânsito e pedestres), Times Square em `TSC`.
- **Broxton:** grupo `B7` e `B7P.town`. **Capítulo 8:** grupo `G8`, centro `C8` e locais em `P8`.
- **Pós-processamento:** `POST` (SSAO, raios de sol, nitidez, ACES) e `GRADE`/`LOOKS` por clima.
- **Menu de pausa:**
  - `SET` (configurações e dificuldade em `sentry_set`);
  - `SAVE` (`sentry_save`, `sentry_parts_N`);
  - `SKL` (árvore de habilidades Solar/Combate/Divino em `sentry_skill2`);
  - `STAT` (estatísticas).

- **Novidades de 20/12/2026:**
  - `PAD`/`pollPad` (controle);
  - `KACT`/`SET.keys` (troca de teclas);
  - `DCULL` (corte por distância);
  - nuvens no shader do céu (`SKYU.cov`, campo `cv` em `SKYP`);
  - `camClip` (câmera das cenas não entra em prédio);
  - clima `lab`.
  - contorno de luz no Sentry no shader (`HRIM`, força por clima em `setLook`, desligado quando é o Bob em `setBob`);
  - chão de campo sem repetição (`grassMat` com `GNOISE`) e grama perto da câmera (`GRASS`, só caps. 7 e 8, desvia de estrada, casa, trigo, caminho do cemitério);
  - topo dos prédios: caixas d'água, casas de máquinas, parabólicas (bloco "topo dos prédios", só visual);
  - painel de golpes no canto inferior esquerdo (`ABL`, `abilTick`) e avisos pequenos (`toast`);
  - árvore de habilidades nova: 3 ramos × 4 evoluções (`SKT`, `skHas`), pontos só por parte concluída (`skDone`, `sentry_done_N`, `sentry_skill2`);
  - campo (Broxton/cap. 8): prédios da cidade ficam desligados (`updEds.fld`) e `roofH(p,-1e9)` deixa o herói descer abaixo de 0 (antes flutuava).
  - cap. 8 em zonas (`Z8`, `zone8Tick`): só o lugar da parte atual é desenhado (cem/wr/lab/hq/nul, escolhido pela parte `g_N`); campo, água e grama somem no quarto branco e na Nula;
  - cap. 8 chão especial (`floor8`): quarto branco (`WR8R`) e plataforma da Dimensão Nula (`P8.nulY`), também em `groundAt` (chefe e capangas);
  - cap. 8 `pre8()`: gera a iluminação dos climas white/lab/day/nul e compila os shaders no começo (antes congelava a cada troca de lugar);
  - cartão de lugar: `chapter(n,título,subtítulo,lugar)` e `S_talk8(..., card)`; quarto branco com portas coloridas e faixas no chão; laboratório e quartel com mais detalhes; terminais do quartel fora das alas de vidro.
  - cap. 8 arte (`ART8`: texturas de pedra/tijolo/casca/madeira/mármore feitas no código, `rbox` caixa arredondada): cemitério com tenda do velório, caixão, muro, portão em arco, árvores secas, ciprestes, anjos, criptas, poças e feixes de luar; quarto branco com escadas, fragmentos de casa, relógio, porta-retrato, palavras e halo; laboratório com dutos, canos, câmara com anéis, microscópios e armários; quartel com árvores, cerca viva, bandeiras, colunas e guarita; Nula com arena de runas, pilares, cristais, ilhas flutuando, portal e nebulosas;
  - `bake8`: junta as peças paradas de cada zona do cap. 8 por propriedades do material (`matKey`) e os brilhos pequenos em pontos (≈930 peças → ≈160 malhas). Peças que mudam (plataformas que piscam, espelho, Terra, 4ª porta) ficam de fora. Para algo novo que muda durante o jogo, coloque no `keep` do `bake8`;
  - `DCULL` mede pelo centro da geometria no mundo (antes escondia peças juntadas, que ficam na origem); grama some no laboratório e a quantidade segue a qualidade gráfica (`QLIFE`).
  - `bakeZones(G,keepList,tag)`: versão genérica da junção de peças (`bake8` usa ela). Broxton junta depois do `groundFix` em `startEd(7)` (moinho e fogueiras ficam de fora); rua principal asfaltada com faixas; carvalhos e arbustos nos quintais.
  - cidade (caps. 3-6): `startEd` junta as decorações do capítulo com `bakeZones` (deixa de fora `DECO`, `FLOATS`, o que está no `userData` dos grupos e qualquer objeto com `userData` próprio, exceto as marcações de `BAKE_IGN`). Ao criar algo novo que se mexe num mapa, guarde a referência no `userData` ou em `DECO`, senão ele é congelado na junção. Floresta: cogumelos e galhos sem sombra, árvores até onde a neblina deixa ver.
  - trilha sonora gerada por código (`MOODS`, `MUS`, `musStep`, `musPick`): 8 climas (menu, calm, hero, tense, boss, sad, void, forest) escolhidos pelo clima/chefe/estado, volume em `SET.mus`. Cuidado: as funções ficam no mesmo bloco do resto, nomes repetidos se sobrescrevem (já existe `env` dos efeitos; a da música é `menv`).

- **Novidades de 21/12/2026 (mapas reformulados):**
  - cidade em bairros: `cityBoost`/`cityLow` (Midtown e Downtown altos, Village baixo), Central Park em `PARK`/`inPark` (lago, ponte em arco, fonte, coreto, trilhas, ~700 árvores), rios em `RIV`/`inRiver` (o asfalto `cityGround` acaba no cais; água com ondas `MANH.wM`), píeres, 2 pontes, margens do outro lado (prédios entram em `BIM`), barcos em `cityTick`;
  - Broadway: calçadão em diagonal `BWY`/`onBwy` (lotes cortados vão para `BWFREE` e viram pracinhas), círculo com coluna na esquina do parque; trânsito some no parque, no Broadway e no círculo;
  - `riverClean()` no fim do carregamento esconde enfeites dos caps. 1, 4, 5 e 6 que caíram na água;
  - Torre do Sentinela: tem a quadra `'1,-4'` inteira só para ela (`SPECB`), centro em (64,-256), de frente para o parque; nenhum prédio nasce ali. A torre sobe da rua (corpo próprio, pódio com portal, coroa solar, halo, holofotes). Altura da base fixa em 150;
  - versão velha no cache: o script no `<head>` compara `document.lastModified` com o `Last-Modified` do site e recarrega uma vez;
  - Broxton em quadras: `RD7` (ruas novas, também usadas para desviar árvores), `SHOP7` (lojas da rua principal com colisão), praça do tribunal, ferrovia, estação, silos, caixa d'água no oeste;
  - cap. 8: bloco "lugares com entorno" antes de `Z8` (grupos com `userData.z8` para cair na zona certa): estrada, carros e capela no cemitério; alojamentos, radar, torre de rádio no quartel; runas, halo partido, escada flutuante e prédios invertidos na Nula;
  - HUD: medalhão solar em `#me` (`hudTick`: `--ult` e barra de dano atrasada `#hpl`); árvore de habilidades desenhada como sol em `skDraw` (`.skw`, `.nd2`, `.skd`).
  - 2ª rodada (21/12 à tarde): Torre do Sentinela com a "Lança Solar" (agulha `SPB`/`SPH`, 3 lâminas, anéis-mirante com `RFLOOR`, estrela e farol); Central Park comprido (`PARK` = 3×6 quadras) com reservatório `RES`, Great Lawn com campos, árvores com galhos e cachos de folhas (`treeV`), grama alta perto da câmera (`MANH.grassOK` liga o `GRASS` no parque); quadras especiais `SPECB` (museu, art déco, torre de vidro de Downtown); torres-lápis na quadra `j=-4`; água `MANH.wM` com ondas em camadas e espuma (também usada no mar do Raft); pontes com arcos de pedra, estais, treliça e carros (`MANH.brCars`); porto, Estátua da Liberdade, píeres detalhados; gente no parque/Broadway (`MANH.ppl`, só com `LIFE.on`).
  - Apartamento do Bob: 3ª passada (tijolo, escada de incêndio, ar-condicionado, neon `APT.userData.neon`, banheiro, bagunça, poeira `APT.userData.dust`). Broxton 2ª passada (árvores, picapes, placas, pivôs de irrigação, sítios, gado, linha de transmissão). Floresta: cipós, raios de sol e névoa dentro de `DECO2.FD`.
  - Cuidado: `pickup`, `crowd` e outras funções/const declaradas mais abaixo no arquivo só podem ser chamadas depois (use `setTimeout(...,0)` como no bloco de Broxton e na gente do parque).
  - Teste: no Chrome sem placa de vídeo a cidade com sombras estoura a memória; para fotos, renderize sem sombra e sem pós-processamento (`R.render(S,cam)`), um navegador por foto.

## Testes
Não há suíte automática no repositório. Faça uma cópia de teste com um gancho `window.__T` (expõe `goStep`, `ORDER`, `H`, `BS`, `startEd`, `skip`), abra no Chrome headless com Playwright e passe pelas partes, verificando erros de página e o objetivo de cada parte.
