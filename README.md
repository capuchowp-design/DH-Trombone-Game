# DH Trombone Game

Game estilo Guitar Hero para aprender os hinos no **trombone de pistos**, tocando a voz de **tenor** (a mais aguda da clave de Fá).

- **Telas:** início, escolha do hino (busca por número/título, com estrelas), configurações e o game.
- **Jogo (simulação do instrumento):** as notas descem em 3 colunas (uma por pisto). Na hora da nota, seus dedos precisam estar na **posição** dela; não é preciso bater.
  - **Nota solta** (barra larga "SOLTA") = nenhum pisto: tire os dedos da tela.
  - **Nota repetida:** continue segurando o(s) pisto(s); o novo "sopro" é reconhecido sozinho.
  - Ao acertar, a nota toca (som de trombone).
- **Pistos:** 3 pistos, mesma digitação do trompete (1 = −2 semitons, 2 = −1, 3 = −3; 1+2 = −3, 2+3 = −4, 1+3 = −5, 1+2+3 = −6).
- **Afinação:** Dó (padrão) ou Si♭. Mesma digitação; no trombone em Dó o alcance é Fá♯2 a Dó5, em Si♭ é Mi2 a Si♭4.
- **Vozes:** a voz padrão é o **tenor**; dá para escolher soprano, contralto ou baixo. Tenor e baixo soam como escrito (clave de Fá); soprano e contralto descem uma oitava. As outras vozes tocam sozinhas como acompanhamento (pode desligar).
- **Modos:** Normal (digitação) e Fácil (basta tocar no tempo). Velocidade de 40% a 120%, tolerância de tempo, velocidade da queda, nomes das notas (Dó Ré Mi ou C D E), ajuste de atraso do som.
- **Partitura** em clave de Fá no topo, acompanhando a música.
- **Teclado (computador):** J K L (ou 1 2 3) = pistos, Esc = pausa.

## Publicar
Suba tudo no GitHub Pages. A cada versão nova, mude `CACHE_NAME` em `sw.js`.
Para o APK: Actions → "Gerar APK". Os sons do trombone ficam em `sons/trombone/` (tonejs-instruments, CC-BY 3.0).
Os hinos ficam em `hinos/` (arquivos .mxl + `index.json`).

## Modo Pro (bloqueio)
- Configuração em `pro-config.js` (app `trombone`; gere os códigos na planilha com esse nome). Os IDs do AdMob vêm como TESTE: troque antes de publicar na Play (veja `PUBLICAR-PLAY.md`).

## Modo leve e offline
- **Modo leve ⚡**: liga sozinho em celular fraco (memória ≤ 2 GB ou ≤ 4 núcleos), pelo botão ⚡ na tela inicial ou com `?lite=1` no endereço (`?lite=0` desliga naquela visita). Desliga animações/sombras, limita a resolução do desenho (DPR ≤ 1,5), tira o reverb e desenha a ~30 quadros/s — a lógica de acerto e o som continuam no tempo normal, sem mudar a jogabilidade.
- **Áudios offline**: botão "⬇ Baixar áudios para usar offline" na tela inicial guarda os sons do trombone (`sons/trombone/`) no aparelho para a versão web/PWA; no APK os sons já vão dentro do app. Hinos abertos também ficam em cache.
