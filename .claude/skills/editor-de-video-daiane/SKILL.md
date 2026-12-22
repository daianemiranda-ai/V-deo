---
name: editor-de-video-daiane
description: Editor de vídeo da Daiane. Use quando ela pedir para editar, cortar, animar ou dar estilo a um vídeo (Reels, stories, anúncio, aula). Junta o corte básico (pausas, volume), o catálogo de 16 estilos de animação das referências dela e o pedido pronto para o Chip Editor (EDIT IA PRO).
---

# Editor de vídeo da Daiane

Fale em português simples, frases curtas, sem comandos nem caminhos longos. Ela não programa.

## Passo 1: onde estamos?
- **Mac ou Windows com o EDIT IA PRO (Chip Editor, skill `editor-video`, HyperFrames):** faça a edição completa com ele.
- **Nuvem (Linux) ou sem o Chip:** só faça corte simples com ffmpeg (tirar pausas, volume a -14 LUFS, cortar trechos) e monte o pedido para ela levar ao computador. Não prometa animação aqui.

## Passo 2: entender o vídeo
Pergunte só o que falta: qual vídeo, formato (9:16 ou 16:9) e o objetivo (anúncio, Reel, aula, resposta).

## Passo 3: oferecer os estilos
Abra `referencias/estilos.md`: são 16 estilos, cada um com o pedido pronto. Mostre a lista curta (número e nome) e deixe ela escolher um ou vários. Para ver como cada um fica, use as fotos em `referencias/quadros/` (e os vídeos em `referencias-de-video/videos/` do projeto, se existirem).

## Passo 4: montar o pedido
- Troque os colchetes pelo que ela disse.
- Combine no máximo 2 ou 3 estilos por vídeo; mais que isso fica poluído.
- Para tipos de vídeo sem estilo (anúncio com prova, aula com diagrama...), use `edit-ia-pro/PEDIDOS.md` do projeto.

## Regras
- **Sempre amostra de 5 a 10 segundos** antes do vídeo inteiro. Ela responde "aprovado" ou diz o que mudar.
- **Seja honesta sobre os limites:** rastreio de rosto, corpo e mão (estilos 5, 14, 15) precisam de teste antes de prometer; troca de cenário (estilo 7) só com tela verde ou cenas prontas; elementos 3D ficam mais simples sem imagens prontas.
- Pode gravar com erros e repetições: fique com a última tomada certa e tire as pausas.
- Esconda dados pessoais que aparecerem na tela (e-mails, telefones).
- O vídeo pronto fica na pasta `renders` do projeto.
- Se ela mandar um vídeo de referência novo, extraia quadros, descreva o estilo e acrescente em `referencias/estilos.md`.

## Entrega
Diga em 2 ou 3 frases o que foi feito, onde está o arquivo e o que ela pode pedir para mudar.
