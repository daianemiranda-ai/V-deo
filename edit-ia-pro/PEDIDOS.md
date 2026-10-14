# Pedidos prontos do Chip Editor (EDIT IA PRO)

Abra uma conversa **nova** no Claude do seu computador (Mac ou Windows, onde o EDIT IA PRO está instalado),
copie o pedido do tipo que você quer e troque o que está entre colchetes.

## O básico

- **Primeiro teste:** edita o vídeo de teste que está na pasta EDIT-IA-PRO/teste
- **Qualquer vídeo:** edita o vídeo da pasta [NOME DA PASTA]

Pode gravar do jeito que sair, com erros e repetições: o Chip fica com a última tomada certa e tira as pausas.
Ele mostra primeiro o corte e uma amostra. Responda "aprovado" ou diga o que mudar.
O vídeo pronto fica na pasta `renders`, dentro da pasta do projeto.

## Por tipo de vídeo

| Tipo | Pedido |
|---|---|
| Anúncio com prova na tela | Edita esse vídeo como anúncio com prova na tela: quando eu falo '[FRASE]', mostra [O QUE MOSTRAR] em tela cheia com o rótulo '[RÓTULO]' e volta pra mim depois. |
| Anúncio estilo papelaria | Edita esse vídeo no estilo papelaria: escreve à mão em cima da minha cabeça, e quando eu listo [O QUE EU LISTO] me põe numa moldura com papel quadriculado e risca a lista quando eu falo '[FRASE]'. |
| Reel "editado ao vivo" | Edita esse vídeo no formato editado ao vivo: pílula EDITANDO AO VIVO com a etapa que eu cito, mostrando os números de verdade deste vídeo. Pode fazer tudo e me mostrar pronto. |
| Promo horizontal com objeto na mão | Edita o vídeo da pasta [PASTA DO VÍDEO] em 16:9, formato original, dinâmico: zooms nas ênfases, blocos numerados, e quando eu falo da logo ela aparece na minha mão e acompanha; a logo está em [PASTA DAS LOGOS]; trilha baixinha. Amostra primeiro. |
| Aula com tela e câmera | Edita a aula da pasta [PASTA DA AULA] em 16:9, mostra a tela inteira primeiro e depois dá zoom onde eu digito, com o nome do passo, e esconde qualquer dado pessoal; amostra primeiro com um passo. |
| VSL com momentos animados | Edita esse trecho da VSL com legenda discreta e, quando eu falo '[FRASE]', mostra [A ANIMAÇÃO QUE QUERO]. |
| Resposta a uma pergunta | Edita esse vídeo como resposta à pergunta '[PERGUNTA]': mostra a pergunta num cartão no começo, depois me deixa em tela cheia e destaca '[FRASE 1]' e '[FRASE 2]', um de cada vez. |
| Aula com diagrama | Edita esse trecho da aula em 16:9, com um diagrama que vai crescendo enquanto eu explico [O ASSUNTO]: cada parte entra quando eu falo dela. |
| Profundidade (2,5D) | No vídeo da pasta, quando eu falo '[FRASE]', põe [PALAVRA] grande atrás de mim, com profundidade, e quando eu falo '[OUTRA FRASE]' [UM OBJETO] na frente. Primeiro me mostra o teste do recorte de uns 5 segundos. Depois volta pra câmera normal. |
| Explicação em 3D | Nesse vídeo, quando eu falo [O MOMENTO], monta uma cena 3D de verdade mostrando [A IDEIA], comigo numa janelinha durante o 3D; me mostra o teste de 5 segundos antes. |
| Destaques grandes (fala curta) | Edita esse vídeo como fala curta com destaques grandes, até 12 segundos: escolhe as expressões que contam a ideia, cada uma grande no alto na hora em que eu falo e saindo antes da próxima, legenda pequena no resto, um pop em cada uma e trilha baixinha. |
| Vários ganchos, mesmo anúncio | Faz uma versão pra cada gancho da pasta [PASTA DOS GANCHOS], com o mesmo corpo e a mesma edição, só o gancho muda, e me mostra primeiro o G01. |

Os pedidos originais de cada exemplo, com o que foi feito, estão em `exemplos/`.
