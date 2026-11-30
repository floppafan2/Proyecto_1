# 🎬 Proyecto Final 1: Aplicación de Películas 
  
Aplicación móvil y web para explorar películas, construida con **Ionic 5** y **Angular 12**, y empaquetada para Android con **Capacitor 3**. Consume la API de [The Movie Database (TMDB)](https://www.themoviedb.org/).  
  
## 📖 Descripción general  
  
La app permite:  
  
- Ver películas nuevas, en cartelera y populares.  
- Buscar películas por título con sugerencias rápidas.  
- Ver detalles de cada película: sinopsis, reparto y más.  
- Guardar favoritos organizados por género, persistidos con Ionic Storage.  
  
La navegación se basa en un layout de tres pestañas, y las peticiones a TMDB se centralizan en `MoviesService`, que añade automáticamente `api_key` e idioma español a cada query.  
  
## 🛠️ Tecnologías y dependencias  
  
| Tecnología | Versión |  
|---|---|  
| Angular | ~12.1.1 |  
| Ionic Framework | ^5.5.2 |  
| Capacitor | 3.2.0 |  
| TypeScript | ~4.2.4 |  
| RxJS | ~6.6.0 |  
  
Dependencias destacadas:  
  
- `@ionic/storage` / `@ionic/storage-angular` + `cordova-sqlite-storage` — persistencia local de favoritos.  
- `@capacitor/app`, `haptics`, `keyboard`, `status-bar` — plugins nativos.  
- `HttpClient` de Angular — consumo de la API REST de TMDB.  
  
## 🚀 Instalación y ejecución local  
  
### Prerrequisitos  
  
- Node.js y npm  
- Ionic CLI: `npm install -g @ionic/cli`  
- (Opcional) Android Studio para compilar la app nativa  
  
### Pasos  
  
```bash  
# 1. Clonar el repositorio  [header-1](#header-1)
git clone <url-del-repo>  
cd peliculasApp  
  
# 2. Instalar dependencias  [header-2](#header-2)
npm install  
  
# 3. Ejecutar en el navegador  [header-3](#header-3)
npm start        # equivale a: ng serve / ionic serve
Compilar para Android
npm run build  
npx cap sync android  
npx cap open android   # abre el proyecto en Android Studio
Otros scripts
npm test     # tests unitarios (Karma/Jasmine)  
npm run lint # linting con ESLint  
npm run e2e  # tests e2e (Protractor)
Créditos
Datos e imágenes de películas proporcionados por TMDB API.
Basado en el starter de Ionic Framework.
Autor: Bernardo Palacios Caballero y Rodrigo Robledo Ordoñez.
  
---  
