Class names are composed in order or inheritance. 
First word is a base class. 
Interface names are started by 'I' prefix. 
Interfaces are not presented in names.

* Res
* ResTexture - Res <- ResTexture
* ResTextureGL - Res <- ResTexture <- ResTextureGL
* ResAtlas - Res <- ResAtlas
* ResScene - Res <- ResScene

* ResFactory
* ResFactoryTexture
* ResFactoryTextureGL
* ResFactoryTextureGLQt
* ResFactoryAtlas
* ResFactoryAtlasJson
* ResFactoryAtlasJsonQt

* Scene
* SceneDefault
* SceneGenerated