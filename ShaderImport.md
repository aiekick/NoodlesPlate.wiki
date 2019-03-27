## Import of Shaders By url

for the moment, three web site are supported (partially) :
  * [GlslSandbox](http://glslsandbox.com/) (fully)
  * [ShaderToy](https://www.shadertoy.com) (partially)
  * [VertexShaderArt](https://www.vertexshaderart.com/) (partially)

### First way : by Custom URL
For Import a Shader from a site like ShaderToy/GlslSandbox or VertexShaderArt you need to have a url of the shader you want to import, the site will be recognized automatically from the url
Go To File/Import/Custom Url : 
![menu_file_import](https://user-images.githubusercontent.com/1434736/55074658-2b648a00-5091-11e9-85d3-53d86f987998.png)

A bar will appear : 
![import_bar](https://user-images.githubusercontent.com/1434736/55074969-00c70100-5092-11e9-8270-a818753c4148.png)

<ins>you have three fields :</ins>
* the first field is for enable the use of a proxy
* the second, is the apikey. only needed for the import from ShaderToy. go [here](https://github.com/aiekick/NoodlesPlate/wiki/ShaderToy) if you want to know how get it
* the third, is the url of your shader

if you need a proxy, check the checkbox 'Proxy?`and you will have this bar :
![import_bar_proxy](https://user-images.githubusercontent.com/1434736/55074953-f7d62f80-5091-11e9-9969-91d715306a4a.png)

so for the proxy you need : 
* in the first field to put the ip + port separated by ':'
* in the secondc field to put the user + password separated by ':' also

When you have finish, click on the 'load' button. The shader will be Imported, Compiled and Displayed.

The import, consist to import text and media files related to a shader. 
So the download of text is fast, but by example in the case of shadertoy, the download of media files, like pictures 2d/3d, sound or others, can take some times according to your connection.

and after this step, the file creation, the compilation (according to the shader you import, and your GPU/CPU), can take more times.

there is no Progress Bar at this moment for that. so you need to be patient :)

