# Análise automática de incidentes (tarefa na nuvem)

Este guia é lido pela tarefa agendada "DPS - Análise de incidentes". Regras de fundo: `regulamento/leitura-2027.html`, capítulo 12 (itens 12.1 a 12.28) e Anexo D. Em caso de dúvida, vale o regulamento.

## 1. Onde estão os pedidos
- Os pilotos enviam pela página `pedido.html`. O Drive da conta driveproseries@gmail.com recebe em `DPS - Pedidos de análise / <Grid> / <Pista> / <Piloto A> x <Piloto B> /` (nomes em ordem alfabética), compartilhada como leitor com o Drive conectado a esta tarefa.
- Cada envio gera `acusacao_AAAAMMDD-HHMMSS_<quem envia>_x_<outro>.txt` + `.mp4` (ou `defesa_...`). O .txt tem Grid, Pista, Volta, quem enviou, o outro piloto, o relato e o status. Na subpasta `partes` ficam as partes de 5 MB do vídeo (`<base>.parte001`, `.parte002`...), porque o conector do Drive só entrega arquivos de até ~7 MB por chamada.
- Achar pedidos: `search_files` com `title contains 'acusacao_'` e `title contains 'defesa_'` (paginar com nextPageToken). Filtrar os `.txt` (fileExtension txt) e ler o conteúdo (já vem no contentSnippet ou via read_file_content).
- Remontar o vídeo: buscar `title contains '<base>.parte'`, baixar cada parte com `download_file_content` (uma por chamada, no máx. 4 em paralelo; o resultado vai para um arquivo JSON com `content` em base64), decodificar, concatenar em ordem (parte001, 002, ...) e conferir que o tamanho total é o do `.mp4` (campo fileSize). Rode python com `-I`. Só tratar como válido se o ffprobe abrir o arquivo.
- Pedidos de teste: ignorar os que tiverem relato sem sentido (ex.: "teste", letras soltas) ou piloto "lala/po/dsannkj"; avisar o usuário uma vez e marcar como ignorado.

**Critério da Direção (24/10/2026):** na dúvida, e sem vídeo de defesa que comprove a versão do defensor, vale o ponto de vista da acusação (a Direção decide a punição). Falha comprovada de conexão (ex.: queda do lobby) afasta só a perda de 5 pts do 12.8, não esse critério.

**Defesa sem vídeo:** o piloto pode registrar a defesa marcando que não gravou. O .txt vem com `Status: SEM VÍDEO DE DEFESA` e não há .mp4 nem partes. Isso conta como defesa recebida (não aplicar 12.8): analisar só com o vídeo da acusação e o relato dos dois lados. Sem sincronia possível entre vídeos; confiança alta só se o contato e a responsabilidade estiverem claros no vídeo da acusação e o relato da defesa não os contradisser; caso contrário, média (não publicar direto).

## 2. Quando analisar um caso
Um caso = mesmo Grid + Pista + par de pilotos. Analisar quando:
- existe a acusação (e/ou o pedido do outro lado) **e** a defesa (com vídeo ou registrada sem vídeo), ou
- o prazo da defesa venceu: 5 dias depois da data da etapa (calendário em `data/mundial.json` ou `data/elite.json`, campo `calendario[].data` da pista). Sem defesa no prazo, aplicar o item 12.8 (perda de 5 pts por não enviar a defesa) e sinalizar isso ao usuário; analisar só com o vídeo da acusação e baixar a confiança.
- O pedido de análise precisa ter chegado em até 24 h após a corrida (12.1). Se chegou fora, avisar o usuário sem analisar.
Casos já tratados ficam no arquivo de estado (seção 6). Nunca analisar o mesmo caso duas vezes.
**Caso já decidido:** antes de analisar, procure em `data/incidentes.json` uma entrada da mesma pista e do mesmo par de pilotos. Se existir, o caso já foi decidido pela Direção: marque como `ja_decidido` no estado e avise o usuário em uma linha (sem reanalisar), a menos que o novo pedido traga prova nova ou o usuário peça reanálise.

