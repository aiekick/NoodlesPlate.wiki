
you can have usefull Slider uniform widgets :

the syntax is :

uniform float(inf:sup:default) name");

uniform vec2(inf0,inf1:sup0,sup1:default0,default1) name");

uniform vec3(inf0,inf1,inf2:sup0,sup1,sup2:default0,default1,default2) name");

uniform vec4(inf0,inf1,inf2,inf3:sup0,sup1,sup2,sup3:default0,default1,default2,default3) name");

## each group between ':' can be expressed with one value or many :
* if you define 0.5 with a vec3, its like vec3(0.5,0.5,0.5), but you can also define 0.5,0.5,0.5 directly
* you can mix, by ex : vec3(0:1:0.8,0.2,0.5) work well :)