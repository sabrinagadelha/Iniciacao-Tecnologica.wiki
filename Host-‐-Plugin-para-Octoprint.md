Para realizar alguns testes com o Marlin já instalado na placa, assim como os motores e os endstops, foi preciso encontrar alguma forma de enviar GCode para o Marlin e bem como receber o seu retorno. Por meio do Cura, a comunicação é unilateral: podemos apenas enviar comandos, mas não acessar o retorno do dispositivo. Queríamos, por exemplo, verificar se os endstops estavam configurados da maneira correta. Para isso, podemos usar o comando M119, que retorna se os endstops em X, Y e Z estão abertos (open) ou se estão pressionados (TRIGGER). Buscando algum aplicativo que tivesse um terminal completo para isso, encontramos o Octoprint. Pressionando o endstop Y e mantendo os outros dois em aberto, recebemos o seguinte retorno:


![Untitled](https://github.com/sabrinagadelha/Iniciacao-Tecnologica/assets/103157282/59cc2aba-b966-467a-93be-2db7d438d27e)


Usando um pouco o aplicativo, foi possível perceber que possuia uma interface mais adequada para o nosso projeto e então decidimos dar uma olhada na documentação e conferir se era mais fácil esccrever um plugin para o Octoprint em comparação ao Cura. Assim, conseguimos encontrar uma explicação mais detalhada acerca dessa funcionalidade. 

