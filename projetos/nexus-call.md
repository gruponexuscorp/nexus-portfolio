# Nexus Call

**Bloqueador de chamadas para Android. Seu telefone toca para quem importa.**

> Em desenvolvimento. Ainda falta a validação em aparelhos físicos.

![Boas-vindas, tela inicial e modos de proteção](../imagens/call-app.png)

## O problema

Listas de spam só bloqueiam números já conhecidos. O Nexus Call faz o contrário: só toca quem foi autorizado.

## O que o app faz

- Oferece modos de proteção, de "somente contatos" a "silêncio total"
- Agenda regras por dia e horário
- Libera desconhecidos por um tempo quando você espera uma ligação
- Mantém histórico e listas de autorização e bloqueio

## Tecnologias

Kotlin e Jetpack Compose, com banco de dados local.

## Decisões técnicas

- **Funciona sem internet.** O app não pede permissão de rede; tudo fica no aparelho.
- **Sem promessa falsa.** As estatísticas mostram só o que foi observado, sem percentual de eficácia.

---

Código-fonte privado. © Nexus Tech. Todos os direitos reservados. As telas usam dados fictícios ou de teste.

[← Voltar ao portfólio](../README.md)
