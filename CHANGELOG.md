# Histórico de alterações

Registro das mudanças no Performance Hub 360. Mudanças só de dados (escalas, cadastros) aparecem aqui sem nomes de pessoas; o código fica em `src/`.

## 29/12/2026

- **Calendários:** a semana volta a começar no domingo na Visão Operacional, no Controle de Logados, na Aderência, no mapa de férias e nos seletores de data. A Minha Escala e a escolha de dias nas trocas continuam de segunda a domingo a partir de janeiro de 2027, porque seguem a regra da mesma semana.

## 28/12/2026

- **Correção (Minha Escala):** os dias do mês vizinho que aparecem no calendário passam a mostrar o horário real daquele dia. Antes usavam o horário do cadastro, e o mesmo dia podia aparecer diferente conforme o mês filtrado. O prazo de 72 horas da troca segue a mesma regra.
- **Correção (Seletor de data):** os dias ficam alinhados com o cabeçalho da semana em todos os meses, e o fim de semana aparece em cinza no lugar certo quando a semana começa na segunda. Na Aderência, o seletor também passa a começar na segunda a partir de janeiro de 2027.
- **Dados:** horário do cadastro igualado ao mais comum da escala de janeiro para quem estava diferente, vazio ou inválido.

## 27/12/2026

- **Visual (Aderência por dia):** a linha da meta passa a usar a mesma escala das barras e não cobre mais os números; o mês inteiro cabe na largura, sem rolagem.
- **Correção (Headcount):** o squad do cadastro interno passa a ser atualizado pela planilha do Headcount, junto com o cargo. Antes ficava parado na carga inicial e aparecia errado no Controle de Logados.

## 25/12/2026

- **Dados:** correção do horário de almoço de uma pessoa da gestão.

## 24/12/2026

- **Dados:** troca de dias de um agente na virada do ano, com uma semana gravada como exceção.

## 23/12/2026

- **Regra (Solicitações):** a Troca Casada passa a exigir a mesma carga horária entre as duas pessoas. Quem atua no 0800 só troca com quem também atua no 0800; Chat e Assíncrono trocam entre si. O bloqueio vale na prévia, na criação e na aprovação do pedido, e a tela explica o motivo.
- **Correção (Trocas e Solicitações):** a conferência de "mesma semana" passa a seguir a regra central, de segunda a domingo a partir de 04/01/2027, com o calendário e os textos ajustados.
- **Dados:** ajuste das escalas da gestão de dezembro (a partir de 24/12) e de janeiro. Trocas já existentes no painel foram preservadas e duas semanas fora da regra 5x2 foram gravadas como exceção autorizada. Avisos enviados por e-mail (modelo HTML do painel) e notificação; Histórico sem comentário.
- **Dados:** segundo ajuste das escalas da gestão em 24/12 e 31/12 (três pessoas), com uma semana gravada como exceção.
- **Dados:** ajuste do dia na escala de dois agentes após uma troca casada, devolvendo a cada um a carga horária e a atuação de origem, com as pausas programadas recalculadas.
- **Dados:** versão final da escala da gestão de dezembro (a partir de 24/12) e de janeiro, com 9 pessoas avisadas e três semanas gravadas como exceção. Substitui o segundo ajuste do mesmo dia.
- **Dados:** ajuste de 24/12 e 31/12 de três pessoas da gestão refeito sobre a versão final.
- **Dados:** ajustes de 24/12, 25/12 e 31/12 de uma pessoa da gestão.
- **Projeto:** o repositório passa a se chamar Performance Hub 360 (antes Painel de Escalas).
