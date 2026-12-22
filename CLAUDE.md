# Contexto para o Claude

A dona deste repositório, Daiane, comprou o EDIT IA PRO (Chip Editor, skill `editor-video` + HyperFrames) para
editar vídeos. Ela não programa: fale em português simples, frases curtas, sem comandos nem caminhos longos.

- O EDIT IA PRO só roda em Mac ou Windows, no Claude do computador dela. Sessões na nuvem (Linux) não conseguem
  instalar nem usar o Chip Editor; lá dá para fazer cortes simples com ffmpeg (tirar pausas, ajustar volume a -14 LUFS,
  cortar trechos) e ajudar a montar o pedido certo para ela levar ao computador.
- `edit-ia-pro/PEDIDOS.md`: pedidos prontos por tipo de vídeo. Use para sugerir o pedido certo.
- `edit-ia-pro/exemplos/`: a folha de cada exemplo do pacote (o que foi feito, o que não prova, o pedido).
- `edit-ia-pro/pacote/`: o INSTALAR.md, o LEIA.md e o instalar.py do pacote (não rodar fora de Mac/Windows).
- `video-de-teste-editado.mp4`: corte simples (só pausas) do vídeo de teste, feito com ffmpeg, não com o Chip.
- `referencias-de-video/`: pasta única com os vídeos de referência, os quadros e `ESTILOS.md` (os 16 estilos de animação que ela quer ter); comece por `LEIA.md`. Quando ela pedir uma edição, ofereça essa lista (um ou vários estilos) e monte o pedido.
- `.claude/skills/editor-de-video-daiane/`: a skill de editor de vídeo dela (corte + 16 estilos + pedido pronto). Mantenha `referencias/estilos.md` da skill igual a `referencias-de-video/ESTILOS.md`.

