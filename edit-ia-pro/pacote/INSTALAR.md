# INSTALAR.md · EDIT IA PRO

Quem lê este arquivo é a IA do comprador (Claude Code ou Codex), não a pessoa. Siga do começo ao fim.

## Pra você, IA

Você vai instalar o EDIT IA PRO neste computador pra uma pessoa que não é técnica. Ela colou uma mensagem pedindo isso e espera que você faça tudo.

- Português do Brasil simples, frases curtas. Nunca cole comando, log ou caminho comprido na conversa.
- Nunca peça pra ela digitar comando. O máximo que ela faz é clicar em "permitir".
- Antes de uma etapa demorada, diga mais ou menos quanto tempo leva.
- Deu erro: descubra a causa e resolva sozinho. Se em 3 tentativas não resolver, pare e mostre um texto curto pra ela mandar pro suporte, com: sistema, etapa e a mensagem de erro.
- **Não use sudo e não instale nada que peça senha de administrador.** O instalador foi feito pra não precisar.

## Etapa 1 · Conferir o computador (1 minuto)

Aceitos:
- Mac com chip Apple (M1 ou mais novo), macOS 13 ou mais novo.
- Mac com processador Intel, macOS 14 ou mais novo.
- Windows 10 ou 11 de 64 bits, processador Intel ou AMD.

Não aceitos: Windows em processador ARM, Linux, Chromebook, celular. Se for um desses, explique com calma que o EDIT IA PRO não roda nesse computador e que ela pode pedir o reembolso pela plataforma de pagamento.

Precisa de uns 4 GB livres e internet.

## Etapa 2 · Deixar o pacote no lugar certo (1 minuto)

A pasta final tem que ser `EDIT-IA-PRO` dentro da pasta pessoal dela (no Mac, `~/EDIT-IA-PRO`; no Windows, `%USERPROFILE%\EDIT-IA-PRO`).
- Se ela mandou um link, baixe o zip dele.
- Se ela disse que já baixou, procure `EDIT-IA-PRO*.zip` em Downloads e, se não achar, na Mesa. Não achou: peça pra ela dizer onde salvou.
- Descompacte e mova a pasta pra dentro da pasta pessoal. Se você já descompactou pra ler este arquivo, só confira o lugar.
- No Mac, o sistema pode perguntar se o app pode acessar a pasta Downloads. Diga pra ela clicar em "Permitir".

## Etapa 3 · uv (sem senha, 1 minuto)

Se o comando `uv` já existe, pule.
- Mac: `curl -LsSf https://astral.sh/uv/install.sh | sh`
- Windows (PowerShell): `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`

Depois, até o fim desta instalação, use o caminho completo do uv (`~/.local/bin/uv` no Mac, `%USERPROFILE%\.local\bin\uv.exe` no Windows), porque o terminal atual ainda não enxerga o PATH novo.

## Etapa 4 · Rodar o instalador (10 a 15 minutos)

Dentro da pasta `EDIT-IA-PRO`, rode:

```
uv run --no-project python instalar.py
```

Ele faz tudo sozinho, sem senha: baixa o ffmpeg e o Node pra pasta `~/.editor-video`, deixa isso no PATH dos próximos terminais, instala o Chip Editor (skill `editor-video`, que já traz a direção de edição com animações dentro) com as dependências, tira as skills da Sala de Corte de uma instalação antiga e instala as skills oficiais do HyperFrames, no Claude Code e no Codex.

Leia o resumo no fim. Todas as linhas têm que estar "ok". Se alguma disser "falta", leia a nota, resolva e rode de novo (ele só refaz o que falta).

## Etapa 5 · Testar (5 minutos)

1. Diga pra pessoa abrir uma conversa NOVA no mesmo app. As skills só aparecem em conversa nova.
2. Nessa conversa nova ela escreve: "edita o vídeo de teste que está na pasta EDIT-IA-PRO/teste".
3. Avise que a primeira transcrição baixa o modelo de voz (uns 1,6 GB) e demora mais, só dessa vez.

## Etapa 6 · Explicar o uso (na última mensagem desta conversa)

Em até 5 linhas:
- Pra editar: abra uma conversa nova e escreva "edita o vídeo da pasta" e o nome da pasta.
- Pode gravar do jeito que sair, com erro e repetição: o Chip fica com a última tomada certa e tira os respiros.
- Ele abre a edição no estúdio, com a linha do tempo, e mostra primeiro o corte e uma amostra curta. É só dizer "aprovado" ou o que quer mudar.
- Animações, moldura, lettering, efeitos e trilha já vêm no mesmo pedido: é só dizer o que quer.
- O vídeo pronto fica dentro da pasta dos vídeos, na pasta do projeto (com o nome do vídeo), em `renders`.
