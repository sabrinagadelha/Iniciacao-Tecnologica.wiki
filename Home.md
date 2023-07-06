# Marlin
Com o arquivo do marlin baixado no computador, precisamos configurá-lo para as nossas necessidades. A primeira coisa a se fazer é ajustar o código para o nosso hardware principal: o arduino e a shield. No arquivo platformio.ini, precisamos definir default_envs como mega2560, que é o modelo de arduino que estamos usando. Agora podemos partir para as configurações que vão ser feitas no arquivo Configuration.h.
## Configuration.h
Na definição da nossa placa, em MOTHERBOARD, devemos completar com o nome da nossa shield, que é a ramps 1.4:
```C
#ifndef MOTHERBOARD
  #define MOTHERBOARD BOARD_RAMPS_14_EFB
#endif
```
Agora o código é capaz de atribuir os comandos às portas correspondentes. Não vamos precisar mexer nas configurações de baudrate por enquanto. Essa parte está relacionada com a velocidade da comunicação serial com o host e vamos usar a frequência recomendada (250000). Caso haja necessidade, como algum bug no funcionamento do projeto, podemos alterar o valor. O próximo passo é declarar os drivers dos nossos motores. Nós estamos usando o driver A4988, então ficamos com:
```C
#define X_DRIVER_TYPE  A4988
#define Y_DRIVER_TYPE  A4988
```