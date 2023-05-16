-
![image](https://github.com/oguip/eng-software/assets/26818066/be3b4203-34c3-413b-a0e3-7df4e2e3077f)


Caso de uso: Agendar reunião 1 hora mais cedo do horário normal de entrada no trabalho

Atores: Usuário

Pré-condições:

O usuário deve ter seu horário normal de entrada no trabalho cadastrado no aplicativo.
O aplicativo deve estar sincronizado com o calendário do usuário.
Fluxo principal:

O usuário inicia o aplicativo e seleciona a opção para agendar uma reunião.
O aplicativo exibe uma tela para o usuário inserir as informações da reunião, como título, data, local e duração.
O usuário insere as informações da reunião e seleciona a opção para agendá-la 1 hora mais cedo do que seu horário normal de entrada no trabalho.
O aplicativo verifica o horário normal de entrada no trabalho do usuário e subtrai uma hora.
O aplicativo verifica se o horário proposto para a reunião está livre no calendário do usuário.
Se o horário estiver livre, o aplicativo agenda a reunião no calendário do usuário e informa que a reunião foi agendada com sucesso.
Se o horário não estiver livre, o aplicativo informa ao usuário que há um conflito de horário e solicita que escolha um horário alternativo ou resolva o conflito no calendário.
O usuário escolhe um horário alternativo ou resolve o conflito no calendário e confirma o agendamento da reunião.
O aplicativo agenda a reunião no calendário do usuário e informa que a reunião foi agendada com sucesso.
Fluxos alternativos:

Fluxo alternativo 1 - Usuário deseja configurar um alerta:

Após agendar a reunião no Fluxo Principal, o usuário seleciona a opção para configurar um alerta para a reunião.
O aplicativo exibe uma tela para o usuário escolher o tipo de alerta (por exemplo, notificação, despertador) e a antecedência do alerta (por exemplo, 15 minutos, 30 minutos, 1 hora etc.).
O usuário configura o alerta conforme desejado e confirma.
O aplicativo configura o alerta e informa ao usuário que o alerta foi configurado com sucesso.
Fluxo alternativo 2 - Usuário deseja planejar a viagem para a reunião:

Após agendar a reunião no Fluxo Principal, o usuário seleciona a opção para planejar uma viagem para a reunião.
O aplicativo inicia o caso de uso "Planejar viagem para compromisso" descrito na resposta anterior.
Pós-condições:

A reunião está agendada no calendário do usuário.
Um alerta foi configurado, caso o usuário tenha optado por configurar um alerta.
A viagem para a reunião foi planejada, caso o usuário tenha optado por planejar a viagem.
