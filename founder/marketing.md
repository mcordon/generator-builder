# Marketing: WppManager

> **Base:** painel de 20 compradores simulados (`panel/results.md`, `objecoes.md`), conselho (`board.md`) e o site (`site.md`). **Ainda faltam** o mapa de concorrentes (`/founder-competitors`) e o preço (`/founder-pricing`). Por isso, os valores em R$ abaixo são **faixas do painel**, não preços definidos.

## 1. O que a evidência diz
- **Quem mais compra:** clientes do CdAdm (3 de 3) e imobiliárias (50%). Depois padarias (50%, amostra pequena) e contabilidade (33%). Hora marcada converteu pouco (20%).
- **Quem não compra:** quem já paga outra plataforma (0 de 4), caçadores de preço (0 de 3) e desconfiados de robô (0 de 2).
- **O que o marketing precisa responder, em ordem:** preço escondido ("por proposta"), robô e IA, perda do histórico, "a equipe não vai aprender", bloqueio do número.

## 2. Antes de divulgar (sem isso, a campanha bate na objeção nº 1)
1. **Publicar uma tabela de preço** por número de atendentes. Faixa aceita pelo painel: R$ 81 a R$ 600/mês, com o centro perto de R$ 250 (`pricing-curve.md`). → definir com `/founder-pricing`.
2. **Dois planos:** "Atendimento" (painel, fila, transferência, supervisão, IA desligável) e "Atendimento + Bot e Vendas". Quem não quer robô não paga por ele.
3. **Três garantias escritas:** migração do histórico, teste pela API oficial (o número comum fica de fora até a empresa decidir) e treinamento guiado da equipe no primeiro dia.
4. **Uma página só para imobiliárias**, focada na integração com o CdAdm.
5. **Casos reais dos 3 pagantes**, com números e com autorização. Nunca inventar.

## 3. Posicionamento (3 versões)
1. **Para imobiliárias que já usam o CdAdm**, que perdem cliente porque a mensagem ficou sem resposta no celular de alguém, **o WppManager é o WhatsApp da imobiliária que já manda boleto, nota e repasse sozinho**, integrado ao CdAdm, **diferente de uma plataforma genérica de atendimento** que não conversa com o seu sistema. ← **recomendada** (evidência: clientes CdAdm 3/3, imobiliárias 50%; a integração foi o motivo citado por quem comprou).
2. Para pequenas empresas com várias pessoas no mesmo WhatsApp, o WppManager é o painel de atendimento com preço claro e sem fidelidade, diferente de passar o celular de mão em mão. (Evidência: "usa WhatsApp Business no celular" comprou 33%; responde à objeção nº 1, se o preço for publicado.)
3. Para padarias e confeitarias, o WppManager é o bot que recebe a encomenda e o PIX sozinho, diferente de anotar pedido no papel. (Evidência fraca: 2 compradores. Mas há prova real: a Panificadora Cordon usa.)

## 4. Canais
| Canal | Por que serve | Custo | Como saber se funcionou |
|---|---|---|---|
| **1. Base de clientes do CdAdm** (e-mail, aviso dentro do CdAdm, ligação do suporte, WhatsApp para quem já é cliente e aceitou receber) | Quem mais compra (3/3) e já confia na CORDON | R$ 0 (tempo da equipe) | Testes iniciados por clientes da base; meta: 1 em cada 10 contatados pede teste |
| **2. Parceiros** (revendas e suporte de TI, já com comissão de 20%/20%/10%) | Já entram nas empresas todo mês e têm confiança | Só comissão, quando vende | Parceiros ativos e testes por parceiro |
| **3. Google Pesquisa** por intenção ("sistema whatsapp imobiliária", "whatsapp vários atendentes", "atendimento whatsapp com boleto") | Quem procura já tem a dor e está comparando, e por isso a tabela pública é essencial | R$ 500 a R$ 1.000/mês no início | Custo por teste iniciado; meta abaixo de R$ 150 |
| *Não fazer agora:* influencer de massa | Público de consumidor, não de dono de empresa; paga visualização, não cliente | — | Só micro-influencer do nicho, pago por comissão de parceiro |
| *Não fazer agora:* anúncio amplo no Instagram/Facebook | Público frio; "preço por proposta" e "robô" travam | — | Reavaliar com tabela publicada e 3 casos |
| *Nunca:* disparo em massa para lista comprada | Risco de bloqueio, LGPD e contradiz o que o produto vende | — | — |

## 5. Campanha de 30 dias (1/12 a 31/12/2026; "lançamento" em 15/12 = tabela pública + plano Atendimento)
**Oferta real que já existe:** teste de 15 dias sem adesão, **válido até 31/12/2026** (está no site). Não criar desconto falso. Testes iniciados até 31/12 mantêm a adesão grátis.

