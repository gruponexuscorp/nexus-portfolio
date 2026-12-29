# Nexus Ponto

**Controle de jornada pelo celular, com painel web para o RH.** [Testar a demonstração](https://gruponexuscorp.github.io/nexus-portfolio/#ponto)

Software registrado no INPI sob o número BR512026010193-0. Desenvolvido com base nos requisitos da Portaria MTP nº 671/2021 para o modelo REP-P.

![Telas de entrada, registro e espelho de ponto](../imagens/ponto-app.png)

## O problema

O funcionário bate o ponto sem sinal, a marcação não chega ao servidor e o RH precisa corrigir a folha à mão.

## O que o sistema faz

- Registra entrada, intervalo e saída, inclusive sem internet
- Sincroniza depois sem duplicar a marcação
- Mostra o espelho de ponto ao funcionário
- Recebe pedidos de acerto, com análise do gestor
- Gera os arquivos AFD e AEJ e os comprovantes
- Reúne cadastros, escalas, banco de horas e fechamento no painel web

![Demonstração da sincronização offline, com dados fictícios](../imagens/ponto-demo.png)

## Tecnologias

Flutter e Dart no app e no painel web, Supabase, PostgreSQL, Edge Functions em TypeScript.

## Decisões técnicas

- **Marcação imutável.** O registro original nunca é alterado; correções ficam em uma trilha separada.
- **Reenvio seguro.** Cada marcação tem um identificador próprio, então repetir o envio devolve o mesmo resultado. Há um [exemplo simplificado em JavaScript](../sincronizacao-de-ponto.mjs).
- **Numeração e hash no servidor.** O app não gera o número sequencial nem a cadeia de integridade.

---

Código-fonte privado. © Nexus Tech. Todos os direitos reservados. As telas usam dados fictícios ou de teste.

[← Voltar ao portfólio](../README.md)
