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
Agora precisamos ajustar as configurações dos nossos motores. Aqui precisaremos medir a quantidade de passos que o mototr precisa dar para andar um milímetro. O motor de passo que utilizamos precisa de 2048 passos para completar uma volta. Agora vamos precisar medir quantos milímetros o posicionador anda com uma volta completa. Cada posicionador possui marcações em dois lugares diferentes. A parte que fica parada possui uma marcação de 0 a 10 que tem um comprimento total de (25,6±0,5) mm. A parte que gira possui uma marcação de 0 a 24, cujo tracinho coincide com os tracinhos da outra marcação.

 
<img src= "https://github.com/sabrinagadelha/Iniciacao-Tecnologica/assets/103157282/043c2bc8-882e-447e-aae3-c51760b21ace" width="500">

Assim, vamos verificar quantas voltas são necessárias para andar toda a parte marcada da peça que fica parada. Começando a contagem, foi possível perceber que cada volta fazia com que a parte móvel se locomovesse através de um quarto da divisão principal da parte que não se move. Para confirmar essa suposição, foi preciso verificar quantas voltas são necessárias para andar a parte fixa inteira. Contando com cuidado e anotando as voltas, para não perder a conta, marquei 40. Agora a teoria está confirmada! Lembrando que as divisões principais são 10 e cada uma delas está dividida em 4 partes, o que dá um total de 40 divisões.

<img src= "https://github.com/sabrinagadelha/Iniciacao-Tecnologica/assets/103157282/53ee9711-192e-44c0-b923-0e2d94c266a4" width="250"> <img src= "https://github.com/sabrinagadelha/Iniciacao-Tecnologica/assets/103157282/b0ef1030-a4b8-43fb-9349-cc1e25bc178c" width="301"> <img src= "https://github.com/sabrinagadelha/Iniciacao-Tecnologica/assets/103157282/efdad081-8630-48cc-b210-a5d9355221c3" width="246"> <img src= "https://github.com/sabrinagadelha/Iniciacao-Tecnologica/assets/103157282/9b267538-d9e6-4b32-831c-2981b641a53f" width="246">


