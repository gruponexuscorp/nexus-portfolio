# Nexus Auto

**Gestão para oficinas e centros automotivos.** [Ver na Google Play](https://play.google.com/store/apps/details?id=tech.gruponexus.autocenter)

![Painel de TV com os veículos separados por etapa](../imagens/auto-painel-tv.png)

## O problema

Sem registro da entrada do veículo, a oficina fica sem prova do estado em que ele chegou e perde o histórico do atendimento.

## O que o sistema faz

- Conduz a entrada por etapas: fotos, cliente, veículo, avarias, checklist e resumo
- Acompanha o atendimento até a entrega
- Gera relatórios em PDF com fotos
- Envia o relatório de entrada e a pesquisa de satisfação pelo WhatsApp
- Oferece painel de gestão e painel de TV para acompanhar o pátio

![Tela inicial do aplicativo e lista de veículos recentes](../imagens/auto-app.png)

![Painel de gestão com os indicadores do pátio](../imagens/auto-gestao.png)

![Fotos registradas na entrada de um veículo](../imagens/auto-fotos.png)

## Tecnologias

Flutter, Dart, Supabase, PostgreSQL, Edge Functions em TypeScript, HTML, CSS e JavaScript nos painéis.

## Decisões técnicas

- **Painel de gestão por API própria.** O navegador não consulta as tabelas diretamente.
- **Fotos tratadas antes do envio.** Reduz o consumo de dados sem perder a leitura das avarias.

---

Código-fonte privado. © Nexus Tech. Todos os direitos reservados. Nas telas, nomes, placas e a marca da oficina foram substituídos.

[← Voltar ao portfólio](../README.md)
