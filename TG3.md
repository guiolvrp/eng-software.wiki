- Diagrama de Classe :   

![image](https://github.com/oguip/eng-software/assets/26818066/be3b4203-34c3-413b-a0e3-7df4e2e3077f)

- Especificação de caso de uso:  
  Caso de uso: Planejar viagem para a reunião agendada 1 hora mais cedo do horário normal de entrada no trabalho

  Atores: Usuário

  Pré-condições:
  
  O usuário deve ter uma reunião agendada 1 hora mais cedo do que seu horário normal de entrada no trabalho.  
  O usuário deve ter escolhido um meio de transporte.  
  O usuário deve ter selecionado um serviço de mobilidade urbana.  

  ---

  Fluxo principal:  

  O usuário inicia o aplicativo e seleciona a opção para planejar uma viagem para um compromisso.  
  O aplicativo exibe a lista de compromissos cadastrados no calendário do usuário.  
  O usuário escolhe a reunião agendada 1 hora mais cedo do que seu horário normal de entrada no trabalho para a qual deseja planejar uma viagem.  
  O aplicativo solicita que o usuário selecione o meio de transporte desejado.  
  O usuário seleciona o meio de transporte desejado (por exemplo, carro, transporte público, bicicleta etc.).  
  O aplicativo solicita que o usuário escolha um serviço de mobilidade urbana (por exemplo, Waze, Moovit etc.).  
  O usuário seleciona o serviço de mobilidade urbana.  
  O aplicativo calcula a rota e estima o tempo necessário para chegar à reunião usando o serviço de mobilidade urbana selecionado.  
  O aplicativo calcula o horário de saída com base no tempo estimado de viagem e no horário da reunião. 
  O  aplicativo configura o despertador (se necessário) para avisar o usuário sobre o horário de saída. 
  O aplicativo informa ao usuário o horário de saída e a rota para a reunião. 
  O usuário confirma as informações e finaliza o planejamento da viagem.    

  ---

  Pós-condições: 

  A viagem para a reunião foi planejada.  
  O horário de saída foi calculado e informado ao usuário.  
  O despertador foi configurado (se necessário) para alertar o usuário sobre o horário de saída.  

- Diagrama de sequência:

![image](https://github.com/oguip/eng-software/assets/83314109/d2fef3d0-560e-42ed-b8b1-ccd49b530647)