Olhando para a sequência de imagens, fica mais fácil notar que toda vez que a parte que se move marca 20, a parte que fica fixa se desloca em uma divisão. Sabendo que 40 voltas andam 25,6 mm, cada volta, que equivale a 2048 passos, anda 0,64 mm e, portanto, para que o posicionador ande um milímetro, ele precisa dar 2048/0,64 = 3200 voltas. Esse é o valor que devemos colocar no firmware. Assim, devemos alterar a seguinte linha:
```
#define DEFAULT_AXIS_STEPS_PER_UNIT   { 3200, 3200, 400, 500 }
```
O terceiro e o quarto valor não têm importância porque dizem respeito ao eixo z e ao extrusor, que não vamos utilizar. Em seguida, precisamos ajustar os valores de velocidade máxima, em mm/s. As velocidades foram testadas usando um programa bem mais simples, em um arduino Uno. Nesse programa, utilizamos a biblioteca Stepper que possui uma função específica para ajustar a velocidade. A velocidade é fornecida em rotações do motor por minuto, mas precisamos dessa informação em mm/s para colocar no Marlin. Para que o eixo complete uma volta, é preciso que o motor gire 32 vezes. Assim, a velocidade colocada no arduino em RPM, que vamos chamar de Va, pode ser escrita em mm/s, que vamos chamar de Vm, seguindo: Vm = Va/[(quantidade de rotações do motor para uma volta do eixo)*(1 minuto em segundos)]*(distância percorrida com uma volta em mm) = (Va/(32*60))*0,64. Após os testes, concluímos que a velocidade máxima que se mantém estável é de 300 RPM. Trocando Va na fórmula por 300, chegamos em uma velocidade de 0,1 mm/s. Para confirmar essa velocidade, vamos realizar um experimento! Como ainda não temos a peça que mantém o motor fixo, para que ele transfira o torque para o parafuso em vez de girar a si próprio, vamos testar segurando o motor com as mãos.
Conhcendo a velocidade máxima, devamos agora mudar a seguinte linha de código
```
#define DEFAULT_MAX_FEEDRATE          { 0.1, 0.1, 5, 25 }
```
Novamente, o terceiro e o quarto valor não importam. Continuando, precisamos indicar uma aceleração máxima para os motores. Essa etapa é experimental, assim como a determinação da velocidade máxima. No entando, não será possível realizar o experimento antes que o marlin esteja completamente configurado e funcionando. Assim, vamos deixá-la em 1 mm/s^2 e testar essa etapa em breve.
```
#define DEFAULT_MAX_ACCELERATION      { 1, 1, 100, 10000 }
```
Mais uma vez os dois últimos valores não têm importância. Agora precisamos indicar qual a aceleração que o marlin deve fornecer aos motores para cada situação. Aqui, vamos pedir que ele use a máxima
```
#define DEFAULT_ACCELERATION          1    
#define DEFAULT_RETRACT_ACCELERATION  1    
#define DEFAULT_TRAVEL_ACCELERATION   1
```
A primeira e a terceira linha se referam a movimentos em X e em Y, já a segunda linha se refere a movimentos o extrusor apenas, então ela não nos importa. SOBRE O JERK: ???????????????
Mais abaixo, podemos selecionar a opção de desabilitar o motor do eixo z e do extrusor, apenas trocando para `true` o valor de `DISABLE_Z` e `DISABLE_E` 
```
#define DISABLE_X false
#define DISABLE_Y false
#define DISABLE_Z true


#define DISABLE_E true
```
Ainda vamos realizar os testes relacionados à direção do movimento dos motores. Quando chegarmos a alguma conclusão, vamos ajustar as configurações de "motor direction", ajustando a seguinte linha
```
#define INVERT_X_DIR false
#define INVERT_Y_DIR true
```
Agora vamos ajustar as configurações de homing. Como colocamos os endstops na posição que é considerada a mínima tanto em X quanto em Y, para encontrá-la, o motor deve sempre andar no sentido negativo da posição, buscando minimizá-la. Assim, a seguinte linha de código fica
```
#define X_HOME_DIR -1
#define Y_HOME_DIR -1
```
A seguir, devemos especificar o tamanho da nossa faixa de movimento
```
#define X_BED_SIZE 25.6
#define Y_BED_SIZE 25.6
```
25.6 mm é o tanto que a base pode se mexer em cada direção. Além disso, é preciso manter as especificações dos limites do movimento 
```
#define X_MIN_POS 0
#define Y_MIN_POS 0
#define Z_MIN_POS 0
#define X_MAX_POS X_BED_SIZE
#define Y_MAX_POS Y_BED_SIZE
#define Z_MAX_POS 0
```
Continuando, precisamos definir a velocidade de homing, que deve ser a velocidade máxima. Assim, 
```
#define HOMING_FEEDRATE_MM_M { (0.1*60), (0.1*60), (4*60) }
```
A velocidade é dada em mm/min, por isso está multiplicada por 60. O terceiro valor diz respeito ao movmento em z. 
Em geral, o marlin possibilita que várias das configurações sejam trocadas temporariamente por meio do contato com um host. Essa conversa entre a placa e o host é dada por meio de gcode, porém, as informações são guardadas na memória volátil e, portanto, se perdem assim que a placa é desligada. Para tornar mais fácil a atualização de valores, existe a possibilidade de ativar a a escritura de informações para a EEPROM própria da placa diretamente pelo host. Essa opção não será usada por ora, mas é interessante pontuar essa possibilidade.
Vamo agora para as configurações da tela LCD. Primeiramente, vamos selecionar a língua portuguesa para o controlador LCD:
```
#define LCD_LANGUAGE pt_br
```
Agora precisamos indicar qual o tipo de tela que possuimos. Nós temos uma tela de 20x4 caracteres, então precisamos descomentar a seguinte linha
```
#define REPRAP_DISCOUNT_SMART_CONTROLLER
```
 
## Configuration_adv.h
Aqui podemos ajustar os microsteps, que é quando a placa é capaz de enviar menos corrente para o motor de forma a fazer com que ele gire menos do que o usual, provocando uma melhor resolução para o movimento.