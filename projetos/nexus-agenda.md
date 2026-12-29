# Nexus Agenda

**Agendamento online com a marca de cada negócio.** [Conhecer o produto](https://agenda.gruponexus.tech)

![Página do Nexus Agenda, com ilustração de dados fictícios](../imagens/agenda-site.png)

## O problema

O profissional perde horário por falta de cliente e por mensagem que ficou sem resposta.

## O que o sistema faz

- Dá a cada cliente uma página própria, com sua identidade visual
- Mostra só os horários realmente livres
- Permite consultar, remarcar e cancelar
- Envia confirmação e lembretes pelo WhatsApp: 3 dias antes, 1 dia antes e no dia
- Pode ser instalado no celular como aplicativo web (PWA)

![Etapas do agendamento](../imagens/agenda-fluxo.png)

## Tecnologias

HTML, CSS e JavaScript, Supabase, PostgreSQL, Edge Functions em TypeScript, tarefas agendadas com pg_cron.

## Decisões técnicas

- **Reserva com trava no banco.** Duas pessoas não conseguem ocupar o mesmo horário.
- **Um modelo, vários clientes.** Cada agenda é gerada a partir do mesmo modelo, com dados isolados.

---

Código-fonte privado. © Nexus Tech. Todos os direitos reservados. As telas usam dados fictícios ou de teste.

[← Voltar ao portfólio](../README.md)
