Class names are composed in order of inheritance. 
Base class is the last word of full class name.
Interface names are started with 'I' prefix. 
Interfaces are not presented in names.

* Res
* TextureRes - Res <- TextureRes
* GLTextureRes - Res <- TextureRes <- GLTextureRes
* AtlasRes - Res <- AtlasRes
* SceneRes - Res <- SceneRes

* ResFactory
* TextureResFactory ResFactory <- TextureResFactory
* GLTextureResFactory ResFactory <- TextureResFactory <- GLTextureResFactory
* QtGLTextureResFactory ResFactory <- TextureResFactory <- GLTextureResFactory <- QtGLTextureResFactory
* AtlasResFactory ResFactory <- AtlasResFactory
* JsonAtlasResFactory
* QtJsonAtlasResFactory 

* Scene
* DefaultScene
* GeneratedScene

* ResManager
* SceneManager

* ManagerList


Names of fields of complex types consists of "m_" prefix, name itself and type.
* m_dependencyList
* m_resMap
* m_currentScene

File name of class files called at same case as class itself.
ResManager -> ResManager.cpp, ResManager.h


# Prefixes
Use A prefix for abstract classes
You can use I prefix for interfaces
Use m_ prefix for member fields