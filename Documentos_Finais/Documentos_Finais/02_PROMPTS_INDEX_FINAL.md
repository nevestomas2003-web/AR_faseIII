# PropSell — prompts para chegar ao index.html final

Sequência limpa dos pedidos que levaram à versão final do `index.html` (28/11/2026).
Usar por ordem, um prompt de cada vez, e confirmar o resultado antes de passar ao seguinte.
Os pedidos de prints, documentos e PowerPoint ficaram de fora, porque não mudam o `index.html`.

---

## 0. Contexto inicial

```
Lê o 00_LEIA-ME_HANDOFF.md e o 01_PROMPT_INICIAL.txt. O repositório é
https://github.com/nevestomas2003-web/PropSell (também tens o propsell-git.bundle).

Regras:
- Responde em português europeu.
- Não faças push nem deploy sem eu pedir. Não mexas no Netlify.
- Antes de construir algo que não esteja confirmado (contas profissionais, email), pergunta-me.

Sou o responsável pela experiência de utilização (UX). Vamos fazendo alterações ao
index.html e tu aplicas no código tudo o que eu pedir.
```

## 1. Correr a app localmente

```
Quero testar a app aqui, do princípio ao fim, sem gastar créditos do Netlify.
Corre-a localmente com a API real numa base de dados Postgres local e uma IA de teste
(ou a IA do próprio Claude num artefacto), para eu conseguir percorrer todas as páginas.
Não alteres o comportamento da app para isto: o backend de teste só existe no ambiente local.
```

## 2. Visual mais rico e interativo

```
A app está muito parada e com tons demasiado escuros. Quero mais riqueza visual e uma
navegação mais interativa.

Usa esta paleta:
- Fundo #0F1B2D
- Cartões #1E2F4A
- Acento (dourado) #C8A96A
- Texto #F4F1EA
- Secundário #8A8F98

É uma app para telemóvel: nada de efeitos ao passar o rato, só toques com o dedo.
Quero animações sofisticadas mas simples (transições entre ecrãs, efeito ao tocar nos
botões, barra de progresso, indicador animado nos separadores). O menu principal também
deve ficar mais bonito: logótipo dourado, ilustração, lista de anúncios com filtros e pesquisa.
```

## 3. Botão para o menu principal

```
Quando estamos a meio de uma proposta, a seta no canto superior não diz muito.
Põe também um botão claro para voltar ao menu principal (Início).
```

## 4. Cabeçalho curto e formal

```
Não quero o título inteiro do anúncio no cabeçalho. Quero algo específico do anúncio,
formal e sofisticado, mas curto: por exemplo «T3 · Anadia» com uma referência do tipo
«Ref. PS-AAMM-XXXX» por baixo.
```

## 5. Diálogos sem cortes

```
Algumas mensagens ficam cortadas no ecrã. Garante que os diálogos e avisos aparecem sempre
inteiros, mesmo em ecrãs baixos (com scroll dentro do diálogo se for preciso) e por cima
das notificações.
```

## 6. «Gostou da sugestão?»

```
Depois de gerar o texto, a pergunta «Gostou da sugestão?» deve ser compacta.
- Se o utilizador disser «Sim», não aparece a opção de regenerar com IA.
- Se disser «Não», abre uma página própria para dizer o que quer mudar (sugestões rápidas
  como «Tom mais formal», «Mais curto», «Destacar a localização», campo de instruções e
  escolha de alterar título e/ou descrição), em vez de ficar a ocupar espaço no ecrã.
```

## 7. Comparar versões noutra página

```
A comparação entre a versão atual e a nova versão do texto deve abrir numa página própria,
com as diferenças assinaladas, e botões «Manter a atual» e «Aceitar nova versão».
```

## 8. Guardar com pop-up

```
Ao carregar em «Guardar», em vez de mostrar sempre as opções no ecrã, abre um pop-up com:
- Exportar (se o anúncio estiver pronto) ou o que falta para poder exportar;
- Ir para o menu principal;
- Continuar a editar.
Os preços aparecem formatados (175 000 €).
```

## 9. Revisão contra o Lab 11 (requisitos, testes, PRD e riscos)

```
Revê toda a aplicação contra os ficheiros ISEC_Lab11_Cap4.docx (requisitos não funcionais),
ISEC_Lab11_Cap5-6.docx (anti-personas e riscos) e ISEC_Lab11_Cap7.docx (PRD).
Corrige na app tudo o que não esteja de acordo com esses documentos, em particular:

1. USA-04 / RF08: apagar um anúncio (ou todos) tem «Anular» durante 10 segundos.
   O anúncio sai logo da lista, mas só é apagado no servidor e no dispositivo depois
   dos 10 s. Os avisos dizem que os dados saem da conta e deste dispositivo.
2. DIS-02: quando a IA falha (extração ou geração), mostra três opções:
   «Tentar de novo», «Usar modo local» e «Escrever manualmente». Nada se perde.
   No modo manual, o texto não leva a etiqueta de conteúdo gerado por IA.
   Atualiza a verificação automática do CA13 para as três opções.
3. Princípio 3: se as fotografias ou as características mudarem depois de gerar o texto,
   mostra um aviso com o botão «Atualizar a proposta», que gera nova versão e abre a
   comparação.
4. QUA-03: limita a descrição a 900 caracteres nos portais e no Facebook e a 600 no
   Instagram, com a indicação «Descrição: N de LIMITE caracteres (encurtada; o original tem X)».
5. USA-01 / ACE-01: todas as áreas de toque com pelo menos 48 px; texto secundário com
   contraste de pelo menos 4,5:1. Muda o secundário para #A0A6AF e o placeholder para #8F96A0.
6. ESC-01 / PER-04: com 100 anúncios de 20 fotografias, abrir e gravar tem de ser rápido.
   Guarda as fotografias, decorações e áudio num store «media» separado do IndexedDB
   (versão 2), grava só o que mudou, carrega primeiro as capas e mostra a lista logo a
   partir da cache; o resto carrega em segundo plano.

No fim, corre todos os testes (lógica, API, browser e verificação automática da app)
e diz-me o que ficou por validar.
```

## 10. Ficheiro final

```
Faz-me o index.html final para enviar ao meu colega.
```

---

**Resultado esperado:** os 20 testes automáticos da app passam, tal como os testes de lógica (10), da API (13) e de browser (14 + 17).
Ficam por validar fora da app: sessões com utilizadores (TAR-05), tempos e SEG-07 com IA real (TAR-02, TAR-10), leitor de ecrã e zoom a 200% (TAR-03), desfocagem de rostos (PRI-02) e cifra da cópia local (SEG-05).
