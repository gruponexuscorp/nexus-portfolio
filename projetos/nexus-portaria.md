# Nexus Portaria

**Controle de encomendas e contas em condomínios.** [Ver na Google Play](https://play.google.com/store/apps/details?id=tech.gruponexus.portaria)

![Registro de encomenda, leitura de conta de água e confirmação](../imagens/portaria-app.png)

## O problema

O porteiro anota encomendas em caderno, digita nomes à mão e avisa os moradores um por um.

## O que o app faz

- Lê a etiqueta pela câmera e preenche os dados
- Registra encomendas e contas de água e luz
- Avisa o morador pelo WhatsApp
- Confirma a retirada por QR Code, código ou busca pela casa
- Guarda o histórico de cada entrega

## Tecnologias

Flutter, Dart, Google ML Kit (leitura de texto no aparelho), Supabase, PostgreSQL, Edge Functions em TypeScript.

## Decisões técnicas

- **Quase nenhuma digitação.** A leitura da etiqueta é cruzada com o cadastro para sugerir a casa certa.
- **Isolamento por condomínio.** As regras de acesso ficam no banco (RLS), não só na tela.

---

Código-fonte privado. © Nexus Tech. Todos os direitos reservados. As telas usam dados fictícios ou de teste.

[← Voltar ao portfólio](../README.md)
