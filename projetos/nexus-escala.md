# Nexus Escala

**Geração, conferência e aprovação de escalas de trabalho.**

> Em desenvolvimento. Funciona em ambiente de testes e ainda não foi implantado.

![Escala 12x36 gerada, com 100% de cobertura](../imagens/escala-grade.png)

## O problema

Escala feita em planilha esconde furos. O posto descoberto só aparece quando alguém falta à rendição.

## O que o sistema faz

- Gera escalas 5x2, 6x1, 12x36, personalizadas e de folguista
- Mostra cada trecho descoberto, minuto a minuto
- Sugere quem pode cobrir e explica o motivo
- Conduz a escala por validação, aprovação e publicação
- Exporta em PDF, XLSX e CSV

![Lacuna de 12 horas e sugestão de quem pode cobrir](../imagens/escala-cobertura.png)

## Tecnologias

Next.js, React e TypeScript; Supabase e PostgreSQL no banco; testes com Vitest e Playwright.

## Decisões técnicas

- **Cálculo por regras, não por IA.** Os mesmos dados sempre geram a mesma escala, e o resultado pode ser conferido.
- **Versão publicada não muda.** Uma correção cria nova versão, com histórico de quem alterou.
- **Nada de regra trabalhista presumida.** Sem regra cadastrada, o sistema avisa em vez de supor um valor.

---

Código-fonte privado. © Nexus Tech. Todos os direitos reservados. As telas usam dados fictícios ou de teste.

[← Voltar ao portfólio](../README.md)
