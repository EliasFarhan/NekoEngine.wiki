### Configuration de CMAKE
* Ouvrez le GUI de CMake
* Cochez le paramètre **Neko_Profile**
![CMake proiler](https://user-images.githubusercontent.com/43808018/78182768-17ebbc00-7467-11ea-8f47-ad6c246500c8.png)
* Cliquez sur **Configure**
* Décochez le paramètre **BUILD_SHARED_LIBS**
![wiki](https://user-images.githubusercontent.com/43808018/80417477-1bdbf400-88d6-11ea-8bb7-a250df259479.png)
* Cliquez sur **Generate** et quittez le GUI

### Implémentation dans vos fichiers
* Ajoutez l'include de easy_profiler `<easy/profiler.h>`
* Commencez le profiling avec `EASY_PROFILER_ENABLE;`
* Commencez un block avec `EASY_BLOCK("TestResource", profiler::colors::Blue(optional));`
* Finissez un block avec `EASY_END_BLOCK;`
* Finissez le profiling avec `profiler::dumpBlocksToFile("resource_profile.prof");`afin de créer un fichier contenant les données
```
#ifdef EASY_PROFILE_USE
#include <easy/profiler.h>
#endif

TEST(Engine, Test)
{
#ifdef EASY_PROFILE_USE
    EASY_PROFILER_ENABLE;
    EASY_BLOCK("TestResource", profiler::colors::Blue);
#endif
    //Some stuff...
#ifdef EASY_PROFILE_USE
    EASY_BLOCK("InitResource");
#endif
    //Some stuff...
#ifdef EASY_PROFILE_USE
    EASY_END_BLOCK;
    EASY_END_BLOCK;
    profiler::dumpBlocksToFile("resource_profile.prof");
#endif
```
PS : J'utilise ifdef et endif afin que le test puisse tourner même lorsque Neko_Profile est désactivé.

### Visualisation du profiling
* Téléchargez l’exécutable de easy_profiler à https://github.com/yse/easy_profiler/releases/tag/v2.1.0
* Extraire les fichier et lancez l’exécutable bin\profiler_gui.exe
* En haut à gauche, ouvrez le fichier du profiling trouvable dans NekoEngine\build\test\resource_profile.prof
* Observez les temps d’exécution dans les différents threads
![WikiGUIProfiler](https://user-images.githubusercontent.com/43808018/78184407-c1cc4800-7469-11ea-9b71-b10ee8e0fa37.png)

Si vous rencontrez un problème, n'hésitez pas à poster une issue.