**Atraso e fila:** se a tarefa não rodou (limite de uso da semana, falha) ou há vários casos juntos, trate todos os pendentes, do mais antigo ao mais novo, assim que houver capacidade. Nada se perde: os prazos contam pelas datas, e não pela hora em que a análise rodou. O prazo de 24 h do pedido (12.1) usa o campo "Enviado em" do .txt contra a data da etapa; o prazo de 5 dias da defesa conta a partir da data da etapa. Se a tarefa tiver pouca capacidade, faça primeiro a triagem de todos os casos (estado + aviso ao usuário de que há casos aguardando) e depois a análise completa de um caso por vez.

**Mensagem pronta para o piloto acusado (WhatsApp, pedido do usuário em 27/10/2026):** além do aviso de defesa, sempre incluir os dados para ele achar o próprio vídeo: etapa (nº e pista), grid, volta (ou Qualy/Sprint), quem o acusa e a descrição do incidente (relato da acusação, em 1-2 frases, sem link nem imagem do vídeo), o prazo da defesa e como enviar (pedido.html, tipo Defesa; vídeo do próprio onboard, tela inteira, horizontal, sem narração; ou marcar que não gravou). Modelo:
"Olá, <piloto>! O <acusador> abriu um pedido de análise contra você. Etapa <n> (<pista>), Grid <grid>, volta: <volta>. Relato: <descrição>. Envie sua defesa com o vídeo desse momento (seu onboard) em pedido.html até <prazo>. Sem defesa no prazo, vale o item 12.8 (−5 pts)."

## 3. Como analisar
1. Conferir os vídeos (12.3, 12.5): do próprio piloto, tela inteira, horizontal, sem narração. Registrar problemas.
2. Extrair quadros com ffmpeg: primeiro uma folha de contato (1–2 quadros por segundo) para achar o contato, depois quadros a 10–15 fps ao redor dele. Os dois onboards precisam ser sincronizados (usar o relógio/volta, as leituras de velocidade e a distância dos carros no HUD) antes de falar de quem estava à frente.
3. Reunir os fatos: posição dos eixos (dianteiro de um em relação ao traseiro/retrovisor do outro), linha usada, número de mudanças de direção do defensor, quem tinha espaço, velocidade antes e depois, dano, perda de posições, DNF.
4. Comparar com o relato de cada lado (12.2) e registrar contradições.
5. Aplicar os critérios da F1 real (12.28, Diretrizes de Padrões de Condução da FIA v4.1 e as explicações do formula1.com): quem vem atrás só reivindica espaço se o eixo dianteiro estiver ao lado do retrovisor do carro da frente; uma única defesa de posição; deixar um carro de largura de pista; quem está à frente e já passou com o eixo traseiro livre não precisa abrir espaço; toque de corrida (12.13) quando nenhum lado pode ser responsabilizado com clareza.
6. Classificar com a tabela do 12.14: sem punição, leve (4 pts), média (6), grave (10), gravíssima (20, dano grave ou DNF). Pontos de carteira (12.18.2): 3/6/8/10; limite 20 = excluído da próxima etapa. Reincidência (12.19) e demais casos do 12.20 conforme o regulamento. Contar reincidência e carteira a partir de `data/incidentes.json` (entradas já publicadas, campos `punicao`, `carteira_pts` e `categoria`).
7. Dar um nível de confiança: **alta** (contato visível nos dois vídeos, regra clara), **média** ou **baixa** (imagem ruim, contato fora de quadro, vídeo de um lado só, sincronização incerta). Em confiança baixa não sugerir punição (12.27.3).

