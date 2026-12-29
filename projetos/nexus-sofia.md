# Nexus Sofía

**Atendente virtual para WhatsApp que conversa em 6 idiomas:** português, espanhol, inglês, francês, italiano e alemão.

> Em homologação. O primeiro uso é no setor de traslados e turismo.

![Lista de atendimentos e detalhe de uma conversa, com dados fictícios](../imagens/sofia-conversa.png)

## O problema

Empresas de turismo recebem mensagens em vários idiomas, com o pedido espalhado em muitas mensagens. A equipe perde tempo juntando origem, destino, data e passageiros.

## O que a Sofía faz

- Identifica o idioma do cliente e responde nele
- Reúne os dados do pedido ao longo da conversa e aceita correções
- Pede confirmação do resumo antes de seguir
- Passa preço, disponibilidade e fechamento para uma pessoa
- Inclui painel para conversas, clientes e relatórios

![Painel de demonstração da Sofía, com dados fictícios](../imagens/sofia-painel.png)

## Tecnologias

JavaScript (Node.js), Cloudflare Workers, PostgreSQL, modelo de linguagem via Groq, integração com WhatsApp.

## Decisões técnicas

- **A IA interpreta, o código decide.** O modelo extrai os dados; as respostas seguem modelos definidos e validados.
- **Sem promessa automática.** A IA não define preço nem confirma reserva.
- **Envio incerto não se repete sozinho.** Se a rede falha no meio, o caso vai para revisão, para o cliente não receber mensagem duplicada.

---

Código-fonte privado. © Nexus Tech. Todos os direitos reservados. As telas usam dados fictícios ou de teste.

[← Voltar ao portfólio](../README.md)
