Vamos começar com o básico! Seguindo as instruções contidas em: https://github.com/Ultimaker/Uranium/wiki/Creating-plugins. O primeiro passo é a instalação de todos os softwares necessários.
## Instalação
Precisamos do [Ultimaker Cura](https://ultimaker.com/software/ultimaker-cura/#links), a plataforma que usaremos como host para controlar a placa. Além disso, vamos precisar do [Ultimaker Uranium](https://github.com/Ultimaker/Uranium), cuja instalação está explicada no seguinte [tutorial](https://github.com/Ultimaker/Uranium/wiki/Building-And-Developing#). 
## O básico
Um plugin é uma pasta única dentro do diretório de plugins de um aplicativo. Ele deve conter um arquivo do tipo `__init__.py`, que por sua vez deve conter duas funções: `getMetaData()` e `register(app)`. A função de meta data deve retornar um objeto do tipo [JSON](https://github.com/sabrinagadelha/Iniciacao-Tecnologica/wiki/Informa%C3%A7%C3%B5es-auxiliares-em-c%C3%B3digo#json), enquanto a função register retorna um dicionário.
### Meta Data
Essa parte é formada por um JSON, que carrega múltiplos objetos do tipo JSON. Ela sempre deve conter um "plugin", que possui os seguintes campos: nome, autor, versão, descrição e a versão skd suportada (ou a api descontinuada).
```
"plugin": 
{
    "name": "Teste",
    "author": "Sabrina Gadelha",
    "version": "1",
    "description": "Esse é meu primeiro plugin!",
    "supported_sdk_versions": ["6.0.0"]
}
```