| Data | Canal | O que sai |
|---|---|---|
| 01/12 (L−14) | Interno | Ligar para os 3 pagantes e os 2 em uso: "O que quase te fez desistir? Posso usar seu caso?" |
| 02/12 | Interno | Definir preço e planos (`/founder-pricing`) |
| 03/12 | Site | Página "WppManager para Imobiliárias" com vídeo de 60 s: boleto saindo do CdAdm no chat |
| 04/12 | Interno | Escrever as 3 garantias (histórico, API oficial no teste, treinamento) |
| 05/12 | Parceiros | Chamar 10 revendas e suporte de TI de Maringá e região para uma conversa |
| 08/12 | Base CdAdm | E-mail 1 para imobiliárias clientes: "Seu CdAdm agora manda boleto pelo WhatsApp" |
| 09/12 | Base CdAdm | Aviso dentro do CdAdm com o mesmo convite |
| 10/12 | Google | Subir campanhas de pesquisa com 3 grupos: imobiliária, vários atendentes, padaria e encomenda |
| 11/12 | Suporte | Quem atender cliente CdAdm oferece demonstração de 15 minutos |
| 12/12 | Site | Publicar caso 1 (se autorizado) com números reais |
| **15/12 (L)** | Todos | **Tabela pública no ar**, plano Atendimento, garantias escritas. E-mail 2 para a base inteira do CdAdm |
| 16/12 | Parceiros | Treinamento online de 1 hora com os parceiros interessados |
| 17/12 | LinkedIn/Instagram da CORDON | Vídeo: "O cliente pediu a 2ª via às 22h de domingo e recebeu" |
| 18/12 | Base CdAdm | Ligação para quem abriu o e-mail e não pediu teste |
| 19/12 | Site | Caso 2 ou bastidores: "Como a padaria da família recebe as encomendas" |
| 22/12 | Base CdAdm | Lembrete: "A adesão grátis do teste vale até 31/12" |
| 23/12 | Google | Revisar palavras: pausar as que não geram teste |
| 29/12 | Base CdAdm | Último lembrete da adesão grátis |
| 31/12 (L+16) | Interno | Fechar o mês: testes, conversões, custo por canal |

*Dezembro costuma ser lento em vendas para empresas. Se os testes vierem fracos, repetir a parte da base CdAdm na 2ª semana de janeiro, com uma nova data de oferta real.*

**Quando não houver novidade:** bastidores do desenvolvimento, uma função por semana em vídeo de 30 s, uma pergunta frequente respondida e um número real de uso (com autorização).

## 6. Dez ganchos (cada um responde a uma objeção ou a um motivo de compra)
1. (Anúncio Google) "WhatsApp para imobiliária com boleto e repasse do CdAdm no chat" (integração, motivo nº 1)
2. (Vídeo, 3 s) "Quem está atendendo esse cliente agora?" (dor do celular compartilhado)
3. (Anúncio) "Preço na página. Sem proposta, sem surpresa depois do teste." (objeção nº 1)
4. (Card) "Não quer robô? Desligue. Use só o painel com a equipe." (robô e IA)
5. (E-mail) "Seu histórico vem junto. Está escrito." (migração)
6. (Vídeo) "Sua equipe atende no primeiro dia: a gente treina junto." (aprender)
7. (Card) "Teste pela API oficial da Meta: seu número não corre risco." (bloqueio; **só se a garantia existir**)
8. (Vídeo) "O cliente pediu a 2ª via às 22h de domingo e recebeu sem ninguém do outro lado." (frase do próprio site)
9. (Card) "Software de Maringá desde 1993, com suporte de gente que atende." (empresa pequena)
10. (Vídeo padaria) "As encomendas da semana chegam com o PIX já pago." (prova própria: Panificadora Cordon)

## 7. Orçamento e números
- **Orçamento sugerido:** R$ 500 a R$ 1.000/mês em Google Pesquisa. Base CdAdm e parceiros custam tempo e comissão.
- **Quanto pode pagar por cliente:** ainda **não dá para calcular**: faltam a mensalidade, o custo por cliente e quanto tempo ele fica. *Exemplo ilustrativo, não um número real:* se a mensalidade for R$ 250, sobrarem 70% depois dos custos e o cliente ficar 12 meses, ele deixa cerca de R$ 2.100. Então não pague mais de **cerca de R$ 700** para conquistá-lo (um terço). Lembre que o parceiro já leva 20% no primeiro ano. → confirmar com `/founder-cfo`.
- **Três números por semana:**
  1. **Testes iniciados.** Menos de 2 por semana: o canal ou a mensagem não está funcionando.
  2. **Testes que viram cliente pagante.** Menos de 1 em cada 3: o teste está falhando (bot demora, equipe não usa, preço assusta).
  3. **Custo por teste no Google.** Acima de R$ 150: pausar as palavras caras e manter só "imobiliária" e "vários atendentes".

*Sem depoimentos inventados: só casos reais com autorização. As frases do painel são pesquisa, não depoimento. Parcerias pagas precisam ser identificadas como publicidade. Não é aconselhamento jurídico.*

**Próximo passo:** `/founder-pricing` (a tabela pública é o pré-requisito nº 1). Depois, `/founder-launch`.
