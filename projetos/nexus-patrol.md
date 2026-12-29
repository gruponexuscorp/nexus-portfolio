# Nexus Patrol

**Gestão de rondas e segurança patrimonial.** [Ver na Google Play](https://play.google.com/store/apps/details?id=tech.gruponexus.nexus) · [Testar a demonstração](https://gruponexuscorp.github.io/nexus-portfolio/#patrol)

![Entrada do app, área de supervisão e painel de ocorrências](../imagens/patrol-app.png)

## O problema

Ronda anotada em papel não prova que o vigilante passou pelo local, e a supervisão só descobre a falha depois.

## O que o app faz

- Registra cada ponto da ronda por QR Code e GPS
- Recebe ocorrências com foto e vídeo
- Grava o percurso da jornada e mostra a rota no mapa
- Continua funcionando sem internet e sincroniza depois
- Identifica localização simulada e mantém o registro original para conferência
- Reúne postos, rotas, pendências e ocorrências na área de supervisão
- Gera relatórios em PDF

![Demonstração do percurso de uma ronda, com dados fictícios](../imagens/patrol-demo.png)

## Tecnologias

Flutter, Dart, SQLite criptografado (SQLCipher), Supabase, PostgreSQL, Edge Functions em TypeScript, mapas com flutter_map.

## Decisões técnicas

- **Banco local primeiro.** O registro é salvo no aparelho antes do envio, porque há postos sem sinal.
- **Suspeita não apaga dado.** Pontos com GPS simulado saem da rota válida, mas a evidência fica guardada.

---

Código-fonte privado. © Nexus Tech. Todos os direitos reservados. A empresa cliente não é identificada nas telas, e a demonstração do percurso usa dados fictícios.

[← Voltar ao portfólio](../README.md)
