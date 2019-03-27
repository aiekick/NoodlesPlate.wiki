## Import of Shaders

for the moment, three web site are supported (partially) :
  * [GlslSandbox](http://glslsandbox.com/) (fully supported, see [here](https://github.com/aiekick/NoodlesPlate/wiki/GlslSandbox))
  * [ShaderToy](https://www.shadertoy.com) (partially supported, see [here](https://github.com/aiekick/NoodlesPlate/wiki/ShaderToy))
  * [VertexShaderArt](https://www.vertexshaderart.com/) (partially supported, see [here](https://github.com/aiekick/NoodlesPlate/wiki/VertexShaderArt))

## You have two ways :

### First way : by Custom URL

For Import a Shader from a site like ShaderToy/GlslSandbox or VertexShaderArt you need to have a url of the shader you want to import, the site will be recognized automatically from the url

<ins>Go To File/Import/Custom Url :</ins> 

![menu_file_import](https://user-images.githubusercontent.com/1434736/55074658-2b648a00-5091-11e9-85d3-53d86f987998.png)

### Second Way : by Library of URL

you can acces a internal library of all the urls : 
* you have improted by the past
* are already available in the release of NoodlesPlate.

they are organized, by site, pseudo, and name

this lib is saved in the config file, located in the same directory as the NoodlesPlate Exe.

<ins>Go in File/import/From Sample Url/site :</ins>

![import_library](https://user-images.githubusercontent.com/1434736/55076965-f8bd9000-5096-11e9-8517-a4a369bc530f.png)

## The Import Bar :

<ins>After these two step, A bar will appear :</ins> 

![import_bar](https://user-images.githubusercontent.com/1434736/55074969-00c70100-5092-11e9-8270-a818753c4148.png)

<ins>When you have the bar displayed :</ins>

<ins>you have three fields :</ins>
* the first field is for enable the use of a proxy
* the second, is the apikey. only needed for the import from ShaderToy. go [here](https://github.com/aiekick/NoodlesPlate/wiki/ShaderToy) if you want to know how get it
* the third, is the url of your shader

<ins>if you need a proxy, check the checkbox 'Proxy?` and you will have this bar :</ins>

![import_bar_proxy](https://user-images.githubusercontent.com/1434736/55074953-f7d62f80-5091-11e9-9969-91d715306a4a.png)

<ins>so for the proxy you need :</ins>

* in the first field to put the ip + port separated by ':'
* in the secondc field to put the user + password separated by ':' also

When you have finish, click on the 'load' button. 

<ins>The shader will be :</ins> 
* Imported : 

The import, consist to import text and media files related to a shader. 
So the download of text is fast, but by example in the case of shadertoy, the download of media files, like pictures 2d/3d, sound or others, can take more times according to your connection.

* Compiled : 

the compilation (according to the shader you import, and your GPU/CPU Couple), can take more times.

* Displayed.

the display is quick, but he will not be displayed if you have erors due to the compilation

<ins>there is no Progress Bar foo these steps, at this moment for that. so you need to be patient :)</ins>




