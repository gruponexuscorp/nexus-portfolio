# Nexus Frota

**Retirada, devolução e acompanhamento de veículos da empresa.**

![Painel do gestor com a situação da frota](../imagens/frota-painel.png)

## O problema

Com formulário avulso, a empresa não sabe com quem está cada carro, e a quilometragem e as avarias se perdem.

## O que o sistema faz

- Registra retirada e devolução com quilometragem, combustível e foto do odômetro
- Aplica checklist de 8 itens na devolução
- Bloqueia o veículo quando há reparo urgente
- Controla abastecimento, pedágio e estacionamento com comprovante
- Mostra ao gestor o mapa ao vivo, as viagens e os relatórios de custo

<img src="../imagens/frota-app.png" alt="App do colaborador com um veículo em uso" width="260">

![Relatório mensal de uso e despesas](../imagens/frota-relatorios.png)

## Tecnologias

React Native, Expo e TypeScript no app; React, Vite e Leaflet no painel; Supabase e PostgreSQL no backend.

## Decisões técnicas

- **Regras no banco.** Um veículo só pode ter uma viagem em andamento, e a quilometragem não pode diminuir.
- **Horário do servidor.** O colaborador não digita a hora de saída nem a de chegada.

---

Código-fonte privado. © Nexus Tech. Todos os direitos reservados. As telas usam dados fictícios ou de teste.

[← Voltar ao portfólio](../README.md)
