### Participantes do Grupo

| Nome                         | TIA      |
| ---------------------------- | -------- |
| Gabriel Vicentin Negro       | 32137095 |
| Guilherme Oliveira Pereira   | 32165366 |
| Luiz Gabriel Profirio Mendes | 42082293 |

---

## Diagrama de Classe: 
![Diagrama de Classe](https://github.com/oguip/eng-software/assets/26818066/be3b4203-34c3-413b-a0e3-7df4e2e3077f)

---

## Especificação de Caso de Uso:  
**Caso de uso:** Planejar viagem para a reunião agendada 1 hora mais cedo do horário normal de entrada no trabalho.

| Atores  |
| ------- |
| Usuário |

### Pré-condições
- _O usuário deve ter uma reunião agendada 1 hora mais cedo do que seu horário normal de entrada no trabalho._
- _O usuário deve ter escolhido um meio de transporte._
- _O usuário deve ter selecionado um serviço de mobilidade urbana._

---

## Fluxo Principal
| Usuário | Software |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| 1. O usuário inicia o software e seleciona a opção para planejar uma viagem para um compromisso.                                                   |                                                                                                                                    |
|                                                                                                                                                    | 2. O software exibe a lista de compromissos cadastrados no calendário do usuário.                                                  |
| 3. O usuário escolhe a reunião agendada 1 hora mais cedo do que seu horário normal de entrada no trabalho para a qual deseja planejar uma viagem.  |                                                                                                                                    |
|                                                                                                                                                    | 4. O software solicita que o usuário selecione o meio de transporte desejado.                                                      |
| 5. O usuário seleciona o meio de transporte desejado (por exemplo, carro, transporte público, bicicleta etc.).                                     |                                                                                                                                    |
|                                                                                                                                                    | 6. O software solicita que o usuário escolha um serviço de mobilidade urbana (por exemplo, Waze, Moovit etc.).                     |
| 7. O usuário seleciona o serviço de mobilidade urbana.                                                                                             |                                                                                                                                    |
|                                                                                                                                                    | 8. O software calcula a rota e estima o tempo necessário para chegar à reunião usando o serviço de mobilidade urbana selecionado.  |
|                                                                                                                                                    | 9. O software calcula o horário de saída com base no tempo estimado de viagem e no horário da reunião.                             |
|                                                                                                                                                    | 10. O software configura o despertador (se necessário) para avisar o usuário sobre o horário de saída.                             |
|                                                                                                                                                    | 11. O software informa ao usuário o horário de saída e a rota para a reunião.                                                      |
| 12. O usuário confirma as informações e finaliza o planejamento da viagem.                                                                         |                                                                                                                                    |   

---

### Pós-condições
- _A viagem para a reunião foi planejada._
- _O horário de saída foi calculado e informado ao usuário._
- _O despertador foi configurado (se necessário) para alertar o usuário sobre o horário de saída._

---

## Diagrama de Sequência:

![Diagrama de Sequência](https://github.com/oguip/eng-software/assets/83314109/d2fef3d0-560e-42ed-b8b1-ccd49b530647)