## 4. Saída
- Dossiê curto para o usuário (celular): casos, quem acusa, resumo em 3-4 linhas, regra aplicada, decisão sugerida, confiança, dúvidas. Linguagem simples, em português do Brasil. Evitar listas longas.
- Rascunho da entrada de `data/incidentes.json`, no formato:
```json
{
  "id": "AAAA-MM-DD-<grid>-<pista>-<pilotoA>-<pilotoB>",
  "campeonato": "mundial" | "elite",
  "etapa": 18,
  "pista": "Singapura",
  "volta": "1",
  "data": "AAAA-MM-DD",
  "titulo": "Piloto A × Piloto B",
  "resumo": "O que aconteceu, em 2-3 frases.",
  "analise": "Análise por IA com os vídeos dos dois pilotos. ...",
  "regra": "Regra aplicada (F1 real + item do regulamento).",
  "decisao": "Incidente de corrida" | "Culpado: <piloto>" | "Sem punição" | "Em análise",
  "punicao": "" | "Grave (−10 pts)",
  "categoria": "" | "leve" | "media" | "grave" | "gravissima",
  "carteira_pts": 0,
  "alerta": ""
}
```
`etapa` vem do calendário (campo `n` da pista). `alerta` só quando houver orientação ao piloto. Não incluir vídeos nem links dos vídeos no site (12.27.4).
- Guardar o dossiê completo e as imagens-chave no Drive do usuário (pasta "DPS - Análises (Claude)"), nunca no repositório (o site é público).

## 5. Publicar
- **Confiança alta: publicar direto** (autorizado pelo usuário em 24/10/2026), e avisar o usuário no celular com o resumo do que foi publicado, para ele poder pedir correção. Condições: contato visível nos dois vídeos (ou acusação e defesa com versões coerentes), regra clara e punição de até "grave". **Punição gravíssima, exclusão do grid, carteira chegando a 20 pontos, qualquer dúvida de sincronia dos vídeos ou confiança média/baixa: não publicar; mandar o dossiê e esperar o usuário responder "publicar".**
- Para publicar: `git pull --rebase origin main`; acrescentar a entrada em `data/incidentes.json`; `python3 tools/validar.py`; commit e `git push origin main`. Mexer só em `data/incidentes.json`. Se o usuário pedir correção depois, ajustar e republicar.
- Depois de publicar, atualizar o estado do caso para "publicado".
- O site mostra os nomes dos pilotos (decisão atual do usuário).

## Casos a ignorar (testes do usuário em 24/10/2026)
Todos os pedidos enviados em 24/10/2026 antes das 08:00, incluindo: Lucas Bueno × Pereira (Mundial, Austrália), "lala × po" (baku), "dsannkj × jdnkfjnkzx" (baku). Marcar como `ignorado` no estado e não avisar.

## 5.1 Depois da decisão: atualizar tudo (autorizado em 24/10/2026)
Quando um caso publicado (ou confirmado pelo usuário) tiver punição em pontos:
1. `data/incidentes.json`: entrada completa, com `punicao`, `categoria` e `carteira_pts` (item 12.18.2: leve 3, média 6, grave 8, gravíssima 10; limite 20 = exclusão da próxima etapa).
2. Registrar a punição para o processamento de etapa: acrescentar uma linha em `DPS - Análises (Claude)/punicoes_pendentes.csv` no Drive do usuário (criar com o cabeçalho `campeonato;PILOTO;pontos;motivo;status` se não existir): `mundial` ou `elite`; nome do piloto em MAIÚSCULAS como em `estado_*.json`; pontos negativos (ex.: -10); motivo curto com a pista; status `novo`. A tarefa de processar etapa (no PC) lê esse arquivo e as punições entram nos construtores e na classificação dos grupos (regulamento 12.9). Não duplicar linhas.
3. **Penalidade no FGC (só registra, não tira pontos do piloto):** vale lançar logo depois da análise. A nuvem não acessa o FGC (exige o login do usuário), então no aviso do celular inclua a linha pronta para ele lançar, por exemplo: "FGC: Lucas Bueno, adicionar penalidade de 4 pontos (total de penalidade passa a 14)". Calcule o total pelo `pun` atual do piloto em `data/mundial.json`/`data/elite.json` (valor absoluto) somado às linhas ainda `novo` ou `aplicado` há pouco no `punicoes_pendentes.csv`. Se o PC do usuário estiver ligado, a rotina do PC pode lançar pelo navegador (clicar no nome do piloto, adicionar penalidades, informar a penalidade e os pontos), sempre com o "pode salvar" do usuário (INSTRUCOES_CLAUDE.md do PC). **Construtores (autorizado em 24/10/2026):** a penalidade também vale para a equipe; some os pontos negativos ao `pun` da equipe em `construtores` de `data/mundial.json`/`data/elite.json` (inclua a perda do 12.8), na mesma publicação. **Não** alterar `pts` do piloto, o `pun` do piloto na tabela geral do site nem o lastro: o desconto na tabela geral só entra depois da penúltima etapa (12.9).
4. Se a carteira de um piloto chegar a 20 pontos, não publicar sozinho: avisar o usuário (exclusão da próxima etapa).
5. Avisar o usuário no celular do que foi atualizado e do que fica para ele (a linha pronta para lançar a penalidade no FGC).

