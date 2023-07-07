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
Precisamos então colocar os pinos onde serão conectados os endstops. Olhando em Marlin->src->pins->linux, encontramos o arquivo pins_RAMPS_LINUX.h, one podemos acessar o número dos pinos:
```C
//
// Limit Switches
//
#define X_MIN_PIN                              3
#ifndef X_MAX_PIN
  #define X_MAX_PIN                            2
#endif
#define Y_MIN_PIN                             14
#define Y_MAX_PIN                             15
#define Z_MIN_PIN                             18
#define Z_MAX_PIN                             19
```
Conhecendo esses valores, devemos completar a seguinte linha de código como mostrado
```C
#define USE_XMIN_PLUG 3
#define USE_YMIN_PLUG 14
#define USE_ZMIN_PLUG 18
```
Como nossos endstops já vem com seus próprios resistores pull-up, precisamos desabilitar a atuação dos resistores do arduino. É preciso comentar a constante `ENDSTOPPULLUPS` e mudar as seguintes constantes para `true`:
```C
#define X_MIN_ENDSTOP_INVERTING true  
#define Y_MIN_ENDSTOP_INVERTING true 
#define Z_MIN_ENDSTOP_INVERTING true
```
Isso significa que o marlin vai ler o botão como pressionado quando seu valor estiver em 0.
Agora precisamos ajustar as configurações dos nossos motores. Aqui precisaremos medir a quantidade de passos que o mototr precisa dar para andar um milímetro.
## Configuration_adv.h
Aqui podemos ajustar os microsteps, que é quando a placa é capaz de enviar menos corrente para o motor de forma a fazer com que ele gire menos do que o usual, provocando uma melhor resolução para o movimento.