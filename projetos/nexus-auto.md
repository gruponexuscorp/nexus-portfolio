# Nexus Auto

**Gestão para oficinas e centros automotivos.** [Ver na Google Play](https://play.google.com/store/apps/details?id=tech.gruponexus.autocenter)

## O problema

Sem registro da entrada do veículo, a oficina fica sem prova do estado em que ele chegou e perde o histórico do atendimento.

## O que o sistema faz

- Conduz a entrada por etapas: fotos, cliente, veículo, avarias, checklist e resumo
- Acompanha o atendimento até a entrega
- Gera relatórios em PDF com fotos
- Envia o relatório de entrada e a pesquisa de satisfação pelo WhatsApp
- Oferece painel de gestão e painel de TV para acompanhar o pátio

## Tecnologias

Flutter, Dart, Supabase, PostgreSQL, Edge Functions em TypeScript, HTML, CSS e JavaScript nos painéis.

## Decisões técnicas

- **Painel de gestão por API própria.** O navegador não consulta as tabelas diretamente.
- **Fotos tratadas antes do envio.** Reduz o consumo de dados sem perder a leitura das avarias.

---

Código-fonte privado. © Nexus Tech. Todos os direitos reservados. As telas usam dados fictícios ou de teste.

[← Voltar ao portfólio](../README.md)