## 6. Estado
Arquivo `estado_incidentes.json` na pasta "DPS - Análises (Claude)" do Drive do usuário (criar se não existir): lista de casos com `chave` (grid|pista|par ordenado), `arquivos` (bases vistas), `status` (aguardando_defesa, rascunho_enviado, publicado, ignorado, fora_do_prazo), `atualizado_em`. Ler no início e gravar no fim. Se não conseguir gravar no Drive, avisar o usuário.

## 7. Modo Carreira (MC1 T20, Carreira 2) - autorização do usuário em 24/11/2026
- Punições do MC descontam do piloto na hora: ao publicar a decisão, somar os pontos negativos ao `pun` do piloto em `data/mc1t20.json` (ou `carreira2.json`) na mesma publicação, e também ao `pun` da equipe em `construtores`. O MC não tem lastro, então a regra do 12.9 (desconto só depois da penúltima etapa) não vale aqui. Registrar também a linha em `punicoes_pendentes.csv` (campeonato `mc1t20`, nome em MAIÚSCULAS).
- Analisar e publicar automaticamente os incidentes do MC, sem esperar o "publicar" do usuário, e avisá-lo depois no celular. Continua valendo: dúvida de sincronia dos vídeos ou confiança baixa não gera punição (12.27.3); exclusão do grid (carteira em 20 pts) é só avisada ao usuário. O `campeonato` da entrada é `mc1t20` (ou `carreira2`). O usuário ainda lança a penalidade no FGC (avisar a linha pronta).


## 8. Lições da Direção (acrescentadas em 10/12/2026, caso Fabinho Luz × Marcelo Darksid, MC1 T20 Arábia Saudita)
- O usuário enxerga o toque a olho nu onde a análise por miniaturas não viu. Para achar o contato: use o relógio da volta para sincronizar, extraia quadros a 30-60 fps só ao redor do contato (±1 s), em tamanho cheio e recortando a região das rodas e dos eixos; não confie em folha de contato reduzida. Se mesmo assim não vir o toque, diga "não vejo o toque" e peça outro ângulo; não preencha a lacuna com indícios indiretos (queda de velocidade, ícone de dano, aviso do jogo).
- Para decidir culpa, olhe em quadro parado a posição dos eixos dianteiros e o volante de cada piloto no instante do toque. Se nenhum dos dois fez movimento de fechada ou de defesa e os volantes seguem a trajetória, não há culpado: toque de corrida (12.13), sem punição, mesmo com DNF ou dano grave (a gravidade do 12.14 só vale quando há culpado).
- DNF: perda de roda ou carro que não consegue continuar é DNF; confirme no resultado final da corrida. Se houver culpado e DNF, a punição é gravíssima (−20, carteira 10) e não se publica direto.
- O aviso do jogo (colisão, 10 s) e a velocidade caindo não definem culpa.
- Quando o mesmo piloto envia acusação e defesa com o mesmo vídeo, trate como um só caso; vídeo filmado da TV pelo celular vale, mas reduz a nitidez (anote em vez de recusar).
