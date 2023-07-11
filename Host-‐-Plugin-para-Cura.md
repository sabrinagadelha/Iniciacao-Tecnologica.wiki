Vamos começar com o básico! Seguindo as instruções contidas em: https://github.com/Ultimaker/Uranium/wiki/Creating-plugins. O primeiro passo é a instalação de todos os softwares necessários.
## Instalação
Precisamos do [Ultimaker Cura](https://ultimaker.com/software/ultimaker-cura/#links), a plataforma que usaremos como host para controlar a placa. Além disso, vamos precisar do [Ultimaker Uranium](https://github.com/Ultimaker/Uranium), cuja instalação está explicada no seguinte [tutorial](https://github.com/Ultimaker/Uranium/wiki/Building-And-Developing#). 
## O básico
Um plugin é uma pasta única dentro do diretório de plugins de um aplicativo. Ele deve conter um arquivo do tipo `__init__.py`, que por sua vez deve conter duas funções: `getMetaData()` e `register(app)`.